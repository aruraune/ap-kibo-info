# Vindest — Kibo Arena

JP バインデスト · id `500149` · element Wood Attribute · tier 1 · race Fantasy, Elemental · role Attack

[← Vindest](../kibo/Vindest.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Overgrowing Vines — Arena Special Skill

id `50014905` · JP 繁茂する蔓 · internal 繁生枝蔓 · element Wood Attribute

Attacks enemies, dealing Wood DMG and inflicting "Bind". "Bind": The target cannot move.

> Summons branches that strike ahead, dealing Wood DMG equal to 342% of ATK to enemies and inflicting "Bind" for 5s. "Bind": The bearer cannot move.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Branching Bloom - damage over time — 5% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 342% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500149005` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#34200\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Bind control effect*

  | Lv | duration |  |
  |---|---|
  | 1 | 5 s |  |

  <details><summary>raw data</summary>

  element `500149006` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 11 `A` (ms)

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020149` · JP 特性 · internal 能量充盈

While on-field, increases the Energy Recovery Efficiency of allied Wood Kibo on the field. When near death, restores Energy to allied Wood Kibo. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases Energy Recovery Efficiency of allied Wood Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Wood Kibo. While off-field, restores 25 own Energy per second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Vine Sprite - Energy Surge - energy regen effect — Wood attribute Kibo energy regen efficiency +20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 2 s | 2000 |

  <details><summary>raw data</summary>

  element `510201493` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Vine Sprite - Energy Surge - death energy regen — Instantly gain 300 energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510201494` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>
