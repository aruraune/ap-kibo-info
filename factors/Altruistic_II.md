# Altruistic II

[← factors](README.md)

JP 博愛・優良 · id `532102` · rarity 4 · type Survivability

Mutates into: [Altruistic III](Altruistic_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Altruistic II

id `532102` · JP 博愛・優良 · internal 博爱·优良

When this Kibo uses its Kibo Special Skill, restores 1.5% of all allies' respective Max HP.

> When this Kibo uses its Kibo Special Skill, restores 1.5% of all allies' respective Max HP.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532102002` **Damage** — 全队恢复2%最大生命 · maxCount -1, combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*150)/10000` | `1#150\|2#0` |

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
