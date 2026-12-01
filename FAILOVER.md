# Failover

How the staked identity would move between validator nodes. This is a design: the playbook sets
up the node side, the coordinator described here is not part of this repository.

## Model

```mermaid
flowchart LR
  subgraph C[coordinator]
    W[watchdog]
    K[(identity keypair)]
  end
  W -->|getVoteAccounts| R[RPC providers]
  W -->|"ssh, keypair on stdin"| A[validator-01<br/>active]
  W -->|ssh| B[validator-02<br/>standby]
  A <-->|"failover, 8010/tcp"| B
```

- **Nodes.** The active node runs the staked identity. The standby runs Firedancer under a junk
  key and stays caught up. With `boot_to_standby`, every start comes up under a junk key, so a
  restart can never create a second signer.
- **Coordinator.** A separate machine holds the keypair and runs the watchdog. It streams the key
  over SSH into `firedancer failover ... -`, so the key never touches a node's disk.
- **The move itself is Firedancer's.** `promote` is a planned handoff: the holder stops voting and
  hands over its vote history, so the two never vote at once. `takeover` is for a dead holder: it
  asks for a handoff first and takes the identity only after the holder has shown no sign of life
  for 15 s, in gossip or on the failover port. `--force`, which skips that check, is never used.

## When to fail over

The watchdog uses one signal: **do our votes land, as the cluster sees them.** That is what the
stake earns on, and it covers every cause, including a node on a minority fork, which reports
itself as voting in its own metrics.

- Every 5 s, one `getVoteAccounts` call to each of two or more RPC providers. The lag is the
  newest `lastVote` in the reply minus ours. Both come from the same reply, so a lagging RPC
  node shifts everyone alike.
- Votes fail at more than 32 slots of lag (about 13 s; healthy testnet validators stay within 6).
  They count as failing only if no provider says they land. No answer, or disagreement, decides
  nothing.
- After 20 s of failing votes, the watchdog picks the first standby that has caught up and is not
  in maintenance, and either sends the `takeover` command to Telegram (`notify`, the default) or
  runs it (`auto`). That is about 35 s after the last vote; faster gains nothing, since takeover
  waits 15 s for the holder to go silent anyway.
- After one automatic takeover it only sends messages, so a misfiring trigger can't move the
  identity back and forth.

A false trigger is cheap: against a healthy holder, `takeover` becomes a handoff of a few
seconds. A missed failure leaves the validator delinquent, so the trigger leans towards acting.

Planned work sets a flag on the coordinator: a node in maintenance hands the identity away with
`promote` first, and a pause stops failover events while the only node restarts. Flags expire on
their own.

## Edge cases

| Case                               | Detected by                 | Handled                       |
|------------------------------------|-----------------------------|-------------------------------|
| Firedancer crashes, restarts       | votes stop                  | `takeover` on the standby     |
| Host or its network dies           | votes stop                  | `takeover` after 15 s silence |
| Replay or turbine falls behind     | votes late                  | `takeover`                    |
| Minority fork, node says "voting"  | votes don't land            | `takeover` becomes a handoff  |
| An RPC node lags                   | lag within one reply        | no effect                     |
| All providers down                 | alerting                    | no failover                   |
| SSH from the coordinator fails     | node unreachable            | no effect: votes decide       |
| Cluster halt, coordinated restart  | newest vote stops moving    | no failover                   |
| 20% or more of the stake lags      | same reply                  | no failover: cluster-wide     |
| Degraded but voting                | node alerts                 | a person decides              |
| Planned maintenance                | flag on the coordinator     | `promote` first, no event     |
