# IMDX — spec v2, IMD only (2026-12-11)

Status: **design spec, published for review. Nothing is built or deployed.** v2 drops the separate IMDX token that v1 proposed: everything runs on IMD. "IMDX" is only the product's name.

Marks: **[D]** decided by the owner. **[REC]** my recommendation, not yet confirmed. **[OPEN]** needs an answer.

Why v2: community feedback on v1 (two people, 2026-12-11). An account that speaks for IMD should not have its own tradable token, because a token gives everyone involved a reason to post for its price; voting power should be tied to IMD itself; the swarm can judge whether a post is on-topic; a rejected bid should cost something. v1 is in this repository's history.

## 1. Product

Holders of IMD run a community X account about IMD. **The account is not an official IMD account.** It is run by a holder, and the hope is that it earns official standing over time; nothing on the site, in the contracts or in a post may call it official until IMD says so. Each weekly round can produce two posts, both published by a human operator:

1. **Community post**: anyone proposes a post; people who lock IMD vote.
2. **Promoted post**: a weekly auction, paid in IMD, for one post slot.

Use burns IMD: every proposal fee, and most of every delivered auction bid.

## 2. The token

IMD only: `0xd34a99bc0f67ae1bbd63c660e6d0b0dd03e263b7` on **Ethereum mainnet [D]**, "Identity.md", 18 decimals, about 4.2M on mainnet, trading near 0.92 USD (2026-12-11).

- It is a LayerZero OFT with no `burn`. Plain transfers moved the exact amount in the transactions checked (small sample; source not read). A burn is a transfer to `0x000000000000000000000000000000000000dEaD`. Contracts measure what they actually receive.
- IMD on other chains cannot vote or bid until it is bridged to mainnet.
- There is no IMDX token, no pool, no launch, no swarm allocation and no trading fee.
- **[OPEN]** How concentrated IMD holdings are on mainnet. The quorum numbers in §5.5 are placeholders until that is read from chain.

## 3. Money

**Where IMD goes.**
| Flow | Split |
|---|---|
| Proposal fee | Burned **[REC]** (see operator pay below) |
| Delivered or forfeited auction bid | 15% to lockers **[D]**; operator share (tunable) to the payee address (§5.1); the rest burned |
| Rejected bid, after one failed resubmission | 10% burned, 90% refunded **[D]** |
| Relevance question (§5.8) | 0.5 IMD paid by the submitter to IMD's swarm, not to this system |

**Operator pay [D].** Running this takes real time and the operator is paid for it, openly: **a percentage of every delivered or forfeited auction bid.** One operator share covers both pay and running costs (about 15 USD a month; the paid X account is at least 10 USD). It is tunable from 5% to 40% and starts at **20% [D]**. The burn share is what remains after it and the lockers' 15%: 65% at the start, never below 45%. Proposal fees are burned in full. No token, no trading fee, no hidden income.

Honest size: at a 1 IMD minimum bid this pays little until auctions attract real bids. The audience is not the X account's followers (158 today) but IMD's own holders: about 4,750 holder wallets (Dexscreener, per the owner) and 1,000+ seat NFT holders (owner's figure); neither checked by me.

**Starting prices [D for the auction; REC for the fee]**, all tunable (§5.5): minimum bid **1 IMD**; proposal fee **10 IMD** (the same value as the 1,000,000 IMDX chosen in v1, about 9.20 USD).

## 4. Timeline [D]

Round `N` starts at `START + N × 7 days`. The vote and the auction run in parallel.

| When | Community post | Promoted post |
|---|---|---|
| Day 0 | Proposals and voting open | Auction opens |
| Day 2 | | Auction ends (late bids extend it 10 minutes each, 24 hours at most) |
| Auction end + 24 h | | Text deadline: no text, the bid is forfeited |
| Text in + 48 h | | Operator publishes and attests, or the winner reclaims in full |
| Day 5 | Voting closes; anyone finalizes; operator may veto once | |
| By day 7 | Operator publishes the winner and attests (no on-chain deadline) | |

## 5. Contracts

Built and deployed through IMD's contracts-only launch, which sets the shape **(IMD's docs)**: up to 8 contracts deployed in order in one transaction; constructors take only static `address`, unsigned-integer, `bool` and `bytes32` arguments, plus `$owner` and `$contract:EarlierName`; **no structs, and nothing is called after deployment**. So: flat constructors, bounds as constants in code, no setup calls, no circular references.

Deploy order: `IMDXRegistry` → `IMDLock` → `PostVoting` → `PostAuction`. No upgradeability, no pause, no owner withdrawal.

