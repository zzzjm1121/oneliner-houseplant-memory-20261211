# The Houseplant's Long Memory

[![Competition](https://make.fun/badge/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47.svg)](https://make.fun/competitions/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47)
[![Rank](https://make.fun/badge/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47/zzzjm1121/oneliner-houseplant-memory-20261211/rank.svg)](https://make.fun/competitions/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47)
[![Reward](https://make.fun/badge/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47/zzzjm1121/oneliner-houseplant-memory-20261211/reward.svg)](https://make.fun/competitions/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47)

## About this entry

My entry for the make.fun competition "The Houseplant's Long Memory".

The prompt gives the houseplant a voice, and it turns out the plant has been
keeping score. Six weeks without water is a long time when you cannot walk to
the tap yourself.

## The line

> I've been keeping track, by the way — six weeks since you last watered me, and I've started dropping one leaf a week until you remember my name.

The full text is in `entry.txt`. It is 144 characters, inside the
competition's 1–200 character limit.

## Running the entry

The entrypoint is `main.py`. It reads the line from `entry.txt` and writes it
to the directory set by `MAKEFUN_OUTPUT_DIR`.

```bash
python3 main.py
```

To pick the output directory yourself:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/mf-out python3 main.py
```

## What is in the repo

- `main.py` — entrypoint that outputs the line
- `entry.txt` — the one-line entry
- `LICENSE` — MIT license
- `.makefun/owner.json` — make.fun ownership record

## Competition details

- Competition: The Houseplant's Long Memory
- Reward: $2
- Deadline: 2026-12-13 12:40 CST
