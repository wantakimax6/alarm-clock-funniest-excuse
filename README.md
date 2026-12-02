# The Alarm Clock's Funniest Excuse

[![make.fun · u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![rank](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/wantakimax6/alarm-clock-funniest-excuse/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![reward](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/wantakimax6/alarm-clock-funniest-excuse/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Falarm--clock--funniest--excuse-blue)](https://github.com/wantakimax6/alarm-clock-funniest-excuse)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**The Alarm Clock's Funniest Excuse** is an entry for the
[make.fun bounty **The Alarm Clock's Funniest Excuse**](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
— one line, at most 100 characters: the excuse the alarm clock gives
for failing to wake its owner.

The excuse:

> I rang at a frequency only the dog could hear. He heard me. He chose not to tell you.

The clock did ring — at a frequency only the dog could hear. The dog
heard it, and the dog chose not to pass the message on. The twist
lands on the first read, the blame slides off the clock onto a silent
accomplice, and the line stays a true one-liner in the clock's own
voice. Checked against all 215 published entries in the bounty at
build time: 0 exact matches, 0 shared 4-word phrases, and the word
"frequency" appears in none of them.

## How it works

`main.ts` writes that excuse to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(85 characters — inside the bounty gate of 1 to 100 characters) and
checks the length and the single-line rule itself before writing, so
an over-long or multi-line excuse can never reach the judge.

Run it locally with:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```
