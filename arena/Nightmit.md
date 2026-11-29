# Nightmit — Kibo Arena

JP ニートミット · id `500816` · element Dark, Earth · tier 4 · race Fantasy, Automaton · role Attack

[← Nightmit](../kibo/Nightmit.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Shadow Scythe — Arena Special Skill

id `50081605` · JP 暗影の鎌 · internal 暗影收割 · element Dark, Earth

Hits enemies repeatedly for Dark DMG. The final hit deals additional DMG based on the enemy's missing HP.

> Hits an enemy repeatedly for up to 165% of ATK as Dark DMG. Follows up with the scythe, dealing Dark DMG equal to 174% of ATK 1 time and Dark DMG equal to 33% of the enemy's missing HP 1 time.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500816007` **Damage** — 【擂台】专属1-连段-1/4-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*5500)/10000` | `1#5500\|2#0\|7#10000` |

- `500816010` **Damage** — 【擂台】专属1-砸地伤害 (25%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*8700)/10000` | `1#8700\|2#0\|7#10000` |

- `500816011` **Damage** — 【擂台】专属1-斩杀伤害 (MIN(300%,30%*敌方已损失生命)) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 50081601 `F_MIN((self.ATK[0]*B)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*A/10000)`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `F_MIN((self.ATK[0]*0)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*3300/10000)` | `1#3300\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020816` · JP 特性 · internal 锐利镰刀

Increases this Kibo's ATK and CRIT Rate and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field.

> Increases own ATK by 10% and CRIT Rate by 10%, and reduces own Max HP by 10%. While off-field, restores 25 Energy to self every second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510208161` **ChangeProperty** — 【擂台】暗夜守望者-暴击率提升 (20%。) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000` | `1#1000\|2#0\|7#10000` |

- `510208162` **ChangeProperty** — 【擂台】暗夜守望者-攻击力提升 (20%) · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `510208163` **ChangeProperty** — 【擂台】暗夜守望者-生命值下降10% · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0\|7#10000` |
