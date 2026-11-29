# Proactive III

[← factors](README.md)

JP 行動派・卓越 · id `532061` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Proactive III

id `532061` · JP 行動派・卓越 · internal 行动派·卓越

Every 10 times this Kibo deals DMG, increases its ATK by 17.5% for 8s. Does not stack.

> Every 10 times this Kibo deals DMG, increases its ATK by 17.5% for 8s. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532061002` **ChangeProperty** — 攻击力上升40%，持续到战斗结束 · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `1750/10000` | `1#1750\|2#0` |

## Kibo that list it

- [Boaraga](../kibo/Boaraga.md) — innate factor pool
- [Bromol](../kibo/Bromol.md) — innate factor pool
- [Bron](../kibo/Bron.md) — innate factor pool
- [Heavylo](../kibo/Heavylo.md) — innate factor pool
- [King Raga](../kibo/King_Raga.md) — innate factor pool
- [Nyahoo](../kibo/Nyahoo.md) — innate factor pool
- [Owlnighter](../kibo/Owlnighter.md) — innate factor pool
- [Pamora](../kibo/Pamora.md) — innate factor pool
- [Ponylo](../kibo/Ponylo.md) — innate factor pool
