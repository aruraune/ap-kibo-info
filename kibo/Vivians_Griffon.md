# Vivian's Griffon

JP ヴィヴィアンのグリフォン · id `500638` · element Wind, Light · tier 0 · race Unique, Beast · role 

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md)

## World / fixed-slot skills

### 风-解密技能 — world skill: Attack

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-风 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700303`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 光-解密技能 — slot 507

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light Attribute Decryption — 35%*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500045008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-光 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700108`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Passive Skill - Energy Recovery — Trait

<img src="../img/skill/tex_icon_skill_101003_00_8.png" width="48" alt="">

id `10900260` · JP パッシブスキル - エネルギー回復 · internal 被动技能 - 能量回复 · element Light

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive energy recovery 1 — Triggers every 0.1s, +0.055 points, full recovery in 181s*
  - then applies element `1300`: **Sp** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Charge per second, 0.55 sp — Triggers every 0.1s, +0.055 energy, full recovery in 181s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `1301` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge per second, 0.55 sp — Triggers every 0.1s, +0.055 energy, full recovery in 181s*

  duration: none · cooldown change (SetCoolDown): 1.39%

  <details><summary>raw data</summary>

  element `1300` (ConfigTSpElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

[other Kibo with this trait](../traits/Passive_Skill_-_Energy_Recovery.md)
