# Lepidelic — Kibo Arena

JP ハルシヨン · id `500045` · element Wind, Light · tier 5 · race Fantasy, Spirit · role Attack

[← Lepidelic](../kibo/Lepidelic.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Lepidelic's Wing Dust — Arena Special Skill

id `500045109` · JP ハルシヨンの燐粉 · internal 幻蝶磷粉 · element Wind

Releases pollen, dealing Wind DMG and removing all "Corrosion" stacks from nearby Kibo. Based on the number of stacks removed, deals Wind DMG to enemy Kibo and heals allied Kibo. "Corrosion": Deals Non-elemental DMG and True DMG to the bearer every second. Stacks.

> Releases pollen, dealing Wind DMG equal to 204% of ATK and removing all "Corrosion" stacks from nearby Kibo. Per 1 stack removed, deals Wind DMG equal to 24% of ATK to enemy Kibo and restores HP to allied Kibo equal to 12% of ATK. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the bearer's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 1-Dream Phosphor Powder: add crit — 17%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 2400 |

  <details><summary>raw data</summary>

  element `500045034` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  Lv1: valueParam `1#2400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Phantom Butterfly-Damage based on enemy [Corrosion] stacks*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2400/10000` |

  <details><summary>raw data</summary>

  element `500045039` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2400\|2#0\|7#10000\|8#500360317\|9#2400`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Phantom Butterfly Base Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 204% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045040` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Phantom Butterfly-Healing based on ally [Corrosion] stacks*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*1200/10000` |

  <details><summary>raw data</summary>

  element `500045042` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#1200\|2#0\|7#10000\|8#500360317\|9#1200`

  </details>

## Trait — Arena Trait

id `51020185` · JP 特性 · internal 蝶舞

Each time "Corrosion" is removed, increases own ATK. Can stack. While off-field, continuously restores own Energy. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second.

> Each 1 time "Corrosion" is removed, increases own ATK by 2% (max 20 stacks). While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Forest Spirit Butterfly-HP Reduction*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -15% |

  <details><summary>raw data</summary>

  element `510201851` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1500\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Forest Spirit Butterfly-Attack Increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 30% |

  <details><summary>raw data</summary>

  element `510201852` (ConfigTChangePropertyElementParams) · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Forest Spirit Butterfly-Attack Stacking*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2% |

  <details><summary>raw data</summary>

  element `510201854` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>
