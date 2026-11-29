# Grainy — Kibo Arena

JP グレイニー · id `500419` · element Wood Attribute, Earth · tier 5 · race Unique, Scale · role Healing

[← Grainy](../kibo/Grainy.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Tasty Wheat Seeds — Arena Special Skill

id `50041904` · JP おいしい麦の種 · internal 美味麦种 · element Wood Attribute

Fires wheat seeds, restoring Energy and HP to nearby allied Kibo. Also grants on-field allied Kibo an effect that restores their this Kibo's Energy every 1s while waiting to deploy. Can stack.

> Fires wheat seeds 3 times, each restoring HP to nearby allied Kibo equal to 1.8% of this Kibo's Max HP and 18 Energy. Also grants allied Kibo on the field 1 stack of a buff. While off-field, restores 10 Energy to self every second. Max 3 stacks.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500419003` **Sp** — 【擂台】粒粒蜥-增加能量 · maxCount -1, combineType Cover, combineNumber 1, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#18\|2#0\|7#10000` |

- `500419004` **Damage** — 【擂台】粒粒蜥-回复生命值 (百分比固定回血) · maxCount -1, combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*180)/10000` | `1#180\|2#0\|7#10000` |

- `500419007` **ChangeProperty** — 【擂台】粒粒大王-提升后台回能 · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `10` | `1#10\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020421` · JP 特性 · internal 播种

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510204211` **ChangeProperty** — 【擂台】粒粒大王-生命值上升15% · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000/10000` | `1#2000\|2#0\|7#10000` |