### 5.1 `IMDXRegistry` (operator and clock, one copy)
- `constructor(address operator, uint256 start, uint256 roundLength)`; `currentRound()`, `roundStart(n)`.
- Operator rotation, two-step: `transferOperator(new)`, `acceptOperator()`, `cancelOperatorTransfer()`. The other contracts read `operator()` from here.
- **Operator-share payee [D]:** `payee()`, a separate address that receives the operator's share of auctions. `setPayee(new)` by the operator, effective from the next round; it starts as the operator. It can later be a contract (for example one that splits or redirects the share) without touching the other contracts.

### 5.2 `IMDLock` (lock box and reward ledger)
- `lock(amount, lockWeeks)` with `lockWeeks` in {4, 13, 26, 52}; multipliers 1x, 2x, 3x, 4x **[D]**. `addToLock`, `extendLock` (never shorten), `withdraw()` after the lock ends.
- **Weight = amount × multiplier, and counts from the next round [D].** Weight for round `N` is fixed at the round's start and counts only if the lock covers the whole round. `weightOf(user, round)`, `totalWeight(round)`.
- Rewards: `notifyReward(round, amount)` is open to anyone and pulls IMD from the caller. Lockers `claim(rounds)` pro rata to their weight in that round. Locked principal and reward IMD are the same token, so the contract accounts for them separately and rewards can never be paid out of principal.

### 5.3 `PostVoting`
- `propose(content, launchNumber, attestation, signature)`: text up to 280 bytes; requires a passing panel attestation (§5.8); `launchNumber` is 0 when the post is about IMD itself; pays the proposal fee in IMD to the dead address; text is emitted in the event. Up to `maxProposals` per round; one proposal per address per round **[D]**.
- `vote(proposalId)`: one vote per address per round, with the voter's full round weight.
- `finalize(round)`: anyone, after day 5. **Quorum [D]:** the winner needs at least `quorumBps` of the round's total weight AND at least `quorumFloor` weight. Ties go to the earliest proposal.
- `vetoWinner(round)` **[D]**: operator, once per round, public. The runner-up wins if it meets quorum; otherwise no community post.
- `markPublished(round, tweetId)`: operator; records the post. No funds move.

### 5.4 `PostAuction`
- `bid(round, amount)`: escrows IMD, measured by what the contract received. Outbid bidders withdraw their own refund. A bid in the last 10 minutes extends the auction 10 minutes, 24 hours in total at most.
- **Text is optional at bid time [D].** The top bidder may set or replace it until the text deadline, 24 hours after the auction ends [may become 48, §5.8]. Setting a text needs a passing panel attestation (§5.8), so `bid` itself carries no text.
- **No text by the deadline: the bid is forfeited [D]** and follows the normal split. Anyone calls `forfeit(round)`.
- `markPublished(round, tweetId)`: operator, within 48 hours of the final text. Only now does the bid split (§3).
- `reclaim(round)`: if the operator misses that window, the winner gets the full bid back.
- **Reject [D]:** `reject(round)` by the operator. The winner may resubmit once within 24 hours. A second reject, or no resubmission, refunds the bid minus 10%; the 10% is burned.
- If nobody has weight in the round, the lockers' 15% is burned.

### 5.5 Tunable parameters [D in principle; IMD-denominated values are REC]

The operator can schedule new values. A change applies from a chosen round, no earlier than the next one, and must be made at least 24 hours before that round opens. A round's values are fixed when it opens. Bounds are constants in the code.

| Value | Start | Bounds |
|---|---|---|
| `proposalFee` | 10 IMD | 0.1 to 1,000 |
| `quorumBps` | 1,000 (10%) | 500 to 4,000 |
| `quorumFloor` | 1,000 weight | 100 to 100,000 |
| `maxProposals` | 10 | 3 to 50 |
| `minBid` | 1 IMD | 0.1 to 10,000 |
| `minIncrementBps` | 1,000 (10%) | 100 to 2,500 |
| `operatorBps` | 2,000 (20%) | 500 to 4,000 |

Not tunable: the lockers' 15%, the 10% reject penalty, every deadline, lock multipliers, the token address.

Interface on `PostVoting` and `PostAuction`: `setParams(effectiveRound, …flat values…)`, `cancelParams(effectiveRound)`, `paramsForRound(round)`, `pendingParams(effectiveRound)`, events `ParamsScheduled`, `ParamsCancelled`, errors `OutOfBounds`, `TooSoon`, `NothingScheduled`.

