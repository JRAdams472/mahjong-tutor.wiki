# The Card DSL

Each hand on the card is one line of space-separated groups. The letters mirror the card's colored suit letters — the same letter means the same suit, different letters mean different suits.

| Token | Meaning |
|---|---|
| `FF`, `JJ` | flowers, jokers |
| `1`–`9` | ranks |
| `a` `b` `c` | suit variables (same letter = same suit) |
| `0` | soap (white dragon) |
| `N E W S` | winds |
| `D` | the dragon matching the slot's suit (bam→green, crak→red, dot→white) |
| `X` `Y` `Z` | rank variables; `X1` means X+1 (all uses share the rank) |
| `|` inside a group | alternatives: `NNNN\|EEEE` |
| `2025a` | a year-style group — rank digits share one suit var |

Examples, written exactly as the card reads:

- `FF 2222a DDDDb 2222c` — flowers, a pung of 2s, a dragon kong, another 2s pung in a third suit
- `NN EE WW SSSS 2025a` — the winds plus the year group
- `11a 222a 3333a 444a 55a` — a consecutive run in one suit
- `FFF XX0a XX1a XXX2a XXXX3a` — three flowers, then a rank run with joker-fillable blocks

Each hand totals 14 tiles. The editor checks the count and shows the pattern as tile images while you type.
