# IMDX design spec

IMDX is a design for letting token holders run the official IMD X account: a weekly vote for a community post (lock-weighted IMDX stake) and a weekly auction, paid in IMD, for a promoted post. Using it burns both tokens.

This repository holds the design only: [`SPEC.md`](SPEC.md). No code exists yet. It is published so the design can be reviewed before anything is built.

## What a review should look for

Findings, not rewrites. For each: severity, the section it concerns, a concrete scenario (who does what, in what order, and what they gain or break), and the smallest change that fixes it.

1. **Economic attacks.** Ways to win a vote, an auction slot or the stakers' share for less than intended; ways to waste a round's slot cheaply; anything profitable for a bidder, staker, proposer or the operator that the design does not intend.
2. **Liveness.** States where funds or stake are stuck, or where one party's inaction blocks others (the operator, a winner, a lone staker).
3. **Operator power.** Anything the operator can do beyond §5.6, or any way the bounded powers (reject, veto, parameter changes, attestation) can be combined to take value.
4. **Voting.** Whether lock weighting, the relative quorum with a floor, next-round activation and a single veto are enough given the token distribution in §2.
5. **Parameters.** Whether the bounds in §5.5 and the next-round rule are safe when token prices move tenfold in weeks.
6. **Contradictions and gaps.** Places where the spec cannot be implemented as written, where two sections disagree, or where a case is not covered (ties, empty rounds, zero stake, expired locks, rejected text, forfeits).
7. **Deploy constraints.** Whether §5 fits a contracts-only launch: flat static constructor arguments, deployment in order, no calls after deployment.

Out of scope: the legal status of the token, and X's own policies.
