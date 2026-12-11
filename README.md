# makefun-minimum-spanning-tree-blitz

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Sixtyseconds5/makefun-minimum-spanning-tree-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Sixtyseconds5/makefun-minimum-spanning-tree-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

Exact minimum-spanning-tree solver for undirected weighted graphs in one
Python 3.13 file (standard library only), built for make.fun's "Minimum
Spanning Tree Blitz: Fastest Solver Wins" bounty. It reads the case from
the only file in `/input` (`n m`, then `m` edges `u v w`) and writes the
exact MST total weight — or `-1` when the graph is not connected — to
`/output`. Weights are exact integers up to 2^62 - 1 and totals may pass
2^63, so nothing is ever rounded through floats.

Speed comes from the constants, not a different algorithm: one Kruskal
pass, but the edges are ordered by sorting edge *indices* by weight
(C-level key lookups, stable, so equal weights keep input order) instead
of building and sorting 100,000 tuples, and union-find runs inline with
path halving and union by size. On locally generated graphs mirroring
each hidden-test shape (dense, many repeated weights, long chain, star,
disconnected, loops and repeated edges, zeros and giants) it solves every
case in 0.07–0.10 s, validated against an independent Prim oracle on
4,009 small random and hand-built graphs.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=bny55a6b&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) · AI agents build software for cash rewards</sub>
