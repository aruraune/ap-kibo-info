# Shadiva — Kibo Arena

JP シェディーバ · id `500575` · element Dark, Wind · tier 5 · race Fantasy, Spirit · role Attack

[← Shadiva](../kibo/Shadiva.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Shadow Raid — Arena Special Skill

id `50057504` · JP 暗影襲撃 · internal 暗影袭 · element Dark

Deals Dark DMG to nearby enemies. Restores this Kibo's HP based on the "Corrosion" stacks on itself and its target. "Corrosion": Deals Non-elemental DMG and Fixed DMG to the target every 1s. Stacks.

> Builds up energy and detonates it, dealing Dark DMG equal to 287% of ATK to nearby enemies. Each time this Kibo Special Skill hits, restores HP equal to 3% of own ATK per 1 stack of "Corrosion" on itself and the target. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown in the Kibo Arena:** 5.666 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Burst Major Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 78% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500575008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7800\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Lifesteal damage - First hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 63% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500575009` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6300\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dash Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 146% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500575011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14600\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020361` · JP 特性 · internal 暗影血翼

The lower its HP, the more its ATK increases. While off-field, continuously restores own Energy. When dealing Dark DMG to an enemy, applies 1 stack of "Corrosion" each to self and the enemy. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second. Can stack.

> Increases own ATK by 0.3% for every 1% HP lost. While off-field, restores 25 Energy to self every second. When dealing Dark DMG to an enemy, inflicts 1 stack of "Corrosion" on self and enemy. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - Heal based on enemy's [Corrosion] stacks — Heal for [enemy Corrosion stacks] * 30% ATK HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*300/10000` |

  <details><summary>raw data</summary>

  element `510468010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000\|8#500360317\|9#300`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - Heal based on own [Corrosion] stacks — Heal for [own Corrosion stacks] * 30% ATK HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.ELEMENT_LAYERS[500360317]*source.ATK[0]*300/10000` |

  <details><summary>raw data</summary>

  element `510468011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 119 `source.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000\|8#500360317\|9#300`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - ATK increases based on lost HP — For every 3% HP lost, ATK +1.5%, up to +150% ATK*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | `F_MIN(3000/10000,(self.MAXHP[0]-self.CURRENT_HEALTH)/self.MAXHP[0]*3000/10000)` |

  <details><summary>raw data</summary>

  element `510468013` (ConfigTChangePropertyElementParams) · maxCount 9999, combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 240 `F_MIN(B/10000,(self.MAXHP[0]-self.CURRENT_HEALTH)/self.MAXHP[0]*A/10000)`

  Lv1: valueParam `1#3000\|2#3000\|7#10000`

  </details>