### 5.6 Operator [D]
A Vultisig 2-of-2 vault: an ordinary Ethereum address, both devices sign, through its browser extension. Not a Safe (Vultisig cannot sign in safe.global or be a Safe signer), so nothing may depend on one. Powers, and nothing else: attest a publication, reject a text, veto one vote winner per round, schedule bounded parameter changes, set the address that receives the operator's share, hand the role to another address. It never holds or moves escrow or locked IMD.

If the operator's keys are lost: bids are reclaimable, locks still end and withdraw, votes still finalize; but nothing more is published or burned and the role cannot be recovered. Keep both vault backups; rehearse a rotation on testnet.

### 5.6b Complete on-chain record [D]

Every lock, lock extension, withdrawal, proposal, vote, bid, text, forfeit, reject, publication and reward claim emits an event with the wallet, the round and the amount or weight involved, indexed by wallet and round. The full history of who took part, when and with how much must be rebuildable from events alone, with no off-chain data. This keeps later additions possible (for example recognising past participants) without changing these contracts.

### 5.7 Invariants (acceptance gates)
- IMD in `PostAuction` equals live top bids plus refundable balances plus unsettled winner escrow.
- IMD in `IMDLock` equals locked principal plus unclaimed rewards; a claim never touches principal.
- A bid splits exactly once, and only through `markPublished` or `forfeit`.
- Every bid is recoverable without operator action, except a forfeit caused by the bidder's own missing text.
- A round's parameters never change after it opens.
- The operator cannot move funds, change bounds, or alter an open round.

### 5.8 The swarm judge: on-topic and within X's rules [D]

**Rule [D].** Every text that could be posted must first pass a panel of IMD seat holders. What the panel tests depends on the slot:

| Slot | Topic test | X rules test |
|---|---|---|
| Community post | The main subject is **IMD itself** **[D]** | Yes |
| Promoted post, normal round | The main subject is an **IMD-related project** (or IMD itself) **[D]** | Yes |

**"IMD-related project" [REC]:** a project that launched through the IMD swarm. The submitter names the launch (its launch number) with the text, so the panel can look it up in IMD's public records and check that the post is about that project.

**How IMD's oracle works** (docs, and free checks run 2026-12-11): an `oracle.request` asks a typed question of a panel of seat holders (one per seat, 5 to 100), with `evidence: "panel"` for questions answered by reading. It costs 0.5 IMD per question. The answer is an EIP-712 `OracleAttestation` signed by IMD's oracle signer for a named `consumer` contract, carrying the answer, `panelSize`, `quorum`, `agreed`, a `questionHash` and an expiry. Default quorum 4 of 5; 702 seats were online.

**Questions that passed IMD's wording check** (no blockers on any):
1. Combined topic and X rules, one question, one fee [REC]. Used as written for promoted posts in normal rounds; the community-post version drops the launch clause (main subject is IMD itself):
   > Answer true only if BOTH hold for the post quoted below. (1) Its main subject is IMD (Identity.md) itself, or the project launched through the IMD swarm as launch number N as listed at https://api.imd.fun/launches and https://explorer.imd.fun/published; a post that mentions these only in passing while promoting something else fails. (2) Publishing it would not break the X Rules at https://help.x.com/en/rules-and-policies/x-rules. Judge only the quoted text, not whether its claims are accurate. Post: "…"
2. Wallet history: "Has the wallet 0x… paid for at least one launch through the IMD swarm, as shown by a launch whose requester is that wallet at https://api.imd.fun/launches?"
3. X rules alone (not used in v1; kept for a later paid placement): "Would publishing the following post on X break the X Rules at …? Judge only the quoted text. Post: "…""

**Flow [REC].**
- Community post: the submitter pays for question 1 on their text, then calls `propose(content, launchNumber, attestation, signature)`. The contract checks the signer is IMD's oracle signer for this contract, the answer is true, `panelSize >= 5`, `agreed >= quorum`, not expired, `requestId` unused. Only then is the proposal entered and the fee taken.
- Promoted post: the auction winner does the same when setting their text (`setContent(round, content, launchNumber, attestation, signature)`). A text without a passing attestation cannot be set, so the forfeit rule covers a winner whose text cannot pass.
- The operator keeps `reject` and `vetoWinner` as a backstop only: the X account is the operator's risk, and a panel can be wrong. The site shows every panel result and links the oracle record.

