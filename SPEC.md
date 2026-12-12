# IMDX — design spec v1 (2026-12-11)

Status: **design spec, published for review. Nothing is built or deployed.**

Marks: **[D]** decided by the owner. **[REC]** my recommendation, not yet confirmed. **[OPEN]** needs an answer.

## 1. Product

Holders run the official IMD X account. Each weekly round can produce two posts, both published by a human operator:

1. **Community post**: anyone proposes a post; IMDX stakers vote.
2. **Promoted post**: a weekly auction, paid in IMD, for one post slot.

Use burns both tokens: IMDX on every proposal, IMD on every delivered auction.

## 2. Tokens, chain and launch (Job A)

| | |
|---|---|
| Chain | **Ethereum mainnet [D]** |
| IMD | `0xd34a99bc0f67ae1bbd63c660e6d0b0dd03e263b7`, "Identity.md", 18 decimals. A LayerZero OFT. No `burn`. Plain transfers move the exact amount (checked on chain 2026-12-11, small sample; source not read) |
| IMDX | New token, IMD `custom_token` launch: 1,000,000,000 × 18 decimals, plain ERC-20, no owner, mint, pause or transfer fee |
| Pair | **IMD** (`pairWith: "imd"`) **[D]** |
| Supply | **89 / 10 / 1** **[D]**: `poolBps: 8900`; 10% to the swarm (fixed by IMD: 2% workers, 8% seats); 1% (10,000,000 IMDX) to `remainderTo` = the ops wallet |
| Opening cap | **10,000 IMD** **[D]** (`initialMarketCapWei: "10000000000000000000000"`), about 9,200 USD at 0.92 USD per IMD |
| Pool | Uniswap v4 with IMD's launch hook, 1.25% fee: 1% to the paying wallet, 0.25% to the network |

- The pool is seeded with IMDX only; no IMD is needed up front.
- Every IMDX buy is an IMD buy. Buyers coming from ETH need two hops; the site's Buy link must route ETH to IMD through IMD's normal pool, not its hook pool.
- A burn of either token is a transfer to `0x000000000000000000000000000000000000dEaD`. No contract may assume `burn()` exists.
- Sepolia has no IMD and offers only an ETH pair, so the IMD pair cannot be rehearsed there. A testnet run uses an ETH pair and a mock IMD.
- The swarm's 10% lands in about 435 wallets; about 20 get 1M IMDX or more and the top 10 hold about 35M (three recent launches). This drives the voting design in §5.3. Disclose the swarm share on the site.

## 3. Money

**The owner's fee [D].** The 1% of every IMDX trade is the owner's pay for building and running IMDX. The launch is paid from a fresh wallet used for nothing else, so the income is trackable and can be redirected later (by hand, or `setRequester` on IMD's factory). Per IMD's docs that wallet is also the only one that can continue the project through the swarm (`job.continue`), so its key matters. The launch body sets `owner` and `remainderTo` explicitly so this wallet holds no other role.

**Auction split [D].** A delivered (or forfeited) winning bid splits: **15% to stakers** (fixed), **ops share** (tunable 5% to 20%, starts at 5%), **the rest burned** (80% at the start, never below 65%).

**Ops budget.** About 15 USD a month (the paid X account is at least 10 USD; site updates cost 0.5 IMD per swarm job; gas is cents). Sources: the ops share of auctions, the 1% remainder, and anything the owner redirects from the fee wallet. Until auctions grow, the owner covers it.

**Starting prices [D]**, all tunable (§5.5): proposal fee **1,000,000 IMDX** (10 IMD, about 9.20 USD at the opening cap); minimum bid **1 IMD**.

## 4. Timeline [D]

Round `N` starts at `START + N × 7 days`. The vote and the auction run in parallel in the same round.

| When | Community post | Promoted post |
|---|---|---|
| Day 0 | Proposals and voting open | Auction opens |
| Day 2 | | Auction ends (late bids extend it 10 minutes each, 24 hours at most) |
| Auction end + 24 h | | Text deadline: no text, the bid is forfeited |
| Text in + 48 h | | Operator publishes and attests, or the winner reclaims in full |
| Day 5 | Voting closes; anyone finalizes; operator may veto once | |
| By day 7 | Operator publishes the winner and attests (no on-chain deadline) | |

## 5. Contracts (Job B)

IMD's contracts-only launch sets the shape **(facts from IMD's docs)**: up to 8 contracts deployed in order in one transaction; constructors take only static `address`, unsigned-integer, `bool` and `bytes32` arguments, plus `$owner` and `$contract:EarlierName`; **no structs, and nothing is called after deployment**. So: flat constructors, bounds as constants in code, no setup calls, no circular references.

