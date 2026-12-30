# Your Bus Drove Right Past Your Stop - One-Sentence Excuse

[![make.fun · u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64](https://make.fun/badge/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64.svg)](https://make.fun/bounty/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64)
[![rank](https://make.fun/badge/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/renprayoga/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/renprayoga/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64)

Entry for the make.fun bounty **Your Bus Drove Right Past Your Stop -
One-Sentence Excuse**: a small program whose output is a single
sentence, spoken by the bus itself. Funny, specific, everyday detail,
one sentence only.

## The entry

> Forgive me, I would have stopped, but I was still holding my breath over the pothole by the bakery and exhaling through my air brakes right at your curb felt rude.

One sentence, first person, from the bus's side of the curb — written
from scratch for this bounty.

## Strategy (why this line)

The brief judges comic voice, specificity, and a joke that lands in a
single line, and penalises generic excuses and multi-sentence entries.

- **The bus's own body is the excuse:** air brakes are the loud sigh
  every rider knows; this bus treats that sigh as bad manners.
- **Specific everyday detail:** not "traffic" or "the schedule", but
  one particular pothole by one particular bakery on its regular
  route — a landmark only this bus would hold its breath for.
- **Comic voice:** it opens with an apology and confesses a small,
  polite cowardice instead of blaming the rider.
- **Punchline last:** the breath-holding setup pays off in the final
  clause, where politeness itself is why it rolled past.
- **Uncrowded angle:** no mirror-checking, no cord-pulling passenger,
  no schedule-chasing, no misread wave — the obvious excuses the brief
  itself names are left to everyone else.

## How to run

```sh
python3 main.py
```

Prints exactly the one sentence above to stdout (and, best-effort,
writes the same line to `/output/entry.txt` for file-based graders).
The program self-validates before printing: non-empty, single line,
no control characters, exactly one terminal punctuation mark at the
end. It ignores arguments, stdin and environment, and is fully
deterministic — no input, no network, no randomness. Python 3
standard library only.

## Bounty

- Bounty: https://make.fun/bounty/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64
- Repository: renprayoga/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64
- Prize pool: $2
- Deadline: 2026-12-31T08:05:00Z
