# Toon Blast: a second chance after losing a Crown Rush streak

An independent product case study. Crown Rush gives Toon Blast players stronger starting boosters for every win in a row and takes them all away after one loss. **Comeback Assist** is my proposal for that moment: a player who loses at the maximum tier gets one Rocket and one Bomb on the next attempt.

**Answer:** measure how many players it would reach before building it. If 10% of weekly players qualify, it is worth testing. At 5% it is not.

[Read the 4-page case study](Toon_Blast_Crown_Rush_Case_Study.pdf) · [Open the notebook](Crown_Rush_Sizing_and_Power.ipynb)

All inputs are my own assumptions. I had no access to Toon Blast data, and no experiment was run.

## Is it worth building?

I set the bar at 0.05 percentage points (pp) of extra day-7 returns across all weekly players. With 5% of players eligible and a +5 pp higher retry rate, the feature brings 0.025 pp, half of what it needs.

![Combinations of eligible share and retry uplift that meet the bar. The base case of 5% eligible and +5 pp falls short, and 10% eligible at +5 pp meets it](figures/decision_line.png)

## The 5% is the weak spot

The Crown Rush rules are enough to estimate the share from how many levels people attempt and how often they win. A player who attempts one level a day and wins half of them has a 25% chance of a maximum-tier loss in a week.

![Chance of a maximum-tier loss in a week by number of attempts, for win rates of 40, 50 and 60 percent](figures/weekly_reach.png)

If two in five weekly players play that much, the feature reaches 10% and passes the bar. The game team could check this with one query.

## The experiment

- Players are assigned at their first maximum-tier loss, after they decline the extra moves.
- The primary metric is retry within 24 hours. Revenue and extra-move purchases are guardrails.
- It needs 3,068 players to detect +5 pp, or 8,468 to detect +3 pp (5% significance, 80% power, 40% baseline).
- It cannot confirm the day-7 effect. That would take about 157,000 players per group.

The case study also covers the alternatives, the revenue break-even and what would make me stop.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Crown_Rush_Sizing_and_Power.ipynb
```

Every assumption is in the first code cell. Change one and rerun to see how the decision moves.

Not affiliated with or endorsed by Peak.