Deploy order: `IMDXRegistry` → `IMDXStaking` → `PostVoting` → `PostAuction`. No upgradeability, no pause, no owner withdrawal anywhere.

### 5.1 `IMDXRegistry` (operator and clock, one copy)
- `constructor(address operator, uint256 start, uint256 roundLength)`; `currentRound()`, `roundStart(n)`.
- Operator rotation, two-step: `transferOperator(new)`, `acceptOperator()`, `cancelOperatorTransfer()`. The other contracts read `operator()` from here, so the role can never differ between them.

### 5.2 `IMDXStaking` (lock box and reward ledger)
- `stake(amount, lockWeeks)` with `lockWeeks` in {4, 13, 26, 52}; multipliers 1x, 2x, 3x, 4x **[D]**. `addStake`, `extendLock` (never shorten), `withdraw()` after the lock ends.
- **Weight = amount × multiplier, and counts from the next round [D].** Weight for round `N` is fixed at the round's start and counts only if the lock covers the whole round. `weightOf(user, round)`, `totalWeight(round)`. Voting adds no extra lock: the stake is already locked.
- Rewards: `notifyReward(round, amount)` is open to anyone and pulls IMD from the caller, so the staking contract needs no knowledge of the auction. Stakers `claim(rounds)` pro rata to their weight in that round. Rewards for round `N` go to weight active in round `N`, which defeats staking just before a payout.

### 5.3 `PostVoting`
- `propose(content)`: text up to 280 bytes; pays the proposal fee in IMDX straight to the dead address; text is emitted in the event. Up to `maxProposals` per round; one proposal per address per round **[D]**.
- `vote(proposalId)`: one vote per address per round, with the voter's full round weight.
- `finalize(round)`: anyone, after day 5. **Quorum [D]:** the winner needs at least `quorumBps` of the round's total weight AND at least `quorumFloor` weight. Ties go to the earliest proposal.
- `vetoWinner(round)` **[D]**: operator, once per round, public. The runner-up wins if it meets quorum; otherwise no community post.
- `markPublished(round, tweetId)`: operator; records the post. No funds move.

### 5.4 `PostAuction`
- `bid(round, amount, content)`: escrows IMD, measured by what the contract actually received. Content may be empty. Outbid bidders withdraw their own refund (`withdrawRefund`). A bid in the last 10 minutes extends the auction 10 minutes, 24 hours in total at most.
- **Text is optional at bid time [D].** The top bidder may set or replace it with `setContent(round, content)` until the text deadline, 24 hours after the auction ends.
- **No text by the deadline: the bid is forfeited [D].** Anyone calls `forfeit(round)`; the bid follows the normal split.
- `markPublished(round, tweetId)`: operator, within 48 hours of the final text. Only now does the bid split (§3).
- `reclaim(round)`: if the operator misses that window, the winner gets the full bid back.
- **Reject [D]:** `reject(round)` by the operator. The winner may resubmit once within 24 hours. A second reject, or no resubmission, refunds the bid minus 10%; the 10% is burned, never paid to ops.
- If nobody is staked in the round, the stakers' 15% is burned.

### 5.5 Tunable parameters [D]

The operator can schedule new values. A change applies from a chosen round, no earlier than the next one, and must be made at least 24 hours before that round opens. A round's values are fixed when it opens. Bounds are constants in the code.

| Value | Start | Bounds |
|---|---|---|
| `proposalFee` | 1,000,000 IMDX | 10,000 to 50,000,000 |
| `quorumBps` | 1,000 (10%) | 500 to 4,000 |
| `quorumFloor` | 1,000,000 weight | 100,000 to 100,000,000 |
| `maxProposals` | 10 | 3 to 50 |
| `minBid` | 1 IMD | 0.1 to 10,000 |
| `minIncrementBps` | 1,000 (10%) | 100 to 2,500 |
| `opsBps` | 500 (5%) | 500 to 2,000 |

Not tunable: the stakers' 15%, the 10% reject penalty, every deadline, lock multipliers, token addresses.

