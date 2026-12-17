# icm-invariant-kit

A planned open-source Foundry invariant and fuzz test kit for two groups of Avalanche contracts:

- **Interchain Messaging (ICM)**: `TeleporterMessenger`, the contract that most cross-chain applications on Avalanche
  send and receive messages through.
- **Interchain Token Transfer (ICTT)**: `TokenHome`, `TokenRemote` and their ERC-20 and native variants, which move
  tokens between Avalanche L1s.

The code under test lives in [ava-labs/icm-services](https://github.com/ava-labs/icm-services). The ICM contracts
repository, [ava-labs/icm-contracts](https://github.com/ava-labs/icm-contracts), moved there in its entirety and is now
archived.

The kit checks the safety rules of these contracts under adversarial message delivery, and it ships property templates
that L1 teams and application teams can run in their own repositories. This is testing work, not a full audit, and it
does not change the target contracts.

## Status

**Planning. Harness work starts after grant approval.**

There is no code in this repository yet. It holds the plan, the property list ([PROPERTIES.md](PROPERTIES.md)) and the
disclosure policy ([SECURITY.md](SECURITY.md)), so that the plan can be checked before any code exists.

## Why this kit

The ICM and ICTT contracts have thorough unit tests and Go end-to-end tests, but no stateful invariant tests. At commit
[`8ce72e4`](https://github.com/ava-labs/icm-services/commit/8ce72e471ecd1920e9c5460247431dc3fde5ff0b) of icm-services
(read on 16 December 2026), the 71 Foundry test files contain 636 test functions. Eleven of them are fuzz tests, and
none of them is an invariant test.

A unit test checks one call at a time. The dangerous failures of a messaging system appear only in sequences of calls:

- a message is delivered twice;
- receipts arrive out of order;
- a failed message is retried after its fee was topped up;
- tokens are routed through a multi-hop transfer and the second hop fails.

Stateful invariant tests are built to find failures of this kind. They run long random sequences of calls and check
the safety rules after every call.

## Method

1. **Coverage map.** Before any property is written, the kit records which behaviours of `TeleporterMessenger` and
   the ICTT contracts are already covered by the existing unit tests, the end-to-end tests and the audit reports listed
   in icm-services (Teleporter by OpenZeppelin in November 2023, ICTT by OpenZeppelin in June 2024). No property
   repeats work that already exists.
2. **Multi-chain simulator.** Several Avalanche chains are simulated inside one Foundry test. Each simulated chain has
   its own messenger and its own token transferrer. The Warp precompile is mocked in the same way the existing unit
   tests already mock it, so no new infrastructure is needed.
3. **Adversarial relayer handler.** A handler plays the role of the relayer. It delivers messages, and it also
   duplicates, reorders, delays and drops them, and it delivers messages with too little gas.
4. **Invariant checks.** After every handler step, invariant functions compare the contracts' state with an independent
   record of what should hold (ghost variables kept by the handler). A failing sequence is shrunk to the shortest
   sequence that still fails.
5. **Replay on a real local network.** Every failing sequence and every boundary sequence is replayed on a local
   Avalanche network started with `tmpnet` (two L1s, real Warp signatures and the ICM relayer). `tmpnet` is what the
   icm-services end-to-end tests already use. One ordinary end-to-end ICTT transfer is also run on the Fuji testnet
   with free faucet AVAX. Fuji is used only for that normal transfer; no suspected vulnerability is ever tested there
   (see [SECURITY.md](SECURITY.md)).

The kit targets the Teleporter version 1 contracts and the ICTT contracts, which are the versions in production.
`TeleporterMessengerV2` in icm-services is marked by its own header as an example contract that uses unaudited code.
The kit is written against the messaging interfaces, so the same properties can later run against the new messenger
too, but that is not a deliverable of this plan.

## Milestones

The work takes 8 weeks from the start date. Each milestone is published on GitHub and can be checked by running one
command.

| Milestone | Weeks | Deliverables | How it is checked |
|---|---|---|---|
| 1. Teleporter suite | 1 to 3 | Coverage map; multi-chain simulator with three simulated chains; adversarial relayer handler; at least 8 invariant properties for `TeleporterMessenger` | `make teleporter` runs the suite against a pinned commit of icm-services; GitHub Actions runs it on every push; campaign logs show at least 1 million handler calls |
| 2. ICTT suite | 4 to 6 | At least 8 invariant properties for the ICTT contracts in all four pairings (ERC-20 or native home, ERC-20 or native remote) | `make ictt` runs all four pairings; CI passes; at least 1 million handler calls per pairing |
| 3. Templates, real-network replay, report | 7 and 8 | Drop-in property templates; replay on `tmpnet`; one end-to-end ICTT transfer on Fuji; documentation, a step-by-step guide and a public report | The templates run in one example repository; the guide and the report are published |

The public report lists what was tested, what was found (only after coordinated disclosure, see
[SECURITY.md](SECURITY.md)) and what remains untested.

## How teams will use the templates

The templates are for teams that build on ICM and ICTT, not only for the Ava Labs contracts themselves.

- **Application teams** inherit an abstract test contract to check their own ICM receiver contract. The template drives
  the receiver through the same adversarial relayer and checks that it rejects untrusted senders, survives duplicated
  and out-of-order delivery, and stays consistent after retries.
- **L1 teams** run a configuration check before they deploy ICTT for their token. It checks the decimals, the token
  multiplier and the initial reserve imbalance of the planned deployment.

The guide published in Milestone 3 explains, step by step, how to add the templates to an existing Foundry repository.
The template properties are listed in [PROPERTIES.md](PROPERTIES.md) under the `TPL-` IDs.

## How to follow progress

- Watch this repository on GitHub. Each milestone's code, campaign logs and documents are committed here, and the status
  line above is updated when a milestone completes.
- Questions about the plan or a property: open a GitHub issue. Do not use issues for security findings; see
  [SECURITY.md](SECURITY.md).
- Nothing about a finding in a target appears here before Ava Labs confirms a fix, or before 90 days have passed since
  the private report.

## Licence

This kit is dual-licensed under the MIT licence ([LICENSE-MIT](LICENSE-MIT)) or the Apache License 2.0
([LICENSE-APACHE](LICENSE-APACHE)), at your option.

The Ava Labs contracts are not covered by this licence. They are published under the Ava Labs Ecosystem License
(`SPDX-License-Identifier: LicenseRef-Ecosystem`), which is more restrictive. For that reason this repository will not
copy any of their code. icm-services will be pulled in as a dependency pinned to a fixed commit (a git submodule), and
it stays under its own licence.
