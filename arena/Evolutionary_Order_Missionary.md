# Evolutionary Order Missionary — Kibo Arena

JP 進化教団宣教師 · id `500555` · element Dark · tier 0 · race Special Lifeforms · role 

[← Evolutionary Order Missionary](../kibo/Evolutionary_Order_Missionary.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Bubble Attack — Skill

<img src="../img/skill/tex_icon_petskill_502007_6.png" width="48" alt="">

id `502007` · JP バブルアタック · internal 泡泡攻击 · element Water Attribute

Fires a bubble at the target, dealing Water DMG.

> Fires 3 bubbles at the target, dealing {0} of ATK as Water DMG per 1 bubble that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 175% | 0% | 0% |
| 2 | 210% | 0% | 0% |
| 3 | 262.5% | 0% | 0% |
| 4 | 315% | 0% | 0% |
| 5 | 350% | 0% | 0% |

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Deprecated] Bubble Attack - Damage — 17%-Water attribute-Magic*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `50701328` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Water Shot Blast — Skill

<img src="../img/skill/tex_icon_petskill_502003_6.png" width="48" alt="">

id `502003` · JP 水弾ブラスト · internal 爆裂水球 · element Water Attribute

Fires a homing water orb at the target. It explodes on hit, dealing Water DMG to enemies in range.

> Fires a large homing Water Orb at the target. It explodes on hit, dealing {0} of ATK as Water DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87% | 0% | 0% |
| 2 | 104.4% | 0% | 0% |
| 3 | 130.5% | 0% | 0% |
| 4 | 156.6% | 0% | 0% |
| 5 | 174% | 0% | 0% |

**Cooldown in the Kibo Arena:** 7.5 s · starts on cooldown for 2.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Deprecated] Burst Water Ball - Damage — 35%-Water attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |
  | 2 | none | 35% of current ATK[0] of self |
  | 3 | none | 35% of current ATK[0] of self |
  | 4 | none | 35% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701322` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Water Attribute) - Damage — 160% - Water Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK[0] of self |
  | 2 | none | 160% of current ATK[0] of self |
  | 3 | none | 160% of current ATK[0] of self |
  | 4 | none | 160% of current ATK[0] of self |
  | 5 | none | 160% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `502002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#16000\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## 阿比-大招 — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500026_02_6.png" width="48" alt="">

id `50026401` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - sports meet - large AOE (radius 6-15m) — L3 0.5s*

  duration: 1

  <details><summary>raw data</summary>

  element `511005` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Water element resistance down 2 — Water element resistance down [9.00%], lasts 16s*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `540053` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Ranged Knockback*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500264018` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Knockback*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500264019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Triggers when HP is above 80% — Attack up 50%*
  - chance roll: formula 208 `IF(target.CURRENT_HEALTH/target.MAXHP[0]>Z/10000,1,0)` → `IF(target.CURRENT_HEALTH/target.MAXHP[0]>8000/10000,1,0)`
  - condition 13 with param 500026037
  - then applies element `500264011`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): Attack up 50%*

  duration: 1

  <details><summary>raw data</summary>

  element `500264010` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Attack up 50%*

  duration: 1 · amount: 2 s

  <details><summary>raw data</summary>

  element `500264011` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mark element — No effect*

  duration: 1

  <details><summary>raw data</summary>

  element `500264012` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit rate up 3 — Crit rate up [5%], lasts 16s*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `540013` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Water element damage bonus up 2 — Water element damage up [9.0%], lasts 16s*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `540019` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  duration: 1

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  duration: 1

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  duration: 1

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - damage*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500264000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Ranged Knockback*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500264004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Knockback*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500264006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Novice guide removed*

  duration: 1

  <details><summary>raw data</summary>

  element `500264021` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Novice guide ultimate sub-skill switch — Switch sub-skill*

  duration: 1

  <details><summary>raw data</summary>

  element `500264020` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

<details><summary>visual-only effects (8)</summary>

`500264002` FreezeFrame, `500264003` Fx, `500264005` FreezeFrame, `500264007` FreezeFrame, `500264008` FreezeFrame, `500264009` FreezeFrame, `500264017` Fx, `500264001` Fx

</details>
