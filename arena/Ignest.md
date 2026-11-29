# Ignest — Kibo Arena

JP イグネスト · id `500007` · element Fire Attribute · tier 1 · race Fantasy, Elemental · role Support

[← Ignest](../kibo/Ignest.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Final] Fireball-Damage — 20% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `501001102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - damage — 17%-Fire attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701315` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn buff*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |

  <details><summary>raw data</summary>

  element `51000117` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 3, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn - Damage Trigger — Triggers every 0.5s*
  - then applies element `51000108`

  | Lv | duration |
  |---|---|
  | 1 | 6 s |

  <details><summary>raw data</summary>

  element `51000109` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 3, exitBattleClear True, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn Damage — 10% - Fire element*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK of self |

  <details><summary>raw data</summary>

  element `51000108` (ConfigTDamageElementParams) · combineType Coexist, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flame Bomb - damage — 160%-Fire attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50100311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Barrage - Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701316` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Scorching Flame Ring — Arena Special Skill

id `50000730` · JP 灼熱の炎環 · internal 灼焰火环 · element Fire Attribute

Creates a ring of fire around self to deal Fire DMG to enemies, then changes the weather to "Scorching Sun". "Scorching Sun": All on-field Fire Kibo deal more Fire DMG. Kibo of other elements take continuous Fire DMG.

> Creates a ring of fire around self, dealing Fire DMG equal to 120% of ATK to nearby enemies. Then resonates with the Star Vessel to change the weather to "Scorching Sun" for 30s. "Scorching Sun": Increases Fire DMG dealt by all on-field Fire Kibo by 30%. On-field Kibo of other elements take Fire DMG equal to 1% of their Max HP every second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Weather Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Weather Control - Blazing Sun*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |

  <details><summary>raw data</summary>

  element `500007079` (ConfigTWeatherControlElementParams) · combineType Cover, elementType WeatherControlElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Fire Spirit Idol - Exclusive 2 - Passionate as Fire damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 120% of current ATK of self |

  <details><summary>raw data</summary>

  element `500007080` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12000\|2#0\|7#10000`

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Flame Field - area detection - damage — Triggered when taking damage as a non-Fire attribute*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |

  <details><summary>raw data</summary>

  element `500007071` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Flame Field - area detection - buff — Fire attribute Kibo gain Fire attribute damage increase buff*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |

  <details><summary>raw data</summary>

  element `500007077` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

## Trait — Arena Trait

id `51020007` · JP 特性 · internal 爆炎

While on-field, increases allied Fire Kibo's Energy Recovery Efficiency. When near death, restores Energy to allied Fire Kibo. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Fire Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Fire Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Flame Doll - Energy Full - death trigger — All allied Fire Kibo gain 300 energy*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200074` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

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
  *Developer note (machine-translated): [Arena] Flame Doll - increase Fire attribute energy recovery*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200076` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Flame Spirit Idol - Energy Fullness - death energy recovery — Immediately gain 232 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 30000% |

  <details><summary>raw data</summary>

  element `510200075` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): HP increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30% |

  <details><summary>raw data</summary>

  element `5102102` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unstable State III - ultimate damage increased — 160%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 16000 |

  <details><summary>raw data</summary>

  element `51020007` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Flame Spirit Idol - Energy Fullness - energy recovery effect increase — Energy regen efficiency increased 43%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 2 s | 2000 |

  <details><summary>raw data</summary>

  element `510200072` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
