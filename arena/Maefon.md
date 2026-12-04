# Maefon — Kibo Arena

JP メーフォン · id `500600` · element Earth · tier 4 · race Unique, Beast · role Attack

[← Maefon](../kibo/Maefon.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Rock Spike — Skill

<img src="../img/skill/tex_icon_petskill_506001_3.png" width="48" alt="">

id `5060011` · JP 岩錐 · internal 岩锥 · element Earth

Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Spike - Damage — 20% - Earth Attribute - Magic*

  duration: none · damage: 20% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `506001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2000\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Fireball - damage — 35% - fire attribute - magic*

  duration: none · damage: 35% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `50101904` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Stone Throw — Skill

<img src="../img/skill/tex_icon_petskill_506005_3.png" width="48" alt="">

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Throw - Damage — 160%-Earth attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50600312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Cross Blade — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500601_01_3.png" width="48" alt="">

id `50060004` · JP クロスブレード · internal 十字利刃 · element Earth

Whips up dust and ambushes enemies for Earth DMG, inflicting "Feast" for 10s. "Feast": When the target is near defeat, restores HP to the nearest opposing Kibo.

> Whips up dust to attack enemies ahead, dealing up to 430% of ATK as Earth DMG and inflicting "Feast" for 10s. "Feast": When the target is near defeat, heals the nearest opposing Kibo for 25% of that Kibo's Max HP.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - First-hit damage — 35%*

  duration: none · damage: 112% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11200\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maefon adds a trigger to the enemy for healing*
  - then applies element `500600024`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Heal on death*

  duration: 10 s

  <details><summary>raw data</summary>

  element `500600023` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Heal on death*

  duration: none · damage: 25% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `500600024` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#2500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Second-hit damage — 35%*

  duration: none · damage: 136% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13600\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Roar damage — 35%*

  duration: none · damage: 182% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rock Tenacity Slash - Damage — 35% - Earth Attribute - Physical*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rock Spike - Damage — 35% - Earth Attribute - Magic*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50701357` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-first-hit damage — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-roar damage — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600017` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-second-hit damage — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-second-hit damage_multi-hit — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-first-hit damage — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600018` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-second-hit damage — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-second-hit damage_multi-hit — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600020` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1-roar damage — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600021` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Second-hit damage_Multi-hit — 35%*

  duration: none · damage: 144% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500600010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14400\|2#0\|7#10000`

  </details>

- **None +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Maewolf - Hit enemies' defense reduced, lasts 10s — 20%*

  duration: 10 s · amount: -20%

  <details><summary>raw data</summary>

  element `500600022` (ConfigTChangePropertyElementParams) · time 10000, combineType Cover, combineNumber 1, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`600015` Fx, `600025` FreezeFrame, `600014` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `510200601` · JP 特性 · internal 利爪

Reduces this Kibo's DEF and increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field.

> Reduces this Kibo's DEF by 10% and increases this Kibo's ATK by 20%. While off-field, restores 25 Energy to this Kibo every second.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Immune to Charge*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  duration: -1 (as stored) · amount: 25

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`: **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  duration: 1 s

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Maewolf - Attack increased — Attack increased by 30%*

  duration: -1 (as stored) · amount: 20%

  <details><summary>raw data</summary>

  element `510755003` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Maewolf - Defense decreased — Defense decreased by 10%.*

  duration: -1 (as stored) · amount: -10%

  <details><summary>raw data</summary>

  element `510755004` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>
