# Camereus — Kibo Arena

JP カメレウス · id `500035` · element Wood Attribute · tier 2 · race Common · role Support

[← Camereus](../kibo/Camereus.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Stalwart Protection — Arena Special Skill

id `500035105` · JP 厚い守護 · internal 厚实守护 · element Wood Attribute

Taunts nearby enemies and increases DEF of allied Kibo on the field. Also grants those Kibo a buff that restores their this Kibo's Energy every second while off-field.

> Taunts nearby enemies and increases the DEF of allied Kibo on the field by 30% for 6s. Also grants those allies 1 stack of a buff that restores 10 Energy to them every second while off-field. Max 3 stacks.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive - Taunt — 10s*

  | Lv | duration |  |
  |---|---|
  | 1 | 6 s |  |

  <details><summary>raw data</summary>

  element `500035027` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical defense increased 38% for 6s — Leafcrown Camel exclusive 1*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 6 s | 30% |

  <details><summary>raw data</summary>

  element `500035029` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **SPR_SEC_BACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Leafcrown Camel - Increase backline energy regen*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10 |

  <details><summary>raw data</summary>

  element `500035034` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020035` · JP 特性 · internal 叶甲

Increases nearby allies' ATK. Wood allies also gain Healing Received.

> Increases nearby allies' ATK by 10%. Wood allies also gain 15% Healing Received.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Attack buff effect — Attack increased 6%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510200352` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Healing received buff effect — Healing received increased 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1500 |

  <details><summary>raw data</summary>

  element `510200354` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>
