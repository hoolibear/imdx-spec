# IMDX design spec

IMDX is a design for letting IMD holders run a community X account about IMD (not an official IMD account; the aim is to earn that standing): a weekly vote for a community post (weighted by locked IMD) and a weekly auction, paid in IMD, for a promoted post. A panel of IMD seat holders judges whether each text is on-topic and within X's rules. There is no separate token: everything runs on IMD, and use burns IMD.

This repository holds the design only: [`SPEC.md`](SPEC.md). No code exists yet. It is published so the design can be reviewed before anything is built. (v1 proposed a second token; community feedback removed it. See the history.)

## What a review should look for

Findings, not rewrites. For each: severity, the section it concerns, a concrete scenario (who does what, in what order, and what they gain or break), and the smallest change that fixes it.

1. **Economic attacks.** Ways to win a vote, an auction slot or the lockers' share for less than intended; ways to waste a round's slot cheaply; anything profitable for a bidder, locker, proposer or the operator that the design does not intend.
2. **Liveness.** States where IMD is stuck, or where one party's inaction blocks others (the operator, a winner, a lone locker, a slow panel).
3. **Operator power.** Anything the operator can do beyond §5.6, or any way the bounded powers (reject, veto, parameter changes, attestation, the tunable operator share) can be combined to take value.
4. **Voting.** Whether lock weighting, the relative quorum with a floor, next-round activation and a single veto are enough for a token with a few thousand holders.
5. **The swarm judge (§5.8).** How a contract can verify that an oracle attestation answers the right question about exactly the submitted text; what happens when the oracle signer changes; panel timing against the deadlines in §4.
6. **Parameters.** Whether the bounds in §5.5 and the next-round rule are safe when the token price moves tenfold in weeks.
7. **Contradictions and gaps.** Places where the spec cannot be implemented as written, where two sections disagree, or where a case is not covered (ties, empty rounds, zero weight, expired locks, rejected text, forfeits).
8. **Deploy constraints.** Whether §5 fits a contracts-only launch: flat static constructor arguments, deployment in order, no calls after deployment.

Out of scope: legal status, and X's own policies.
