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

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Grainy - Increase Energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `500419003` (ConfigTSpElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType SpElement

  Lv1: valueParam `1#18\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Grainy - Restore HP — Percentage-based fixed healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1.8% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `500419004` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#180\|2#0\|7#10000`

  </details>

- **SPR_SEC_BACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Graintarg - Increase Off-field Energy Regen*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10 |

  <details><summary>raw data</summary>

  element `500419007` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020421` · JP 特性 · internal 播种

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Graintarg - Max HP increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 20% |

  <details><summary>raw data</summary>

  element `510204211` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