Interface on `PostVoting` and `PostAuction`: `setParams(effectiveRound, …flat values…)`, `cancelParams(effectiveRound)`, `paramsForRound(round)`, `pendingParams(effectiveRound)`, events `ParamsScheduled`, `ParamsCancelled`, errors `OutOfBounds`, `TooSoon`, `NothingScheduled`. Exact signatures are fixed when Job B is redrafted.

### 5.6 Operator [D]
A Vultisig 2-of-2 vault: an ordinary Ethereum address, both devices sign. Not a Safe. Powers, and nothing else: attest a publication, reject a text, veto one vote winner per round, schedule bounded parameter changes, hand the role to another address. It never holds or moves escrow or stake.

If the operator's keys are lost: bids are reclaimable, stake is withdrawable when locks end, votes still finalize; but nothing more is published or burned and the role cannot be recovered. Keep both vault backups; rehearse a rotation on testnet.

### 5.7 Invariants (acceptance gates)
- IMD in `PostAuction` equals live top bids plus refundable balances plus unsettled winner escrow.
- A bid splits exactly once, and only through `markPublished` or `forfeit`.
- Every bid is recoverable without operator action, except a forfeit caused by the bidder's own missing text.
- A round's parameters never change after it opens.
- The operator cannot move funds, change bounds, or alter an open round.

## 6. Site and hosting (Job C)

- **IMD sites are static**: pinned to IPFS, served at `https://<label>.imd.site`. No server, database or cron. The label must be at least 8 characters, so `imdx` is refused; **`imdx-app`** passed IMD's free check and is unclaimed. IMD can hold or take down a site; keep the built `dist/`.
- **The contracts are the database.** The site reads rounds, proposals, votes, bids, texts and burns from chain, and every write is a wallet transaction. The wallet is the identity; there are no accounts.
- **Admin is the operator wallet.** The Operator page shows the texts to publish and carries the operator's calls (`markPublished`, `reject`, `vetoWinner`). Posting itself is done by the operator outside the site; the site never holds X credentials.
- **Settings page**: everyone sees current values, bounds, scheduled changes and history; the operator gets an edit form with bounds checks, a diff review, a simulation before signing, cancel, and the rotation calls.
- Pages: Round, Propose, Stake and Vote, Bid, Operator, Settings, Burn ledger (transfers to the dead address), History, FAQ.
- Wording: no returns, yield or profit claims; stakers receive a "share of auction proceeds"; disclose the swarm's 10%, the owner's 1% trading fee, and that one operator publishes and can reject or veto.
- **Operator wallet [D]:** Vultisig signs through its browser extension, so an injected-wallet site works for the operator. It cannot sign inside a safe.global app or be a signer on a Safe, so nothing in IMDX may depend on a Safe.
- **[OPEN]** Wallet transactions on a swarm-published site are untested; IMD's content check runs only after payment.
- Site updates after launch cost one swarm job each; keep addresses in one config file.

## 7. Trust model (say this on the site)

- The operator decides what is actually posted, and its attestation cannot be checked on-chain. The site links every attested post.
- Votes are weighted by tokens and lock time. Large holders, including swarm wallets that received IMDX free, can carry a vote; quorum, the veto and lock weighting bound that.
- The swarm built the contracts. Its review is a first filter, not an audit. Mainnet needs an independent audit.

## 8. Moderation policy [D]

The operator rejects (auction) or vetoes (vote) any text that would violate X's policies, and nothing else. That is the whole rule: the operator does not judge taste, tone or opinion. Because promoted posts are paid for, X's rules on paid promotion and disclosure apply to them; the operator checks the current rules before the first auction and adds any disclosure X requires when posting. The site states this rule and links X's policies.

## 8b. Open items

1. **Deploy values**: the operator vault address, the ops wallet, the fee wallet (funded with IMD), `START`.
2. **Legal read**: a token, a paid post auction, and a share of proceeds to stakers.
3. **How the 1% trading fee is paid out** (which token, pushed or claimed): unverified.
4. Wallet transactions on a swarm-published site: untested until a paid run.

## 9. Build route

The token is launched through the IMD swarm (`custom_token`, IMD pair). The contracts in §5 are built and deployed through the swarm (`evm_contracts`), probably as two jobs. The site in §6 is a swarm site job. An independent audit comes before mainnet use with real funds.
