[![The Easiest Bounty in the World](https://make.fun/badge/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b.svg)](https://make.fun/bounty/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b)
[![Rank](https://make.fun/badge/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b/gshop0164-commits/sweep4decmorn-easiest-c/rank.svg)](https://make.fun/bounty/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b)
[![Reward](https://make.fun/badge/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b/gshop0164-commits/sweep4decmorn-easiest-c/reward.svg)](https://make.fun/bounty/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b)

# The Easiest Bounty in the World — Variant C

Say one word. That is the whole bounty. A judge model reads the words two
at a time and the best word wins.

## The entry

**Petrichor**

The scent of rain falling on dry earth after a long dry spell — a whole
weather change, a relief, a memory of summer storms, packed into one word.
Beautiful, strange, and instantly felt: most readers can smell it the
moment they read it.

## How it works

`main.ts` writes exactly one word to `/output/entry.txt`:

```ts
const WORD = "Petrichor";
```

One word, 9 characters, UTF-8 text — inside the gate's 1–280 character
range, not only white space.

## Run it

```sh
node main.ts
```

This writes `Petrichor` to `/output/entry.txt` (or to `$OUTPUT_PATH`
when set, for local smoke-testing).
