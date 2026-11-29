# Voltest — Kibo Arena

JP ヴォルテスト · id `500175` · element Lightning · tier 1 · race Fantasy, Elemental · role Attack

[← Voltest](../kibo/Voltest.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Lightning Orb - damage — 20%-Lightning element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `507002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Lightning element) - damage — 160%-Lightning element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `507001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Sky-Shaking Ring — Arena Special Skill

id `50017505` · JP 驚天の鳴環 · internal 惊骇雷环 · element Lightning

Expands a ring of lightning, dealing Lightning DMG to nearby enemies. Then changes the weather to "Thunderstorm". "Thunderstorm": Increases CRIT Rate of all on-field Lightning Kibo and inflicts "Shock" on all Kibo. "Shock": Taking a Lightning critical hit calls down 1 lightning bolt that deals Lightning DMG to the target.

> Expands a ring of lightning, dealing Lightning DMG equal to 354% of ATK to nearby enemies. Then resonates with the Star Vessels to change the weather to "Thunderstorm" for 30s. "Thunderstorm": Increases the CRIT Rate of all on-field Lightning Kibo by 20% and inflicts "Shock" on all on-field Kibo. "Shock": Taking a Lightning critical hit calls down 1 lightning bolt that deals Lightning DMG equal to 3% of the target's Max HP.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Violet Lightning Sprite - Exclusive 2 - damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 177% of current ATK of self |

  <details><summary>raw data</summary>

  element `500175020` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#17700\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Voltest - Exclusive 2 - Attract*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |

  <details><summary>raw data</summary>

  element `500175019` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

  </details>

- **Weather Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Weather Control - Thunder Sky*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |

  <details><summary>raw data</summary>

  element `500175021` (ConfigTWeatherControlElementParams) · combineType Cover, elementType WeatherControlElement

  </details>

## Trait — Arena Trait

id `51020175` · JP 特性 · internal 雷核

While on-field, increases Energy Recovery Efficiency of allied Lightning Kibo on the field. When near defeat, restores Energy to allied Lightning Kibo. While off-field, continuously restores this Kibo's Energy.

> While on-field, increases Energy Recovery Efficiency of allied Lightning Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Lightning Kibo. While off-field, restores 25 own Energy per second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Electric Spirit Idol - Energy Overflow - death trigger — All allied Thunder Kibo recover 300 energy*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510201751` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Electric Spirit Idol - increased Thunder attribute energy refund*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510201755` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Electric Spirit Idol - Energy Overflow - death energy refund — Instantly gain 300 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 30000% |

  <details><summary>raw data</summary>

  element `510201754` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>
