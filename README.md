# Deterministic BotArena bidding strategy

[![make.fun](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3.svg)](https://make.fun/bounty/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![rank](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/ovokai/botarena-bidding-20261224/rank.svg)](https://make.fun/bounty/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![reward](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/ovokai/botarena-bidding-20261224/reward.svg)](https://make.fun/bounty/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)

A deterministic bidding strategy for the BotArena sealed-bid delivery duel,
entered in the make.fun bounty above.

How it bids: it passes exactly when no valid bid exists (ceiling at or below
the cost of 3 points per capacity unit, or the order is larger than the
capacity left). Otherwise it bids cost plus a fraction of the margin up to
the ceiling. That fraction grows when capacity is scarce relative to the
orders remaining and when the order is large — capacity is the binding
resource in a 30-order duel, so a scarce unit is only spent when the profit
pays for it — and shrinks for rich orders or abundant late capacity, to
secure them before the capacity expires. Seat 1, which wins ties, bids one
point more than seat 2 in the same moment. No randomness, no clock: the
same input always produces the same bids.

Run with Node.js 22: `node main.ts` reads the `.in` file in `/input`
(or `$MAKEFUN_INPUT_DIR`) and writes the matching `.out` file to `/output`
(or `$MAKEFUN_OUTPUT_DIR`).
