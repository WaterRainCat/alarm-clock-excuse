# alarm-clock-excuse

[![make.fun](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496)
[![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496/WaterRainCat/alarm-clock-excuse/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496/leaderboard)
[![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496/WaterRainCat/alarm-clock-excuse/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496)

An entry for the make.fun **The Funniest One-Line Excuse Your Alarm Clock
Gave for Not Waking You**: one funny line, in the alarm clock's own voice,
at most 200 characters.

> I did wake you at 7 — you hit snooze with ninja reflexes and a liar's promise of 'just nine minutes.'

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to write
to a different directory instead:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic (temporary file plus rename) and the
resulting file has mode 0644. See `IDEA.md` for the candidate lines considered
and why this one was chosen.
