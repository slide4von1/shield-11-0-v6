<!-- Created: 2026-07-30 -->

# Sheffield Shield 11-0

A single-file browser game. Spin for Sheffield Shield players across four decades, draft an XI, then simulate a season and try to go 11-0.

Everything lives in `index.html`: layout, logic, player data, and the season simulation. There is no build step and no dependencies. Open the file in a browser and it runs.

## Choices before the draft

Two selectors on the front page, and they are independent of one another.

**What you get told.** Classic shows overall ratings on every player card. Expert shows names and positions only, and gives you one respin instead of two.

**How your respins work.** Either two respins that reroll the state and the era together, or one respin for the state and one for the era, each keeping the other reel where it is. Respins are a whole-draft allowance either way, not a per-round one. A partial reroll always moves its reel, so a respin can never land you back where you started.

## The match model

Every result comes from four innings. You win by taking twenty wickets inside the overs, you draw because the clock or the weather beat you, and you lose because your batting or your spine went and theirs did not.

Innings totals are a sum of partnerships, each drawn from an Erlang distribution whose mean is the runs-per-wicket the model computes for that exact matchup on that exact surface. Captains declare, both in the first innings and the third, and a declaration is only made when the target sits past the most the opposition could physically make in the overs being handed over — bounded by their ten wickets as well as by the clock.

Weather is drawn once per match before a ball is bowled. About half of all matches lose some overs, a minority lose most of a day, and a few lose days. A drawn match that lost thirty overs or more is reported as rain affected rather than as a generic draw, and the scorecard says how many overs went.

Draws are common, as they are in the Shield. Between evenly matched sides roughly half of all four-day matches finish without a result.

## Difficulty

Your finished XI gets a team score from 0 to 100, built from BAT, ATTACK, SPINE, and BALANCE. Attack and spine carry the most weight, because the hardest thing to do in four-day cricket is force a result.

There is one difficulty dial, `DIFF.rival`, which shifts every rival state's strength. It is solved offline rather than in the browser, so the page just opens with no calibration step. Change the player pool or the match model and it has to be re-solved:

```
node sim-test.js --solve
```

Paste the answer into `DIFF` in the core script block. The target is a 1-2% chance of going 11-0 for a side drafted the way a human actually drafts one.

## Testing

Two harnesses, both of which lift the core script block straight out of `index.html` and evaluate it, so they physically cannot drift from what the browser runs.

```
node sim-test.js             full report and assertions; exit 1 on failure
node sim-test.js --quick     10x fewer seasons, for iterating
node sim-test.js --solve     re-solve DIFF.rival
node sim-test.js --ratings   rating audit and pool depth only
node sim-match-audit.js      innings-total distribution, draw rates, rain
```

`sim-test.js` answers "is this the right difficulty". `sim-match-audit.js` answers "does this look like cricket": where innings totals sit, how often matches are drawn and why, and whether any of the old pathologies have come back.

One assertion in `sim-test.js` is known to fail, and it failed in v5 too: the rating bands sit above their target curve, with 85-89 at 15.7% against a target of 11%. That is a property of the player pool rather than of the match model, and nothing in v6 touches the ratings.

## Editing the data

Near the top of the `<script id="core">` block:

- `PLAYERS` is the player array. Each entry is `P(name, state, decade, roles, rating, credential)`. States are `nsw vic sa qld wa tas`, decades are `1990s 2000s 2010s 2020s`, and roles are `open top mid ar keeper spin pace` with the first role listed treated as primary.
- `MODEL` holds every number the match model turns on, each with a note on what it does and what broke when it was set differently.
- `WEATHER` holds the rain weights.

The ratings are editorial judgement calls rather than official first-class statistics, and the pools are a starter set of well-known names rather than full squads. The game never presents an invented figure as a real career stat.
