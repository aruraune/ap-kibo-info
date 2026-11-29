# Tidalest — Kibo Arena

JP タイダレスト · id `500004` · element Water Attribute · tier 1 · race Fantasy, Elemental · role Healing

[← Tidalest](../kibo/Tidalest.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Water Ball - Damage — 20% - Water element - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `502001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Water Attribute) - Damage — 160% - Water Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `502002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Tidal Ripple — Arena Special Skill

id `50000406` · JP 潮汐の波紋 · internal 潮汐涟漪 · element Water Attribute

Restores HP to allied Kibo on the field, then changes the weather to "Rain". "Rain": Increases Water DMG dealt by all Water Kibo on the field and continuously applies "Damp" to all Kibo. "Damp": A common Water effect. Some Kibo can use it to trigger other powerful effects.

> Creates 1 ripple that heals on-field allied Kibo for 50% of this Kibo's ATK, then restores HP equal to 1% of own Max HP every 2s for 10s. Then resonates with the Star Vessel to change the weather to "Overcast Rain" for 30s. "Overcast Rain": Increases Water DMG dealt by all on-field Water Kibo by 30% and applies "Soaked" to all on-field Kibo every second. "Soaked": A general Water effect. Some Kibo can use it to trigger other powerful effects.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] triggers once every 2s — Restore HP*
  - then applies element `500004038`

  | Lv | duration |
  |---|---|
  | 1 | 10 s |

  <details><summary>raw data</summary>

  element `500004037` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rising Spring Surge - Regen — 2% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1% of current Max HP of target |

  <details><summary>raw data</summary>

  element `500004038` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rising Spring Surge - Recovery — 122%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of current ATK of self |

  <details><summary>raw data</summary>

  element `500004039` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - recovery — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500368008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  </details>

- **Weather Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Weather Control - Rainy*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |

  <details><summary>raw data</summary>

  element `500004040` (ConfigTWeatherControlElementParams) · combineType Cover, elementType WeatherControlElement

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rainy Day - area detection - buff — All Kibo gain increased Water attribute damage*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |

  <details><summary>raw data</summary>

  element `500004032` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

## Trait — Arena Trait

id `51020004` · JP 特性 · internal 治愈水体

While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field. When near defeat, restores Energy to allied Water Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Water Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Tidalest - Energy Full - on death trigger — All allied Water Kibo restore 300 energy*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200043` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 25 |

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Surprise Attack - (Opening) Restores energy per second while in hand — 30 points per second, lasting 10s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 20 |

  <details><summary>raw data</summary>

  element `510202464` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Tidalest - increase Water attribute energy regen*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200046` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Xilingou - Energy Fullness - death energy regen — Instantly gain 300 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 30000% |

  <details><summary>raw data</summary>

  element `510200042` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>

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
