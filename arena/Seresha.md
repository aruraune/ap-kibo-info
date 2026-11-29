# Seresha — Kibo Arena

JP セレーシャ · id `500537` · element Wood Attribute, Light · tier 8 · race Fantasy, Spirit · role Healing

[← Seresha](../kibo/Seresha.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Bountiful Field — Arena Special Skill

id `50053705` · JP 豊穣領域 · internal 丰收领域 · element Light

Creates a field of abundance, continuously restoring HP to allied Kibo inside and increasing their Wood and Light DMG.

> Creates a field of abundance for 8s. Every 1s, restores 2% of each allied Kibo's Max HP to that Kibo while inside. Increases the Wood and Light DMG dealt by allied Kibo inside by 20% each.

**Cooldown in the Kibo Arena:** 13.8 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Harvest Goddess - Domain healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `500537011` (ConfigTDamageElementParams) · combineType Block, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Harvest Goddess - Domain - Wood DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `500537012` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Harvest Goddess - Domain - Light DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `500537013` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

## Trait — Arena Trait

id `51020537` · JP 特性 · internal 丰饶

Increases this Kibo's Healing Bonus and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field.

> Increases own Healing Bonus by 30% and reduces Max HP by 10%. While off-field, restores 25 own Energy per second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Koresha - Passive - HP decrease — 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -10% |

  <details><summary>raw data</summary>

  element `510205371` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0`

  </details>

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Koresha - Passive - Healing effect increase — 42%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 3000 |

  <details><summary>raw data</summary>

  element `510205372` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0`

  </details>
