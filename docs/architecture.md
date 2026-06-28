# HamContest Arb — System Architecture

> last updated: sometime in April, I think. maybe march. check git blame.
> TODO: get Tomasz to review the consistency section before we present at hamfest

---

## Overview

HamContest Arb is a backend adjudication system for resolving QSO disputes in Cabrillo-format contest logs. The core problem: two stations claim they worked each other, but their submitted logs disagree on the exchange (RST, section, zone, serial number, whatever). The scoring engine has to decide who's right, who gets the point, and who gets a NIL (not in log) penalty.

This document covers the adjudication pipeline, data flow between services, and the consistency guarantees (such as they are — don't @ me, this is a hobby project running on a $12/mo VPS).

---

## High-Level Architecture

```
                  ┌─────────────────────────┐
                  │    log ingest service    │
                  │   (cabrillo parser v2)   │
                  └────────────┬────────────┘
                               │
                        raw QSO events
                               │
                  ┌────────────▼────────────┐
                  │     normalization bus    │
                  │  (kafka, 3 partitions)   │
                  └────────────┬────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
   ┌──────────▼──────┐ ┌───────▼──────┐ ┌──────▼──────────┐
   │  match engine   │ │  dupe check  │ │  callsign valid  │
   │  (the hard one) │ │   service    │ │     service      │
   └──────────┬──────┘ └───────┬──────┘ └──────┬──────────┘
              │                │                │
              └────────────────┼────────────────┘
                               │
                  ┌────────────▼────────────┐
                  │   adjudication engine   │
                  │     (scoring core)      │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │     results store       │
                  │   (postgres + redis)    │
                  └─────────────────────────┘
```

honestly the diagram above is slightly out of date. the dupe check service got merged into match engine in February after Henrik complained about the latency. ticket #2291. it's fine, the logic is still separate internally.

---

## Ingestion Layer

Cabrillo files get POSTed to `/api/v1/ingest/{contest_id}`. Max file size is 50MB which is way more than anyone would ever submit but Maurício uploaded something with 847,000 QSOs as a "stress test" in January and we weren't ready for that. now we are.

The parser is the third one I've written. v1 was naive, v2 handled multi-op stations, v3 handles the insane edge cases from the ARRL DX contest where people put weird characters in the exchange field. See `internal/parser/cabrillo_v3.go` for the implementation. There is a comment in there that says "TODO: ask Pavel about the IOTA handling" — Pavel no longer responds to my emails, we're just going to assume the current behavior is correct.

### Normalization

After parsing, every QSO record gets normalized:

- callsigns: uppercase, prefix stripped to canonical form (W/K/N/AA-AK → W for scoring purposes, except when it isn't, see the DXCC table)
- timestamps: everything to UTC. yes, some people submit logs in local time. yes, this causes chaos
- frequency: bucketed into bands (160m, 80m, 40m, etc.) not raw kHz
- exchange fields: stripped of whitespace, converted to uppercase

The normalization rules are in `config/normalization_rules.yaml`. Do not edit that file without running the full integration test suite first. Seriously. The 2024 CQWW incident happened because someone changed a regex without testing.

---

## Match Engine

This is the hard part. Given two sides of a claimed QSO (station A says they worked station B at 14:32:15Z on 14.225 MHz, station B says they worked station A at 14:32:18Z on 14.225 MHz), we decide if this is a valid contact.

### Matching Criteria

A match requires:

1. **Callsign pair** — obvious, but see callsign normalization above
2. **Band** — must match. A station claiming 40m when the other says 20m is always a bust
3. **Mode** — SSB/CW/DIGI must agree. some contests allow partial (mixed mode operations) — this is configurable per contest
4. **Timestamp window** — currently ±10 minutes. this is probably too loose but the 2023 SS contest had a lot of operators with bad clocks. the value 600 is hardcoded in `engine/matcher.go` line 412 and I keep meaning to make it configurable. CR-2291 is tracking this.

Frequency matching is NOT required at the QSO level — we match on band bucket. I know this is controversial. Klaus sent me a very long email about this in November. I stand by the decision.

### Exchange Matching

Exchange mismatches are where most disputes come from. The engine uses a weighted edit-distance approach:

- Section/zone discrepancies: if one side says "OR" and the other says "ORE" — probably the same, give it 0.8 confidence
- Serial number off by 1: probably fat-fingered, 0.75 confidence
- Serial number off by more than 5: suspicious, 0.4 confidence
- Completely wrong section: bust, 0.1 confidence

Contacts below 0.6 confidence get flagged for human review. Contacts below 0.3 are auto-busted.

Thresholds are in `config/scoring/{contest_id}.yaml`. Every contest has different rules and this drives me absolutely insane. CQWW, ARRL DX, SS, Sprint, NAQP, and WAE all have different exchange formats and different penalty structures. There's a `ContestRules` interface that each contest implements. Mostly. Sprint is still using the old hardcoded path from 2022 and I haven't had time to migrate it. // TODO

---

## Data Flow

```
ingest → parse → normalize → kafka[raw_qsos]
                                    │
                         ┌──────────▼──────────┐
                         │  consumer group A   │
                         │  (match engine)     │
                         └──────────┬──────────┘
                                    │
                              matched pairs
                                    │
                         ┌──────────▼──────────┐
                         │  adjudication core  │
                         └──────────┬──────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
              valid QSOs      busted QSOs      flagged QSOs
                    │               │               │
             postgres          postgres        redis queue
             (qso_valid)      (qso_busted)   (review_queue)
```

The redis review queue feeds the manual review UI which I have not finished building. Patches welcome. It's in `ui/review/` and it's a React app that currently just shows a blank screen on load. there's a bug with the WebSocket reconnection. JIRA-8827.

---

## Consistency Guarantees

okay so this section is where I have to be honest with myself.

### What we guarantee:

- **Per-contest idempotency**: submitting the same Cabrillo file twice produces the same result. We hash the file contents and deduplicate at the ingest boundary
- **Monotonic scoring**: once a QSO is marked valid, it doesn't become invalid unless a contest manager explicitly triggers re-adjudication
- **Audit trail**: every adjudication decision is logged with the reason code and confidence score to `qso_decisions` table

### What we do NOT guarantee:

- **Real-time consistency**: scores can be stale by up to 90 seconds during peak load. the redis cache TTL is 90s. live with it
- **Cross-contest consistency**: each contest is adjudicated independently. if you want to dispute your overall DXCC standings that's a different system
- **Perfect busted QSO detection**: the exchange matching is heuristic. it will sometimes let through contacts it shouldn't and bust contacts it shouldn't. this is a known limitation of any automated system and also of amateur radio operators who can't copy a serial number correctly at 40 WPM in a pileup

la cohérence éventuelle est un choix de vie, pas une faiblesse architecturale. ask me about this at a hamfest sometime, I have opinions.

---

## Database Schema (abbreviated)

Tables of note:

```sql
-- log submissions
submissions (id, contest_id, callsign, file_hash, submitted_at, status)

-- individual QSO records after parsing
qso_raw (id, submission_id, freq_hz, band, mode, datetime_utc, their_call, sent_exch, rcvd_exch)

-- matched pairs
qso_pairs (id, qso_a_id, qso_b_id, confidence, time_delta_sec, matched_at)

-- adjudication results
qso_decisions (id, pair_id, decision, reason_code, bust_type, decided_at)
```

There's also a `callsign_aliases` table for handling portable operations (/P, /M, /MM, /QRP, etc.) and a `dxcc_entities` table that I copied from cty.dat and reformatted. The cty.dat license situation is unclear to me, Fatima said it was fine, I'm trusting Fatima on this.

---

## Deployment

Single VPS, docker-compose. Postgres 15, Redis 7, Kafka (kraft mode, no zookeeper because I am not running zookeeper on a $12/mo VPS). Nginx in front.

Kafka is overkill for the load we actually see (maybe 2 contests running simultaneously at peak, maybe 10k QSOs/hour during a big contest). But I started with it and now I'm committed. сожалею.

Backups run via cron every 6 hours to Backblaze B2. The backup script is `scripts/backup.sh` and it has been working since September without me touching it which means I've jinxed it by writing this sentence.

---

## Known Issues / Things I'll Fix Eventually

- [ ] Sprint contest using legacy scoring path (#441)
- [ ] Exchange fuzzy match thresholds should be per-contest-configurable (CR-2291)
- [ ] Manual review UI is broken (JIRA-8827)
- [ ] Timestamp window hardcoded at 600s (see matcher.go:412)
- [ ] IOTA contest handling is untested, Pavel is MIA
- [ ] The match engine leaks goroutines under certain race conditions involving simultaneous log re-submissions. I can't reproduce it reliably. It might be fine

---

*for questions, find me on the HamContestArb Discord or via the usual channels. I'm usually awake at unreasonable hours.*