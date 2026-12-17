# Properties

This is the draft property catalogue. No property is implemented yet (see the status line in [README.md](README.md)).
The final list is fixed after the coverage map in Milestone 1, so that no property repeats a check the existing tests
or audits already make.

- Each invariant is checked after every handler step unless marked otherwise.
- The handler steps include adversarial delivery: duplicated, reordered, delayed and dropped messages, and messages
  delivered with too little gas.
- When a property is implemented, its entry gains the source it was derived from (contract code, documentation or
  audit report) and a statement of what it does not prove.

## Teleporter (`TeleporterMessenger`, version 1)

| ID | Property |
|---|---|
| MSG-1 | No replay: a message ID is executed, or stored as failed, at most once, even when the relayer duplicates and reorders deliveries. |
| MSG-2 | At-most-once retry: a failed message can be retried successfully at most once, and only with its exact stored content. |
| MSG-3 | Fee solvency: for every fee token, the messenger holds at least the fees of all messages not yet receipted plus all relayer rewards not yet redeemed (exactly equal when nobody sends tokens to the messenger directly). |
| MSG-4 | Reward crediting: each receipted message credits its full fee (the initial fee plus every `addFeeAmount` top-up) exactly once, to the reward address recorded on the destination chain, and a receipt for an unknown or already receipted message credits nothing. |
| MSG-5 | Fee top-ups: `addFeeAmount` cannot target a message that is already receipted and cannot change the message's fee token. |
| MSG-6 | Allowed relayers: when a message names a non-empty list of allowed relayers, only a relayer on that list can deliver it. |
| MSG-7 | Message ID uniqueness: message IDs are unique across all simulated chains, and message nonces only increase. |
| MSG-8 | Receipt liveness: the receipt of every received message can eventually be sent back to the source chain. |

## Interchain Token Transfer (`TokenHome`, `TokenRemote`, ERC-20 and native variants)

Every ICTT property is checked in all four pairings: ERC-20 home with ERC-20 remote, ERC-20 home with native remote,
native home with ERC-20 remote, and native home with native remote.

| ID | Property |
|---|---|
| ICTT-1 | Home backing: the `TokenHome` balance, scaled to home units, is at least the sum of `transferredBalances` over all registered remotes. |
| ICTT-2 | Remote backing: the tokens in circulation on a remote, scaled to home units, never exceed the balance the home records for that remote. |
| ICTT-3 | Decimal scaling: a home to remote to home round trip never returns more than was sent, for any token multiplier and either value of `multiplyOnRemote`. |
| ICTT-4 | Multi-hop: a multi-hop transfer moves the same scaled amount from remote A to remote B, and when the second hop fails the tokens go to the `multiHopFallback` address. |
| ICTT-5 | Send-and-call: when the recipient contract reverts, the tokens go to the fallback recipient, and no tokens stay in the transferrer. |
| ICTT-6 | Registration and collateral: a transfer to a remote that is not registered, or not yet collateralised, is refused. |

## Templates for other teams

These properties ship as reusable templates (see "How teams will use the templates" in [README.md](README.md)).

### ICM receiver template (an abstract test contract that an application team inherits)

| ID | Property |
|---|---|
| TPL-1 | Trusted senders: the team's receiver contract rejects messages from senders and source chains it does not trust. |
| TPL-2 | Delivery order: the receiver's state stays correct when the relayer duplicates messages or delivers them out of order. |
| TPL-3 | Retries: the receiver's state stays consistent after a failed message is retried. |

### ICTT configuration check (run by an L1 team before it deploys ICTT for its token)

These are checks on a planned deployment, run once against its configuration, not after every handler step.

| ID | Property |
|---|---|
| TPL-4 | Decimals and multiplier: the home and remote token decimals and the resulting token multiplier of the planned deployment are consistent with each other. |
| TPL-5 | Initial reserve imbalance: the initial reserve imbalance of the planned remote matches the amount the team intends to collateralise on the home. |
