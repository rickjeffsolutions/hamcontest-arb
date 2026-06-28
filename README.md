# HamContest Arb
> Cross-validate amateur radio contest logs fast, catch errors volunteers miss, and stop waiting months for results

HamContest Arb is an early-stage concept for a cloud-based log adjudication tool aimed at amateur radio contest organizers and participants. It is designed to ingest Cabrillo-format log submissions, cross-check QSO records across the full submission pool, and flag common scoring errors — busted callsigns, duplicate contacts, and invalid exchanges — far faster than a manual volunteer review process. This is a prototype exploring whether automated adjudication can be a practical alternative to the current multi-month turnaround common in large contests.

## Features
- Parses and ingests Cabrillo log files submitted by contest participants
- Cross-validates QSO records across multiple logs to detect duplicate contacts and callsign discrepancies
- Checks exchanges against contest-specific rule sets and ITU band plan constraints
- Flags potential DXCC entity edge cases for human review rather than silently accepting them
- Surfaces anomalies (busted calls, unmatched QSOs) in a structured report per log submission

## Integrations
None yet.

## Architecture
The project is structured as a single application prototype that handles Cabrillo file parsing, validation logic, and report generation. No external database, cloud infrastructure, or third-party services are wired up at this stage. The validation rules are encoded directly in the application logic and are intended to be modular as the rule set expands.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT