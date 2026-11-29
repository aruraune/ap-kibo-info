# Kaea — Kibo Arena

JP カエア · id `500752` · element Water Attribute · tier 5 · race Unique, Beast · role Support

[← Kaea](../kibo/Kaea.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Rainbow Rain — Arena Special Skill

id `50075204` · JP 虹の雨 · internal 彩虹之雨 · element Water Attribute

Summons a field that increases DEF and Healing Received for allied Kibo inside. Also deals Water DMG to enemies in the field.

> Summons a field that lasts 10s. Increases DEF of allied Kibo inside by 20% for 10s, and their Healing Received by 15% for 10s. Also deals up to 380% of ATK as Water DMG to enemies in the field.

**Cooldown in the Kibo Arena:** 12 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SUFFER_HEALUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Kaea - healing received buff 1 — Healing received increased [10%], lasting 4s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 1500 |

  <details><summary>raw data</summary>

  element `500752010` (ConfigTChangePropertyElementParams) · combineType Block, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Kaea - physical defense buff 1 — Physical defense increased [2.40%], lasting 4s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 20% |

  <details><summary>raw data</summary>

  element `500752011` (ConfigTChangePropertyElementParams) · combineType Block, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Deals damage to enemies within the field*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 38% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500752018` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3800\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020752` · JP 特性 · internal 治愈云朵

When dealing DMG, has a chance to restore HP to allied Kibo on the field. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> When dealing DMG, has a 30% chance to heal each on-field allied Kibo for 1% of its Max HP. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Floating Cloud healing — target 8%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `510752002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>
