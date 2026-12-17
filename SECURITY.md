# Security and responsible disclosure

This repository tests contracts that Ava Labs maintains. A suspected vulnerability found by these tests is reported
privately to Ava Labs first, never in a public GitHub issue. Nothing about it is published here until Ava Labs confirms
a fix, or until 90 days have passed since the private report.

## How a finding is handled

1. A suspected finding is first reproduced as a minimal test and checked against the coverage map and the published
   audit reports, so that an issue that is already known is not reported again.
2. It is confirmed only on a local private network (`tmpnet`), never on the Fuji testnet or on mainnet, as the
   icm-services security policy asks.
3. It is reported privately through the channel named in the
   [icm-services security policy](https://github.com/ava-labs/icm-services/blob/main/SECURITY.md): the
   [Avalanche bug bounty programme on Immunefi](https://immunefi.com/bug-bounty/avalanche/information/). That policy
   asks researchers not to file a public ticket about a vulnerability.
4. Nothing about a finding appears in this public repository, in CI logs, in commit messages or in reports until Ava
   Labs confirms a fix, or until 90 days have passed since the private report. This repository never holds an exploit
   for an unfixed issue. Before disclosure, the repository records only the date a report was sent, not its content.
5. If a finding is still undisclosed when the final report is due, the report holds a placeholder for it, and the
   finding is published in an addendum later.
6. A finding in an application team's own contract, found with the templates, is that team's to handle: it is reported
   privately to the team through the channel the team names, under the same rules.

## Reporting a problem in this repository

To report a security problem in this repository's own code (for example in the simulator, the replay tool or a CI
workflow), use GitHub private vulnerability reporting on this repository (Security tab, "Report a vulnerability"). Do
not open a public issue for it.
