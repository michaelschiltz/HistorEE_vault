---
title: Burgos judgments session - ships lost together 2026-12-29
type: reference
tags: [marine-insurance, synchrony, verification, historiography]
project: HistorEE
source-session: burgos-judgments-2026-12-29
created: 2026-12-29
status: seed
---

# Burgos judgments session - ships lost together 2026-12-29

**Withhold this note and its siblings by slug (`burgos-judgments-2026-12-29`) from anyone who codes the Burgos ships, and from the second reader until the reading check is returned.**

Record of a session of 29 December 2026 between MS and a claude.ai chat (`claude-opus-5-6`). It began with a check of HistorEE_models against Peters and Adamou and ended in a sixteenth-century account book. This note gives the order of events, so that a reader can follow how one thing led to the next. The arguments are in the notes it links to.

## The question

The models give every venture its own chance of being lost. Ships were also lost together: one storm, one squadron, one port closed. If that happened often, spreading money over many ships protects less than the models say. **How often were insured ships lost together, and how large were the shared losses?**

## What happened, in order

1. **The models were checked against Peters and Adamou.** The equal pool reproduces their growth rate. Who bears a loss, and who survives it, is the project's own question and not theirs. Five corrections were made, one of them to a vault note ([[Carrying one's own goods pays over a working life and loses over a century]]).
2. **The contrast was restated.** Land against sea is a stand-in for the shape of the hazard: [[The contrast to test is the shape of the hazard not land against sea]]. Lydon's chapters on caravans were read for it: [[Lydon 2009 on who bears the loss on a caravan]].
3. **A source was found.** Casado Alonso (2021) works from a book of some 3,000 insurance judgments at Burgos, 1561–97. The assistant said that no digital copy was to be found. MS suspected one, opened the archive's site, and it was there ([[Consulado de Burgos - the universidad de mercaderes]]).
4. **Predictions were sealed.** Seven questions, each with a probability from MS and one from the assistant, were committed before the book was opened. MS revised three of his when he learnt that the assistant's brief had left out the war at sea.
5. **The pilot changed the plan.** The first twenty entries say nothing about what happened to the ships. An amendment, committed before anything further was read, let a second book (CM 26) supply causes if a trial passed. It passed, at the threshold.
6. **Four years were transcribed:** 1565–67, before the revolt at sea in the Low Countries, and 1571–73, in its first years. 888 judgments, each page checked against the clerk's own totals ([[A clerk's page totals check a transcription and correct the printed series]]).
7. **MS asked why the causes were missing.** The book turned out to be an account of fees, not of judgments: [[An account book is silent on what its clerk did not need]].
8. **A disagreement was settled.** Both forecasts had bet that the book would name causes. MS held that they were wrong only formally. The assistant held that the score must stand. The result is a rule for the project: [[A missed prediction keeps its score and carries a footnote on what the miss shows]].
9. **The yearly loss rate was rebuilt as code:** [[Losses of one year are weakly linked and losses of one event are not]].

## The seven questions

The first forecast in each pair is the assistant's, the second MS's.

| | Question | Forecasts |
|---|---|---|
| Q1 | At least half of the judgments state a cause | 0.62 / 0.85 |
| Q2 | At least two judgments for every ship | 0.50 / 0.55 |
| Q3 | In the quiet years, three ships in four were lost alone | 0.72 / 0.50 |
| Q4 | In the war years, one event takes a tenth of the ships | 0.45 / 0.75 |
| Q5 | The largest shared loss is a capture or seizure | 0.88 / 0.75 |
| Q6 | More ships were lost in company in the war years | 0.84 / 0.75 |
| Q7 | Some storm took three ships or more | 0.55 / 0.40 |

**None has been scored.** No ship has been coded and nothing has been counted.

## What MS decided

- Predictions are committed before a source is opened. A change of rules is committed before the pages it affects are read.
- The letter to Hilario Casado Alonso waits, because it is quite a request to make. Dave De ruysscher was asked instead whether he knows a reader of the hand.
- The footnote to Q1, and the sentence on how strong its inference is.

## Mistakes made and repaired

- **The assistant took a source's description from the literature.** Casado Alonso says the book summarises each loss. It hardly ever does, and Q1 rested on that sentence.
- **The brief for the forecasts left out the war**, although it stood in the published record. MS noticed that the questions turned on it.
- **The first loss rate was worked out by hand**, was never saved as code, and set payments against policies mostly taken out after them. The rebuilt figure is close to it, partly because the errors offset each other.
- **MS was told that the printed payments included partial losses.** Before 1570 they do not.

## Closed for now

- **CM 26 for 1571–73**, until a second reader has confirmed the pilot. All scoring waits for the same.
- **The key to the pilot** (`predictions/2026-12-29-burgos-shared-losses-PILOT-KEY.md`) holds the assistant's readings. The second reader must not see it first.

## Open

1. A second reader. The reading pack is ready; the threshold is 16 of 20 entries.
2. The minutes of the Castilian nation at Bruges, which may give causes for both periods ([[Stadsarchief Brugge - the Hanse and the nations]]).
3. Why Casado Alonso counts nine judgments fewer in 1565/66 and 22 more in 1571–73.
4. ~~The next round of models: a rare event that strikes all ventures of a group at once.~~ **Done the same evening.** Predictions were sealed first, four of six came out yes, and the two misses for MS were the convoy and the partial disaster; the second carries a footnote. See [[The average over all investors cannot see a shared disaster]] and [[A career can be too short to meet the disaster that matters]].

## Where everything is

| What | Where |
|---|---|
| Predictions, amendment, key | HistorEE_models `predictions/2026-12-29-burgos-shared-losses*.md`; commits `bb1a30c`, `a8a01db`, `0e64303` |
| Transcriptions and notes on them | HistorEE_codebooks `records/`, files named `burgos-cm35`; commits `81bdf27`, `e872cde`, `7dba84b` |
| Loss rates | HistorEE_models `scripts/burgos_loss_rates.jl`, `calibration/burgos_yearly.csv`; commit `b31c9b2` |
| Check against Peters and Adamou | HistorEE_models `6b2d235`, with `test/pooling.jl` |
| The manuscripts | Zotero `GN48UR2T` (CM 35), `BNTKCDE4` (CM 26) |
| Working notes | Project docs of 29 December 2026, among them `claude/burgos-where-the-causes-are-2026-12-29.md` |

## Links

- [[The average over all investors cannot see a shared disaster]]
- [[A career can be too short to meet the disaster that matters]]
- [[Diversification runs across bottoms not across partners]]
- [[A forecast from the record pitted against a forecast from the code locates where model and history part]]
- [[Rival accounts session - model runs, Venetian deeds and Barcelona 2026-12-23]]
- [[MOC - HistorEE]]
- [[MOC - Historiography and method]]
- [[MOC - Risk-sharing vs risk-pricing]]

## Source

Session of 29 December 2026. Casado Alonso, *El seguro marítimo en Castilla en los siglos XV y XVI* (2021), Zotero `673YXUF8`.
