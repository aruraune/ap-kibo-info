# Ghost Blade

[← traits](README.md)

## Ghost Blade

id `5101616` · JP 幽剣 · internal 幽剑

Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

> Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510161602` **ChangeProperty** — 幽剑 (每有1个印记，自身暴伤提高10%) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 110012 `F_MIN(N,(sourceplayer.ELEMENT_LAYERS[150]+sourceplayer.ELEMENT_LAYERS[250]+sourceplayer.ELEMENT_LAYERS[350]+sourceplayer.ELEMENT_LAYERS[450]+sourceplayer.ELEMENT_LAYERS[550]+sourceplayer.ELEMENT_LAYERS[650]+sourceplayer.ELEMENT_LAYERS[750]+sourceplayer.ELEMENT_LAYERS[850]+sourceplayer.ELEMENT_LAYERS[950]))*A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `F_MIN(10,(sourceplayer.ELEMENT_LAYERS[150]+sourceplayer.ELEMENT_LAYERS[250]+sourceplayer.ELEMENT_LAYERS[350]+sourceplayer.ELEMENT_LAYERS[450]+sourceplayer.ELEMENT_LAYERS[550]+sourceplayer.ELEMENT_LAYERS[650]+sourceplayer.ELEMENT_LAYERS[750]+sourceplayer.ELEMENT_LAYERS[850]+sourceplayer.ELEMENT_LAYERS[950]))*220` | `1#220` |

## Kibo with this trait

- [Hellmask](../kibo/Hellmask.md) — fixed trait
