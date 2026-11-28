# Ballon_d-Or
Predictor of the male Ballon d'Or, an annual football award presented by France Football to honor the best player of the season

See [BALLON_DOR.md](BALLON_DOR.md) for the voting criteria and how the vote works.

## Code

Needs Python 3.12 or newer (the model uses `statistics.correlation(..., method="ranked")`).

| What it does | Files |
|---|---|
| Fetch and parse sources (cached under `data/raw/`) | [`pipeline/`](pipeline/): `fetch`, `players`, `honours`, `intl`, `sb`, `ucl`, `wiki_stats` |
| Build and check the features | [`pipeline/`](pipeline/): `build_windows` → `build_features` → `report` → `check_features`; one-off `expand_ballon_dor` |
| Cross-check World Cup match stats against a second source | [`pipeline/validate_worldcup.py`](pipeline/validate_worldcup.py) |
| Cross-check 2000–2009 rankings and points against RSSSF | [`pipeline/validate_rankings.py`](pipeline/validate_rankings.py) |
| Model | [`model/`](model/): `split`, `nn_model` |

## Data

[`data/ballon_dor/`](data/ballon_dor/) holds the men's Ballon d'Or ranking for each edition from
2000 to 2026, one CSV per edition (`2000.csv` … `2026.csv`). There is no 2020 file: that edition
was cancelled. How far down each file goes:

| Editions | Rows | What is included |
|---|---|---|
| 2016–2026 | 30 | The full 30-player shortlist |
| 2010–2015 | 23 | The full 23-player FIFA shortlist |
| 2008–2009 | 30 | The full 30-player shortlist |
| 2000–2007 | 24–35 | Every player who received votes, down to 30th (ties at 30th kept). The rest of each 50-man shortlist got no votes and has no rank, so it is left out. |

Rows are in ranking order. The top-10 rows came first; [`pipeline/expand_ballon_dor.py`](pipeline/expand_ballon_dor.py)
added the 2000–2015 rows below them from the same Wikipedia tables without changing the top 10.

Columns: `rank,name,age,country,position,club,points`

| Column | Meaning |
|---|---|
| `rank` | Final placing. Tied players share a rank. |
| `name` | Player name as shown in the source ranking. |
| `age` | Age in whole years on the day of that edition's ceremony (date from the edition's Wikipedia infobox). |
| `country` | National team the player represents. |
| `position` | One of `goalkeeper`, `defender`, `midfielder`, `forward`. |
| `club` | Club at the time of the vote. When the source lists two clubs for the year, the later one is used. |
| `points` | Vote points for that edition (see the 2010–2015 note below). |

### Things to know

