# Yellowda — Kibo Arena

JP イエローダ · id `500932` · element Light · tier 5 · race Unique, Feather · role Support

[← Yellowda](../kibo/Yellowda.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508022_8.png" width="48" alt="">

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Light Missile - Damage — 20%-Light Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `501001103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Light Orb Follow-Up — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508011_8.png" width="48" alt="">

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Big Light Orb-Damage — 160%-Light Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `508005101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Yellowda's Dash — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500933_01_8.png" width="48" alt="">

id `50093205` · JP イエローダのダッシュ · internal 耶罗冲刺 · element Light

Charges in the air, then dashes forward, dealing Light DMG to enemies along the path.

> Charges up in midair, then rushes forward, dealing Light DMG equal to 635% of ATK to enemies in its path.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Yellowda - Exclusive - Light Bullet Barrage - First Hit Damage — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 635% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500932002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#63500\|2#0`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600002` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020933` · JP 特性 · internal 黄羽阿尔比特性

Increases this Kibo's Light DMG. Takes more Dark DMG and less DMG from other elements.

> Increases own Light DMG by 20%, reduces non-Dark DMG taken by 10%, and increases Dark DMG taken by 10%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **FIRE_DEFENSE flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Yellow Albi - Damage taken from non-dark attributes reduced, dark attribute damage increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1000 |

  <details><summary>raw data</summary>

  element `510209332` (ConfigTChangePropertyElementParams) · combineType Block, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Yellow Albi - Light attribute damage increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2000 |

  <details><summary>raw data</summary>

  element `510209331` (ConfigTChangePropertyElementParams) · combineType Block, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>