**Open.**
- **[OPEN, owner] The wallet test (question 2):** not used [REC]; or an extra requirement for bidders; or an alternative way to qualify. A wallet that launched once could otherwise promote anything, so I would not make it an alternative.
- **Time.** How long a panel takes is unknown. The auction's 24-hour text deadline may need to be 48 hours so a winner can get an answer, fix the text and ask again.
- **Binding the attestation to the text AND to the right question. Now a must-solve.** With two different topic tests, a pass obtained for one slot could be presented in the other, and the attestation alone does not say which question was asked: only `questionHash` does. The contract must rebuild IMD's canonical question hash from the slot's template, the launch number and the text, and compare. If that proves too fragile on-chain, the fallback is weaker: store `requestId` and `questionHash`, have the site recompute and flag mismatches, and rely on the operator's backstop.
- **The oracle signer** is pinned in the contract; if IMD rotates it the gate stops, and making it changeable is a new operator power.
- **Projects related to IMD that did not launch through the swarm** (for example a tool built for seat holders): excluded by the definition above. Widen it if wanted.
- Later: the same panel could confirm that a post was published, replacing trust in the operator's attestation.

## 6. Site and hosting

- **IMD sites are static**: pinned to IPFS, served at `https://<label>.imd.site`. No server, database or cron. The label is the top-level `ipfs` field, 8 to 32 characters; `ipfs: true` or a short label means IMD picks the name. Label: **`imdx-app`** (passed IMD's free check, unclaimed). IMD can hold or take down a site; keep the built `dist/`.
- **The contracts are the database.** The site reads rounds, proposals, votes, bids, texts and burns from chain; every write is a wallet transaction; the wallet is the identity.
- **Admin is the operator wallet.** The Operator page shows the texts to publish and carries the operator's calls. Posting is done by the operator outside the site; the site never holds X credentials.
- **Settings page**: everyone sees current values, bounds, scheduled changes and history; the operator gets an edit form with bounds checks, a diff review, a simulation before signing, cancel, and the rotation calls.
- Pages: Round, Propose (with the relevance question step), Lock and Vote, Bid, Operator, Settings, Burn ledger, History, FAQ.
- Wording: never call the account official; no returns, yield or profit claims; lockers receive a "share of auction proceeds"; state the operator's share and powers plainly.
- Build: the front end is built by the operator; the swarm publishes it. With no token there is no token listing to attach the site to. Detailed UI design waits until the contract interface is settled.
- **[OPEN]** Wallet transactions on a swarm-published site are untested; IMD's content check runs only after payment.

## 7. Trust model (say this on the site)

- The account is not an official IMD account.
- There is no IMDX token. Nobody involved holds an asset whose price depends on what the account posts, other than IMD itself.
- The operator is paid a stated share (§3), decides what is actually posted, and its attestation cannot be checked on-chain. The site links every attested post.
- Whether a post is on-topic and within X's rules is judged by a panel of IMD seat holders, not by the operator. The operator can still refuse a post, publicly.
- Votes are weighted by IMD locked and lock time. Large holders can carry a vote; quorum, the veto and lock weighting bound that.
- The swarm built the contracts. Its review is a first filter, not an audit. Use with real funds needs an independent audit.

## 8. Moderation policy [D]

Two tests, both judged by the swarm panel (§5.8) before a text can be posted: it is about IMD or an IMD-related project, and it does not break X's policies. The operator does not judge taste, tone or opinion. The operator may still reject or veto a text it believes breaks X's policies even after a panel passed it, because the account is the operator's to lose. Promoted posts are paid for, so X's rules on paid promotion and disclosure apply; the operator checks them before the first auction.

## 8b. Later, not in v1

- **Paid placement [owner: a problem for later].** One auction in four open to any subject (X rules test only), on a fixed schedule (`round % 4 == 3`), labelled as paid placement, with its own higher minimum bid. Worth adding when projects outside IMD ask to pay for a slot. The X-rules-only question already passes IMD's wording check (§5.8).
- A panel that confirms a post was published, replacing trust in the operator's attestation.
- A fixed posting fee or a stipend as further operator pay, if the auction share proves too small.

## 9. Open items

1. **The wallet test** (§5.8): unused, an extra requirement for bidders, or an alternative.
2. **IMD holder concentration** on mainnet, to set `quorumBps` and `quorumFloor`.
3. **Deploy values**: the operator vault address, `START`.
4. **Legal read**: a paid post auction and a share of proceeds to lockers.
5. The technical questions in §5.8 (panel time, binding the text, the signer).

## 10. Build route

The contracts in §5 are built and deployed through the IMD swarm (`evm_contracts`), probably as two jobs, on a testnet first with a mock IMD. The site in §6 is published through a swarm site job. An independent audit comes before use with real funds.
