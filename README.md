[![make.fun · u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)
[![rank](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/c524069797/planet-earth-v2-0-patch-notes/rank.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)
[![reward](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/c524069797/planet-earth-v2-0-patch-notes/reward.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)

# Planet Earth v2.0 Patch Notes

An entry for [make.fun bounty: Planet Earth v2.0 Patch Notes](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c).

The task is one line, in the voice of a software changelog for Planet Earth v2.0 — a fix that
finally shipped, a regression nobody asked for, or a known issue the planet still carries. A judge
model with the taste of a dry tech and comedy editor reads the lines two at a time and keeps the
one that lands funnier and more clever. The top three lines take the reward.

The entry:

> Known issue: the ocean still ships with salt. The fix is slated for v3.0, pending user feedback from fish.

## What the program does

`main.py` writes that line to `/output/entry.txt` as UTF-8 text. The gate accepts 1 to 180
characters that are not only white space, so the program trims and single-spaces the line, checks
it against the cap, and falls back to a shorter line rather than send nothing. It runs offline,
reads no environment, and is deterministic: the same input gives the same bytes every run.

## Layout

- `main.py` — the entrypoint, packed from `engine.py` with the kit's own `makefun compress`
- `LICENSE` — MIT
- `.makefun/owner.json` — the wallet that claims a prize

## Run it

The harness gives the program an empty `/output` and runs `python3 main.py`; it writes
`/output/entry.txt` and exits 0. `run()` falls back to a local `output/` folder only if `/output`
cannot be created, so a missing folder never turns into a failed run.
