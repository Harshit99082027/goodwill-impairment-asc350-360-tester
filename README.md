# Goodwill Impairment ASC 350 and 360 Tester

## What this is
DCF fair-value test for 12 simulated reporting units against carrying amount, impairment capped at allocated goodwill per ASC 350, plus an ASC 360 undiscounted-cash-flow recoverability check on asset groups. 4 units fail, total impairment Rs 180.8 crore, worst headroom -25.8%. 1 asset groups also fail recoverability, flagging where a fair-value measurement would follow.

## Method
Python analysis on simulated data, labelled simulated throughout. Inputs, allocation/test logic and sensitivities are in the CSV outputs in this folder; the build script and findings.json sit in the parent project folder.

## Limitations
Simulated data only; this models ASC 805/350/360/718 and 409A mechanics for learning and interview discussion. It is not a valuation opinion, not audit evidence, and does not use Capital IQ, Thomson Reuters or live market data.

## How to run
Run the parent build script with Python 3 and numpy; it regenerates the CSV outputs and findings.json deterministically (seed 42).

## Action and impact
Finding: Rs 180.8 crore impairment in 4 of 12 simulated units. Action: recognise the charge, separate the 1 ASC 360 failure, put the 1 unit under 5% headroom (Rs 97.0 crore goodwill) on quarterly watchlist. Impact: remaining goodwill Rs 1298.6 crore carried with the at-risk unit named, not buried. Simulated data.
