# Token Launch Radar — strategy note

## The model (radar-2)

The board ranks pre-token protocols only. A protocol is pre-token when its
DefiLlama record carries no token (no market cap, no CoinGecko id, no
symbol). Live-token protocols are set aside in their own view with their
market caps shown — the market's value, never a model's.

Implied value is one function of the snapshot's own figures, the same for
every row, no name special-cased:

```
implied = round( tvl_usd x 0.30
               x growth      (1 + clamp(change_7d, -80, 200)/100 x 0.7 up, x 0.4 down)
               x maturity    (0.6 + min(age_days, 1095)/1095 x 0.4; unknown age: 365 days)
               x early       (1.15 if <180 days old and growing, 1.08 if <365 days and growing)
               x breadth     (1 + up to 0.10 for extra chains) )
```

Why these terms: TVL is the size of the prize; growth up counts more than
growth down because a growing protocol is worth more than a shrinking one
the same size; maturity rewards protocols that have run a long time with no
token (the longer the wait, the more the launch is worth); the early bonus
is the radar's job — a young protocol already growing is the find; breadth
rewards protocols live on several chains, which have more places to keep
their TVL.

## Coverage

The board covers all 40 watchlist protocols (TVL >= $50M, no token on
record) plus every other rankable pre-token protocol below the floor — 186
of them — for 226 rows in total. There are no more rankable early rows in
this snapshot: the rest of the pre-token protocols are exchanges or
versioned pools of another protocol.

## Farm plans

Each row carries 7 steps derived from its own category, chains, TVL and
age: a fresh wallet, the category's action with capital sized to TVL
($50–$250), a weekly qualifying action, a hold of 30–60 days, a weekly
points check, a claim step that warns against links in messages, and a
farm log with a two-part exit. Every step states its cost and time.

## The dashboard

Dark board, one indigo accent. Search, category and chain filters, an
"early finds only" toggle, sortable columns, a pre-token / live-token tab,
top early-find cards, a fastest-movers strip (the six pre-token protocols
whose TVL grew steepest in seven days — growth is the model's loudest
signal), and a detail view per protocol that recomputes the row's implied
value from the snapshot figures and shows the same number board.json
carries — so the screenshots, the code and the data agree.