- **Ties.** 2000 (Maldini, Beckham) and 2005 (Eto'o, Terry) have two players tied for 10th, so
  their top 10 has 11 players. Lower down ties are common (e.g. eleven players tied at 20th with
  0 points in 2016 and 2022; six tied at 30th with 1 point in 2007), and from 2008 on the
  `points` column can be 0.
- **New rows' age and position** follow the same rules as the top 10: age from the player's
  infobox birth date on the ceremony day, first infobox position grouped as below. FIFA-coded
  countries (`{{fb|ARG}}`) use the name in Wikipedia's `Template:Country data <code>`.
- **2010–2015 are not points.** During the FIFA Ballon d'Or years FIFA published each player's
  share of the vote, not a points total, so `points` holds that **percentage** (e.g. `22.65`
  means 22.65%). Do not compare these values with points from other years.
- **Points scales change.** Even outside 2010–2015, the number of voters and the points per
  place changed over time, so raw points are only comparable within one edition.
- **Position.** 2022–2026 use the position given in the Wikipedia ranking table. Earlier years
  use the first position listed in the player's Wikipedia infobox, grouped as: goalkeeper →
  goalkeeper; any full-back/centre-back/defender → defender; any midfielder (defensive, central,
  attacking) → midfielder; striker, forward, second striker or winger → forward. A player can
  therefore have a different position in different eras of the data.

### Sources

- Rankings, clubs, nationality and points: the English Wikipedia article for each edition
  (`<year> Ballon d'Or`, or `<year> FIFA Ballon d'Or` for 2010–2015), fetched November 2026.
- Birth dates and pre-2022 positions: each player's English Wikipedia article infobox.
- Cross-check for 2000–2009: RSSSF's per-edition vote tables
  ([rsssf.org](https://www.rsssf.org/miscellaneous/europa-poy.html), © RSSSF, copied with
  acknowledgement). `python pipeline/validate_rankings.py` matches all 277 players who got votes
  and agrees on rank and points except: 2000 Nesta and Rivaldo tie on 39 points, RSSSF ranks
  both 5th but Wikipedia (this file) puts Rivaldo 6th; 2007 Drogba has 108 points here, 106 at
  RSSSF; 2008 Kaká has 29 points here, 31 at RSSSF, which would put him 8th ahead of
  Ibrahimović. These are left as Wikipedia has them.
- One correction: Wikipedia's 2004 table lists Wayne Rooney's club as Everton only; his
  article shows he joined Manchester United on 31 August 2004, before the December ceremony, so
  his club is Manchester United.

## Performance features

[`data/features/`](data/features/) holds one row per nominee per edition with stats for that
edition's judging period (`<year>.csv`), the judging windows (`windows.csv`), what is missing
and why ([`gaps.md`](data/features/gaps.md)) and how many rows each column fills
([`coverage.md`](data/features/coverage.md)). Rebuild and check:

```bash
python pipeline/build_windows.py && python pipeline/build_features.py && python pipeline/report.py && python pipeline/check_features.py
```

### Feature sources

- Match event data (minutes, goals, assists, cards, xG and more) provided by
  [StatsBomb](https://statsbomb.com/) through their free
  [open data](https://github.com/statsbomb/open-data).
- International results and goalscorers:
  [martj42/international_results](https://github.com/martj42/international_results) (CC0).
- Tournament rounds and Champions League results: [openfootball](https://github.com/openfootball)
  (public domain).
- Champions League rounds 1999-00 to 2010-11: the `champs` data of
  [engsoccerdata](https://github.com/jalapic/engsoccerdata) by James Curley (free for
  non-commercial use with credit).
- La Liga 2000-01 to 2021-22 (line-ups, substitutions, goals, assists, cards):
  [21st Century Spanish Football League Dataset](https://doi.org/10.5281/zenodo.7341037) by
  Sergio Lois (CC BY-NC 4.0; match data from BeSoccer). Used for the league bucket where
  StatsBomb lacks matches. Its assists run slightly higher than StatsBomb's (7 more in 304
  player-matches checked), so league assists are not fully comparable across sources.
- Cross-check only: [Fjelstul World Cup Database](https://github.com/jfjelstul/worldcup)
  (CC BY-SA 4.0). `python pipeline/validate_worldcup.py` compares every nominee's StatsBomb World
  Cup match (2018, 2022) with it: appearance, minutes (±2), goals, first yellows and sendings-off.
  One disagreement: Emiliano Martínez's booking in the 2022 final (Fjelstul 120+5', not in
  StatsBomb's record).
- Trophies, awards, squads and edition dates: English Wikipedia (CC BY-SA), fetched November 2026.

## Model

[`model/nn_model.py`](model/nn_model.py) predicts each edition's top 10 from the performance features. It is a
small dense network in TensorFlow/Keras, as in the DSA312 lectures: one hidden layer, a linear
output and full-batch gradient descent. A linear model (no hidden layer) is trained the same way
as a baseline. PyTorch is used only to check the Keras gradients.

```bash
pip install tensorflow-cpu torch   # Python 3.12; TF 2.21 and torch 2.15 were used
python model/nn_model.py           # choose the model on 2000–2015, report 2016–2025
python model/nn_model.py --final   # also refit on 2000–2025 and score 2026
python model/nn_model.py --ablation   # also refit the final model without each input (2000–2015 only)
```

`--final` appends each scoring to `results/final_2026.json` and refuses to run once that file
holds one, unless `--rescore` is passed; the extra scoring is then flagged post hoc.

### Setup

- **Split** ([`model/split.py`](model/split.py)): train 2000–2015 (421 rows), test 2016–2025 (270 rows, no
  2020), 2026 held out until its first scoring. It has since been scored a second time, after
  more development (see [2026](#2026)).
- **Inputs**: trophies won in the window (9 columns) and international tournament stage. Some runs
  add national goals, club goals (league, UCL, other cups), UCL stage, age and position. Blanks
  get the training median plus a missing flag; every column is standardised on the training
  rows only.
- **Target**: `(11 − rank) / 10` for the top 10, 0 below, trained with MSE. Ranking runs train
  instead on pairs from the same edition whose better player made the top 10. They use a
  logistic loss on the difference between the two scores.
- **Scoring** (`split.score`): each edition's predictions are sorted. *Hits* = how many of the
  predicted top 10 are in the real top 10; *exact* = how many are at their real rank. Tied
  predictions are broken by a fixed per-edition shuffle, never by file order (which is the true
  ranking). For the final model and best baseline it also gives *NDCG@10* (gain 11 − true rank,
  so the order near the top counts) and *winner* (1 if the predicted number one won).
- **Choosing a model**: leave-one-year-out on 2000–2015, holding out each training year in turn.
  The training length (epoch) is set where the mean validation loss is lowest. The best network
  and best linear model are those with the lowest validation loss (seed 8), and so is the best
  ranking run. Starting from the linear model, the network and then the ranking run each replace
  the pick only if they beat it on held-out top-10 hits, paired by edition: the 95% bootstrap
  interval of the mean per-edition difference over the 16 editions must lie entirely above 0.
  A network's hits are averaged over 5 seeds, each scored at seed 8's epoch, the epoch its test
  runs use. Hits, not loss, because the ranking runs' loss is on a different scale. No test
  number feeds any of these choices.
  The rule was written before the code that applies it, and amended after a code review, still
  before any run: the ranking step used to need any gain in mean hits, and the extra seeds were
  scored at their own best epochs. It lands in the same commit as the code, so the history does
  not show that order. Before this rule (issue #5), test 2016–2025 decided network vs linear: the
  network had to beat the linear model on test hits by more than its own spread over 5 seeds.
  That does not make the test score clean: 2016–2025 had already been looked at many times,
  across all the runs below and the old rule. The first edition no choice here has seen is 2027
  (issue #6).
  Each time the script runs, the Keras loss and gradients are first checked against a PyTorch
  copy of the same model.

### Results

**Re-run on 28 Nov 2026 after moving the network to TensorFlow/Keras.** The linear runs (1, 11,
13, 15), the baselines and every test comparison give the same numbers as before, to the last
digit. The networks start from a different random draw for the same seed, so their rows moved
(test hits by up to 1.11, run 3). The rule picked the same model.

**Re-run again on 15 Nov 2026 after a trophy-parser fix.** Lines under sub-headings of a player's
Records or Individual honours (e.g. "Sweden's only player to score in three consecutive Euros")
had been read as trophies: Ibrahimović was credited with Euro 2004, 2008 and 2012 titles, and
undated awards blanked the league-trophy count of Modrić (2016–2023), Zidane (2000–2006), Giggs and
Ibrahimović. 23 rows changed (2026 none). The rule picked the same model; every number below is
from this run, another look at 2016–2025.

**Re-run on 15 Nov 2026 after a feature rebuild.** The features gained Champions League stages
for 2000–2011 (engsoccerdata; `ucl_stage` now fills 343 of 421 training rows, was 134) and La Liga
appearances, minutes, assists and cards (78 training and 47 test rows, was 6 and 1); four Inter
stages were corrected (2021 and 2023) and the 2025 and 2026 windows now follow the published
periods. The selection rule was not changed, and it picked the same model. Runs without the new
inputs (1, 3, 6, 9, 11) and the baselines give the same numbers as before; runs 12–15 moved by up
to 0.23 test hits. This is yet another look at 2016–2025, so the caveats below still apply.

Seed 8; networks also show the mean ± sd over seeds 8, 18, 28, 38 and 48 (the linear models
start from zero, so seeds don't change them). Learning curves per run:
`results/nn_loyo_curves.csv`.

Selected model, by the rule above:

| Run | Held-out 2000–2015: hits / exact | Test 2016–2025: hits / exact | Test hits, 5 seeds |
|---|---|---|---|
| **13 linear + national, club goals** | **6.00 / 1.12** | **5.44 / 1.00** | – |

The comparisons behind it, on held-out hits per edition (network averaged over 5 seeds):
run 12, the best network, 5.50 vs 6.00, diff −0.50 [−0.85, −0.16], so run 13 stays; run 15, the
best ranking run, 5.88 vs 6.00, diff −0.12 [−0.50, +0.25], so run 13 stays.

Exploratory runs and baselines (not used for selection):

| Run | Held-out 2000–2015: hits / exact | Test 2016–2025: hits / exact | Test hits, 5 seeds |
|---|---|---|---|
| Heuristic (sort by trophies, then stage; no learning) | – | 4.67 / 1.22 | – |
| Previous edition's rank, unlisted players last (no learning) | 5.87 / 1.00 (2001–2015) | 5.33 / 0.78 | – |
| Major winners first: UCL, World Cup, Euro and Copa titles, then the heuristic (no learning) | 4.69 / 0.94 | 4.89 / 0.89 | – |
| 1 linear | 4.62 / 0.62 | 4.78 / 1.11 | – |
| 3 network, 4 softplus nodes | 4.62 / 0.75 | 5.11 / 0.44 | 4.98 ± 0.22 |
| 6 network + age, position | 5.44 / 0.75 | 5.00 / 0.44 | 5.09 ± 0.18 |
| 9 network, two layers of 4 | 4.19 / 0.25 | 4.33 / 0.44 | 4.49 ± 0.26 |
| 11 linear + national goals | 4.62 / 0.44 | 5.33 / 0.56 | – |
| 12 network + national, club goals | 5.62 / 0.88 | 5.00 / 0.78 | 5.20 ± 0.19 |
| 14 ranking network + national, club goals | 5.56 / 1.12 | 4.78 / 0.89 | 5.27 ± 0.29 |
| 15 ranking linear + national, club goals | 5.88 / 0.62 | 5.11 / 1.00 | – |

- **The final model does not clearly beat the simplest baseline.** Ranking nominees by where
  they finished in the previous edition gets 5.33 test hits to run 13's 5.44, and ranking by
  major titles gets 4.89. The paired test against previous-edition rank (below) finds no clear
  difference either way.
  Previous-edition rank's test hits per year: 2016: 4, 2017: 6, 2018: 5, 2019: 4, 2021: 7,
  2022: 6, 2023: 6, 2024: 7, 2025: 3. Its held-out figure starts at 2001, since 2000 has no
  previous edition in the data.
- The heuristic ties often (its scores are whole trophy counts plus stage / 10), so its number
  depends on the tie order: over 20 tie orders it averages 4.49 hits (range 4.11–4.67). The
  baselines tie too: previous-edition rank averages 5.34 (5.33–5.44) and major winners 4.97
  (4.67–5.22).
- **Final model: run 13**, where the old rule picked run 15. The change comes from the ranking
  step now needing the same margin as network vs linear. That amendment was made while run 15's
  lower test score (then 5.00 vs 5.44) was already in this README, and the rule as a whole was rewritten
  after the test years had been seen (see "Choosing a model"), so run 13's test score is not a
  clean estimate either.
- Club goals were the biggest gain on the held-out years: Spearman rose from 0.21 to 0.39 (runs 11 →
  13). On test, they and training to rank roughly tie with national goals alone.
- Networks never clearly beat the linear models. Wider or deeper networks had higher validation
  loss and no clear gain in hits, and results vary between seeds by up to half a hit per edition.
- Blanks are not spread the same way in training and test. In 2016–2025 a missing club-goal value
  is more often a top-10 player than in 2000–2015 (45% vs 29% for league goals). Some of the gain on the held-out
  years may not carry over to test for that reason.

### Which inputs matter (ablation)

`--ablation` refits run 13 once per input column with that column left out, on leave-one-year-out
2000–2015 only (no test or 2026 number is used), and compares held-out hits per edition with the
full model (6.00), paired as in model selection:

| Left out | Held-out hits | Diff vs full [95%] |
|---|---|---|
| League goals | 4.94 | **−1.06 [−1.50, −0.56]**, helps |
| World Cup titles | 5.56 | **−0.44 [−0.81, −0.12]**, helps |
| National goals | 5.75 | −0.25 [−0.56, +0.06] |
| League, UCL or Euro titles (each) | 5.81 | −0.19 |
| Other club or international titles | 5.88 / 5.94 | −0.12 / −0.06 |
| Cup titles, tournament stage, UCL goals (each) | 6.00 | 0.00, mixed by edition |
| UEL titles, Copa América titles, other club goals (each, or all three together) | 6.00 | 0.00 [0.00, 0.00] |

No column is clearly better left out. League goals carry most of the club-goal gain (runs 11 → 13).
UEL titles, Copa América titles and other club goals change no held-out top 10, alone or together
(validation loss 0.0821 vs 0.0834 without all three). The model was not switched to that smaller
version: its hits are identical, and it would mean another look at 2016–2025. It is a candidate to
fix before 2027 (issue #6). With 14 single-column tests, the World Cup result could be chance.

### How sure are these numbers?

The test set has only 9 editions, and a model's hits move by more than one from edition to
edition. A test mean is therefore known only to about ±0.8 hits (95% bootstrap over editions):
run 13 gets 5.44 hits [4.78, 6.11] and 1.00 exact [0.44, 1.56]. Most rows of the table are within
that margin of each other, so read them as roughly equal, not as a ranking. The 5-seed spreads in
the table are far smaller and do not measure this.

The final model and the best baseline (previous-edition rank, the best on held-out 2000–2015
hits) are also compared edition by edition, which is more sensitive than comparing two intervals.
Each side is first averaged over its seeds or its 20 tie orders. Run 13 minus the baseline:

| | Mean diff | Bootstrap 95% | t-interval 95% | Verdict |
|---|---|---|---|---|
| Hits | +0.10 | [−0.69, +0.89] | [−0.88, +1.08] | no clear difference |
| Exact | +0.15 | [−0.23, +0.53] | [−0.32, +0.62] | no clear difference |

A win or loss is called only if both intervals exclude 0, because a percentile bootstrap runs
narrow on 9 editions. NDCG@10 is 0.615 for run 13 and 0.618 for the baseline, level. Run 13 named
the winner in 5 of 9 editions and the baseline in 2 of 9, the one place the model looks better,
but 9 editions is too few to rely on. Per-edition numbers: `results/per_edition.csv`.

Hits are raw counts, not hits above chance. Every test edition has 30 nominees (chance: 3.33
hits), so this only matters next to the held-out 2000–2015 figures, where lists ran 23–35.

### 2026

| | Hits | Exact | Spearman |
|---|---|---|---|
| **First blind 2026 prediction**: run 11, refit on 2000–2025 | **7** | **0** | **0.43** |
| Second, post hoc scoring made after further development: run 15, refit on 2000–2025 | 6 | 2 | 0.51 |
| Third, post hoc, after the Keras port (28 Nov 2026): run 13, the current pick, refit on 2000–2025 | 6 | 2 | 0.47 |
| Previous edition's rank (no learning) | 5 | 0 | – |

Only run 11's score is a blind result. Between the two scorings club goals and the ranking runs
were added and run 15 became the pick, so run 15's score is not a prediction, and nor is run 13's. On one edition 7, 6 and 5 hits cannot be told apart: a
model's hits move by more than one from edition to edition (see "How sure are these numbers?").
The first two scores predate the tie-break fix (ties went to the player who really finished higher)
and used the old 2026 window (1 Aug 2025 –
31 Jul 2026, deadline estimated); the features now use the published window, 3 Aug 2025 –
19 Jul 2026 (stated in the edition's Wikipedia article), with voting closed 28 Sep 2026 (press).
Season windows (2022 on) are read from each edition's article where it states them; this also
moved the 2025 window end to 13 Jul 2025, the Club World Cup final. Run 13's third scoring has the tie-break fix, the published window and the later feature fixes. All
three were computed with `intl_tournament_*` blank
for 29 of 30 nominees (StatsBomb has no 2026 World Cup, see `data/features/gaps.md`); the runs
scored here do not use those columns. The first clean out-of-sample result will be 2027,
predicted and committed before its ceremony.

Run 15's post hoc top 10:

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Predicted (actual rank) | Kane (1) | Mbappé (2) | Haaland (8) | Fabián Ruiz (10) | Dembélé (7) | Ferran Torres (16) | Lautaro Martínez (22) | Kvaratskhelia (6) | Vitinha (14) | Nuno Mendes (23) |
| Actual | Kane | Mbappé | Yamal | Rodri | Messi | Kvaratskhelia | Dembélé | Haaland | Olise | Fabián Ruiz |
