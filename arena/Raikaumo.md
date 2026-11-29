# Raikaumo — Kibo Arena

JP ライカウモ · id `500082` · element Lightning, Earth · tier 5 · race Unique, Beast · role Attack

[← Raikaumo](../kibo/Raikaumo.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Thunder Crown's Power — Arena Special Skill

id `50008206` · JP 雷冠の力 · internal 雷冠之力 · element Lightning

Slams the ground, dealing Lightning DMG to enemies and granting this Kibo a shield. Also summons several orbiting Lightning Orbs, dealing Lightning DMG to enemies hit.

> Slams the ground, dealing up to 256% of ATK as Lightning DMG and gaining a shield equal to 10% of Max HP for 10s. Also summons several orbiting Lightning Orbs for 5s that deal Lightning DMG equal to 60% of ATK on hit.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500082008` **ChangeProperty** — 【擂台】雷冠牦-专属1-雷落之力 加攻击力buff (16) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `500082009` **ChangeProperty** — 【擂台】雷元素增伤提升 (20%，16s) · combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `2000` | `1#2000\|2#0\|7#10000` |

- `500082010` **Damage** — 【擂台】雷冠牦-专属1-雷落之力 踩踏伤害 (60%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*25600)/10000` | `1#25600\|2#0\|7#10000` |

- `500082011` **Damage** — 【擂台】雷冠牦-专属1-雷落之力 子弹伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*6000)/10000` | `1#6000\|2#0\|7#10000` |

- `500082014` **Shield** — 【雷冠牦】专属-自身护盾 (10%最大生命值) · combineType Coexist, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(self.MAXHP[0]*1000)/10000` | `1#1000\|2#10000\|7#10000` |

## Trait — Arena Trait

id `51020082` · JP 特性 · internal 雷冠

Increases this Kibo's Max HP. Increases this Kibo's CRIT Rate each time it takes DMG. Can stack.

> Increases own Max HP by 10%. Taking DMG increases own CRIT Rate by 2% for 10s. Max 10 stacks.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200821` **ChangeProperty** — 【擂台】雷冠牦-生命值上升 (10%) · combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `510200823` **ChangeProperty** — 【擂台】雷冠-暴击率上升2% · maxCount -1, combineType Overlying, combineNumber 10, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `200` | `1#200\|2#0\|7#10000` |

- `510200824` **ChangeProperty** — 【擂台】雷冠-暴击伤害上升1% · combineType Overlying, combineNumber 12, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `400` | `1#400\|2#0\|7#10000` |
