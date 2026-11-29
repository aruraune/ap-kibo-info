# Fiar — Kibo Arena

JP フィアール · id `500366` · element Light · tier 3 · race Fantasy, Spirit · role Healing

[← Fiar](../kibo/Fiar.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Fiar's Dance — Arena Special Skill

id `50036604` · JP フィアールの舞 · internal 闪萤之舞 · element Light

Continuously restores HP to allied Kibo in the area. When the effect ends, restores additional HP to the nearest allied Kibo.

> For 4s, restores HP equal to 26% of this Kibo's ATK to allied Kibo in range every second. Afterwards, heals the nearest allied Kibo for an additional 145% of this Kibo's ATK.

**Cooldown in the Kibo Arena:** 6.3 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Final Recovery — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 145% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500366005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#14500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Recovery — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 26% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500366006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2600\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020367` · JP 特性 · internal 愈合

After an allied Kibo uses a Special Skill, restores HP to that Kibo. Continuously restores this Kibo's Energy while off-field.

> After an allied Kibo uses a Special Skill, restores HP to that Kibo equal to 15% of this Kibo's ATK. While waiting to be deployed, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sparklefly - Healing - The lower the HP, the higher the healing received*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 0.001 s | `F_MIN(5000,(target.MAXHP[0]-target.CURRENT_HEALTH)/target.MAXHP[0]*6667)` |

  <details><summary>raw data</summary>

  element `510203672` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID SUFFER_HEALUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 241 `F_MIN(B,(target.MAXHP[0]-target.CURRENT_HEALTH)/target.MAXHP[0]*A)`

  Lv1: valueParam `1#6667\|2#5000\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sparklefly - Passive HP Regen*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `510203675` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>
