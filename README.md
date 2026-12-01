# Funniest Gym Excuse v2

[![make.fun · u-ronigrv-the-funniest-gym-excuse-59c7324c](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![rank](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/egisiqotuje08/funniest-gym-excuse-v2/rank.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![reward](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/egisiqotuje08/funniest-gym-excuse-v2/reward.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)

My entry for the Make.fun competition **The Funniest Gym Excuse**: a one-line excuse for skipping the gym today, 137 characters: **"I'm skipping the gym today: at 5:58, the gym app froze while I checked in; the front-desk guy saw me rage-tapping and entered it as HIIT."** The check-in froze, the rage-tapping did not, and the front desk logged the fury as high-intensity interval training - so the workout, technically, happened.

## What it does

`main.ts` holds the entry as a single constant and writes it to `entry.txt` (137 characters, one line, no newline), then prints the character count. The competition's only gate is length (1-200 characters); the program validates nothing else and needs no input.

## How to run

```sh
node main.ts
```

Node runs TypeScript directly; no build step, no dependencies. Output:

```text
entry.txt written (137 chars): I'm skipping the gym today: at 5:58, the gym app froze while I checked in; the front-desk guy saw me rage-tapping and entered it as HIIT.
```

Repeated runs produce the same file byte for byte.

## License

MIT, see [LICENSE](LICENSE).
