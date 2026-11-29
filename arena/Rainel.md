# Rainel — Kibo Arena

JP レインエル · id `500003` · element Water Attribute · tier 1 · race Fantasy, Elemental · role Healing

[← Rainel](../kibo/Rainel.md) · [arena index](README.md)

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

## Water Spirit Ripple — Arena Special Skill

id `50000305` · JP 水霊の波紋 · internal 灵偶涟漪 · element Water Attribute

Restores HP to allied Kibo on the field, then changes the weather to "Rain". "Rain": Increases Water DMG dealt by all Water Kibo on the field and continuously applies "Damp" to all Kibo. "Damp": A common Water effect. Some Kibo can use it to trigger other powerful effects.

> Sends out 1 ripple, restoring HP to allied Kibo on the field equal to 43% of this Kibo's ATK. Also restores 1% of its own Max HP every 2s for 10s. Then resonates with a Star Vessel to change the weather to "Overcast Rain" for 30s. "Overcast Rain": Increases Water DMG dealt by all Water Kibo on the field by 30%, and all Kibo on the field gain "Soaked" every second. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rising Spring Surge - Recovery — 52%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 43% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500003011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#4300\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rising Spring Surge - Regen — 2% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `500003012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020004` · JP 特性 · internal 治愈水体

While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field. When near defeat, restores Energy to allied Water Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Water Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Xilingou - Energy Fullness - increased energy regen effect — Water-type Kibo energy regen efficiency increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 2 s | 2000 |

  <details><summary>raw data</summary>

  element `510200041` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Xilingou - Energy Fullness - death energy regen — Instantly gain 300 energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510200042` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>
