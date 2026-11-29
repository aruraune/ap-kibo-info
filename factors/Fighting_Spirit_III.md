# Fighting Spirit III

[← factors](README.md)

JP 闘志・卓越 · id `532043` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Fighting Spirit III

id `532043` · JP 闘志・卓越 · internal 奋发·卓越

After this Kibo deals DMG, increases its ATK by 0.8%, up to 16%, for 16s.

> After this Kibo deals DMG, increases its ATK by 0.8%, up to 16%, for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532043002` **ChangeProperty** — 攻击提高2%，持续16秒，最高提高40% · maxCount -1, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `80/10000` | `1#80\|2#0` |

## Kibo that list it

- [Autamit](../kibo/Autamit.md) — innate factor pool
- [Bomark](../kibo/Bomark.md) — innate factor pool
- [Fearclaw](../kibo/Fearclaw.md) — innate factor pool
- [Kirami](../kibo/Kirami.md) — innate factor pool
- [Maelshark](../kibo/Maelshark.md) — innate factor pool
- [Nightmit](../kibo/Nightmit.md) — innate factor pool
- [Rageshark](../kibo/Rageshark.md) — innate factor pool
- [Scareclaw](../kibo/Scareclaw.md) — innate factor pool
- [Starmy](../kibo/Starmy.md) — innate factor pool
