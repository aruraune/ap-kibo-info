# Full of Energy

[← factors](README.md)

JP 元気いっぱい · id `533803` · rarity 6 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 0 of 19200 (0.00%), pool 1002: weight 0 of 19900 (0.00%)

## Full of Energy

id `533803` · JP 元気いっぱい · internal 元气满满

Every 8s, this Kibo and its partner each restore 4% of their own Max HP.

> Every 8s, restores 15.5% of Max HP to self and partner, based on their respective Max HP.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533803002` **Damage** — 每8秒恢复自身与角色1.2%生命值 · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*400)/10000` | `1#400\|2#0` |

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — shiny factor pool
- [Fiar](../kibo/Fiar.md) — shiny factor pool
- [Graintarg](../kibo/Graintarg.md) — shiny factor pool
- [Grainy](../kibo/Grainy.md) — shiny factor pool
- [Grenard](../kibo/Grenard.md) — shiny factor pool
- [Homiro](../kibo/Homiro.md) — shiny factor pool
- [Melomey](../kibo/Melomey.md) — shiny factor pool
- [Picarin](../kibo/Picarin.md) — shiny factor pool
- [Popoty](../kibo/Popoty.md) — shiny factor pool
- [Rainel](../kibo/Rainel.md) — shiny factor pool
- [Rainy](../kibo/Rainy.md) — shiny factor pool
- [Seresha](../kibo/Seresha.md) — shiny factor pool
- [Speekle](../kibo/Speekle.md) — shiny factor pool
- [Tidalest](../kibo/Tidalest.md) — shiny factor pool
- [Tsulief](../kibo/Tsulief.md) — shiny factor pool
- [Tsumo](../kibo/Tsumo.md) — shiny factor pool
- [Tsurnefi](../kibo/Tsurnefi.md) — shiny factor pool
- [Tweech](../kibo/Tweech.md) — shiny factor pool
- [Whoappo](../kibo/Whoappo.md) — shiny factor pool
