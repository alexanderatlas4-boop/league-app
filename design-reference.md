# Graphics style guide — Mickey Mouse Fantasy League

Reference: The Athletic / NYT "2026 NFL Playoff Simulator" (team season-projections page,
#detailedcharts). Captured Nov 29, 2026. Use this as the look/feel target for playoff
pictures, cage race, projected finish, and any future league graphic.

## The big shift from what we have now

Our graphics are dark (#0A0E14 + gold, Anton headlines) — broadcast/ESPN-bumper style.
The Athletic is the opposite: a light editorial canvas where **the data is the only
colored thing on the page**. It reads as more credible and the numbers pop harder,
because nothing competes with them.

Recommendation: keep the dark treatment for hype pieces (the twin montage, recap
headers) and move the *analytical* graphics — playoff picture, cage race, projected
finish, bracket — to the editorial palette below.

## Palette

| Role | Value | Use |
|---|---|---|
| Canvas | `#F7F6F2` warm off-white | page background |
| Ink | `#121212` | headlines, record labels |
| Muted ink | `#5A5A5A` | captions, axis labels |
| Good (deep) | `#0E5C52` teal-green | clinched / high probability |
| Good (light) | `#9FD4C9` → `#D9EDE8` | probability ramp, low end |
| Bad (deep) | `#7A4A12` bronze | eliminated / "Out" |
| Bad (light) | `#E8C98A` | low-probability bad outcome |
| Rule / grid | `#DADADA` hairline | table rules, axis lines |

Two hues only. Intensity = magnitude. Never more than two semantic colors in one chart.

## Type

- Headlines: serif, possessive and specific — "How Ganton's chances have changed",
  not "Playoff Odds". Sentence-ish, ~34px.
- The hero number: **enormous** (60–90px), colored, with a tiny label under it.
  The percentage *is* the graphic.
- Everything else: sans, 11–13px, uppercase micro-labels for column heads.
- Our Anton is too loud for this mode — use a real serif for headlines and Inter for data.

## The five chart patterns worth stealing

1. **Outcome flow (Sankey).** Current record as one bar on the left, splitting into
   Make playoffs / Out, then fanning into specific seeds on the right with a percentage
   per endpoint. Gives the whole season's possibility space in one read.
   → Our version: current record → playoffs/miss → seed 1–6 / 7–10 / last place.

2. **Likeliest-records bars with cut lines.** Every possible final record as a row,
   horizontal bar = likelihood, and **dashed rules across the chart** labeled
   ">99% make playoffs" and "<1% make playoffs". Records above the top line are teal,
   the middle band is gray, below is nothing. Impossible records still get a row with
   an em dash — showing the dead range is part of the point.
   → This is the single best idea on the page. Turns a distribution into a verdict.

3. **Record × seed heatmap.** Rows = final records, columns = each seed plus "Out",
   with spanning column groups ("Win division" / "Earn wild card"). Cells colored by
   probability, blank when ~0 (never "0%"). Reads both directions: "what does 8-6 get
   me" and "what do I need for a bye".
   → Direct fit for us: rows 7-7 … 11-3, columns seed 1–6 / out / last.

4. **Sparkline small multiples.** One stacked row per outcome (make playoffs, bye,
   title, last place), each a filled area chart across weeks, all sharing a vertical
   "Week 12" marker, with the current value as a labeled dot at the right edge.
   Very light repeated y-axis (25/50/75/100).
   → We have 11 weeks of history, so this works today: how each manager's odds moved.

5. **Fan chart for projected record.** Center line = average wins, shaded 50% band,
   lighter 90% band, and the y-axis labeled with **actual records** (9-5, 8-6) rather
   than win counts. Legend written as a sentence: "Average: 9.2 wins · 50% chance:
   between 8-8-1 and 10-6-1 · 90% chance: between 7-9-1 and 11-5-1".

## Layout rules

- One idea per chart, stacked vertically, each under its own headline.
- A **plain-language caption under every chart** — two or three sentences on how to
  read it. The Athletic does this without exception and it's why the page feels easy.
- Sticky "Jump to a chart:" sub-nav, active item black and bold, the rest gray.
- Side rail of upcoming games with win-probability chips: filled for the favorite,
  outline for the underdog.
- Hairline rules, generous whitespace, no card shadows, no gradients except inside
  the flow diagram.
