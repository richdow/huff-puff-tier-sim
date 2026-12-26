# Huff N' Puff Tier Ladder Sim

Estimated RNG slot simulator and tier-ladder study tool for **Huff n' Lots of Puff** and **Huff n' More Puff** (100% offline single-file web app built for iPhone portrait & landscape).

- **Live app:** https://richdow.github.io/huff-puff-tier-sim/
- **Separate manual casino-floor logger:** https://richdow.github.io/huff-puff-tier-ladder/ (uses its own separate `localStorage` key)

## Features
- **Game-specific 5×3, 243-ways RNG engines** (`crypto.getRandomValues`) modeled separately for **Huff n' Lots of Puff** (Straw/Wood/Mansion/Palace houses, Free Spins 6+ Hats, Buzz Saw, Super Wheel / Palaces) and **Huff n' More Puff** (Straw/Wood/Mansion houses resetting each bonus, Free Spins 6+ Hats, Wheel Feature with Buzz Saw / Mega Hat / Mansions / Jackpots).
- **Calibrated ~90% modeled RTP** (~89.3%–90.7% across 100,000-spin Monte Carlo runs), ~27–28% base hit frequency, and ~1 in 93–99 feature trigger rate so realistic dry stretches (60/83 cold chairs) and occasional big hits both happen naturally.
- **Tier Ladder & Walk Discipline**: Single spin, Batch of N spins (auto-stops on Feature trigger or Walk/Hard-Wall/Bankroll rule), full-screen animated house celebrations, custom meter tags per denom, session summary & log export.

## Disclaimer
Estimated RNG simulator and study tool only — **not real-money gambling** and **not official Light & Wonder PAR sheet odds**. No tier ladder or strategy can beat a slot machine over the long term; every spin has negative expected value.
