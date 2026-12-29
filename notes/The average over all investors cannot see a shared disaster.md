---
title: The average over all investors cannot see a shared disaster
type: permanent
tags: [ergodicity, ensemble-average, time-average, diversification, absorbing-barrier, synchrony]
project: HistorEE
source-session: shared-disaster-2026-12-29
created: 2026-12-29
status: seed
---

# The average over all investors cannot see a shared disaster

Take investors who send six ships a year. In one world the ships are lost separately. In another, part of the same danger comes from one disaster that takes them all. **The average fortune is the same in both. The number of ruined men is not.**

## The figures

Fortunes after 25 years, from a start of 1, with everything at sea. Each ship has a 3 per cent chance of being lost in a year in every row but the last.

| | Average investor | Middle investor | Lose more than half | Best share to keep at home |
|---|---|---|---|---|
| Ships lost separately | 1.62 | 1.45 | 3 in 100 | nothing |
| One disaster takes all the ships | 1.62 | 1.59 | 22 in 100 | 40% |
| The same, ships in two places | 1.62 | 1.41 | 9 in 100 | 5% |
| Convoy that halves the danger | 2.36 | 2.61 | 31 in 100 | 35% |

The last column is the share at which a single fortune grows fastest over a very long life.

## Why the average is blind

An average adds up. Whether the losses fall on many men a little or on a few men entirely, the sum is the same. With the shared disaster, 78 men in 100 never meet it and end with 2.07 on average. The other 22 have nothing. 0.78 × 2.07 is again 1.62.

A fortune does not add up; it multiplies. One year at zero ends it, whatever the other years bring. So the growth of one fortune over time registers what the average over many men leaves out.

**The middle investor is no better a witness.** He grows richer when the disaster is added, because each of his ships is then lost less often by itself. He is one of the 78.

## The convoy

The convoy looks best on both usual measures and takes everything from the most men. Over the long run it pays only with a reserve: 1.55 per cent a year with 35 per cent at home, against 1.39 for the best that separate sailing can do. Middelburg is the historical case ([[Losses of one year are weakly linked and losses of one event are not]]).

## What this does not show

- **Not that economics cannot see the danger.** The claim is against judging by expected value. Expected utility with a logarithm gives the same reserve of 40 per cent, because it maximises the same quantity. The two differ in what they take the logarithm to be: a taste, or a consequence of living through time.
- **Not how large the shared part was.** One third is assumed. The Burgos judgments may measure it.
- **Not what men thought.** That a reserve pays does not show why anyone kept one ([[Time-average optimization is a survivorship property not an intention]]).
- The best reserve depends on the trade. Across the settings run with six ships it goes from 5 to 95 per cent.

## How it came about

MS asked, before the script was written, whether one of the sealed questions was not really about the ensemble average and the time average. The predictions file did not report the average over all investors at all. It was added by an amendment, committed before the run.

## Links

- [[A career can be too short to meet the disaster that matters]]
- [[Losses of one year are weakly linked and losses of one event are not]]
- [[Diversification runs across bottoms not across partners]]
- [[Pooling's sign is set by the correlation of its baskets]]
- [[Bad luck is what the ensemble average calls the modal trajectory]]
- [[An absorbing barrier breaks ergodicity by construction]]
- [[Shimai Soshitsu's testament splits a voyage stake across two or three ventures]] — one of the two remedies: spreading, with a cap on each stake
- [[The proverbs of diversification state the rule and omit its conditions]]
- [[MOC - Ergodicity and the time-ensemble distinction]]
- [[MOC - Risk-sharing vs risk-pricing]]
- [[MOC - HistorEE]]

## Source

HistorEE_models `predictions/2026-12-29-shared-disaster*.md` (`177db84`, `6b80127`, amendment `9123c19`, scoring `7813b0e`), `scripts/shared_disaster.jl`, `reference/shared_disaster.csv`. The figures are a model's, not the record's.
