# Vespervamp — Kibo Arena

JP ナイトフォール · id `500360` · element Dark, Wind · tier 6 · race Fantasy, Spirit · role Attack

[← Vespervamp](../kibo/Vespervamp.md) · [arena index](README.md)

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

## Shadow Claw Strike — Arena Special Skill

id `50036004` · JP 暗影の爪撃 · internal 暗影爪袭 · element Dark

Charges at enemies and claws them repeatedly, dealing Dark DMG. Restores own HP based on the number of "Corrosion" stacks on both sides. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> Charges at enemies and claws them for up to 345% of ATK as Dark DMG. Then leaps and dives at the target, dealing up to 146% of ATK as Dark DMG. Each time this Kibo Special Skill hits, restores HP equal to 3% of own ATK per 1 stack of "Corrosion" on itself and the target. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown in the Kibo Arena:** 6 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Bat - Rapid Triple Claw - Claw Strike 1 (pet) — 30% ATK, knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 63% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500360305` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6300\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rapid Triple Claw - Ground Slam — 34% ATK, launch 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 78% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500360307` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7800\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dreadwing Shadow Wing - Charge — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 146% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500360327` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
