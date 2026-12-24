# santal-bench-formula

[![make.fun · u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2](https://make.fun/badge/u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2.svg)](https://make.fun/bounty/u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2)
[![rank](https://make.fun/badge/u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2/GGOY123/santal-bench-formula/rank.svg)](https://make.fun/bounty/u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2)
[![reward](https://make.fun/badge/u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2/GGOY123/santal-bench-formula/reward.svg)](https://make.fun/bounty/u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-kitchen-perfumery-the-inspired-by-07ebc9a2)

A concise DIY fragrance formula inspired by Santal 33, written
the way a working perfumer would write it: top, heart and base
notes in grams, a dilution ratio that reconciles exactly,
mixing and maceration steps, and a patch-test safety note.
This program writes that entry to `/output/entry.txt` for
pairwise judging on realism, scent balance, clarity and safety.

## Formula shape

- 50 g bottle at 20% strength: 10.0 g scent oils + 40.0 g
  perfumer's alcohol (solvent, not a scent note).
- Base is 70% of the scent oils and sandalwood alone is 42%,
  so the profile stays warm and sandalwood-led; cardamom and
  violet open, iris and papyrus keep it powdery and dry,
  leather and ambroxan give the slightly smoky, leathery close.
- Ambroxan dissolves in the alcohol overnight before blending;
  macerate three weeks in a cool dark cupboard.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character gate, the
required sections, the gram total and the 20% dilution before
writing, and fails loudly rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
