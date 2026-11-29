# Autamit — Kibo Arena

JP オータミット · id `500562` · element Earth · tier 0 · race Fantasy, Automaton · role Attack

[← Autamit](../kibo/Autamit_500562.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Rock Spike — Skill

id `5060011` · JP 岩錐 · internal 岩锥 · element Earth

Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `506001101` **Damage** — 【擂台】岩锥-伤害 (20%-地属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Scythe Storm — Arena Special Skill

id `50047001` · JP サイスストーム · internal 镰舞风暴 · element Earth

Deals Earth DMG to nearby enemies and increases the Earth DMG they take.

> Spins into enemies, dealing up to {0} of ATK as Earth DMG. Then leaps into the air and brings down the scythe, dealing up to {1} of ATK as Earth DMG. Inflicts "Earth DMG Taken Up (S)" on enemies hit, increasing the Earth DMG they take by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 977.4% | 814.5% | 4.5% |
| 2 | 1173% | 977.4% | 4.5% |
| 3 | 1465.8% | 1221.5% | 4.5% |
| 4 | 1759.2% | 1466% | 4.5% |
| 5 | 1954.8% | 1628.9% | 4.5% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 6 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500470005` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

- `500470006` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

- `500470028` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

- `500470035` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*39090)/10000` | `1#39090\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*48860)/10000` | `1#48860\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*58640)/10000` | `1#58640\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*65150)/10000` | `1#65150\|2#0\|7#10000` |

- `500470041` **ChangeProperty** — 地属性抗性下降10% · combineType Cover, combineNumber 1, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 6 s | `16290` | `1#16290\|2#0\|7#10000` |
  | 2 | 6 s | `19550` | `1#19550\|2#0\|7#10000` |
  | 3 | 6 s | `24430` | `1#24430\|2#0\|7#10000` |
  | 4 | 6 s | `29320` | `1#29320\|2#0\|7#10000` |
  | 5 | 6 s | `32580` | `1#32580\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020470` · JP 特性 · internal 锋利镰刀

Reduces this Kibo's Max HP and increases this Kibo's ATK and CRIT Rate.

> Reduces own Max HP by 10% and increases own ATK by 10% and CRIT Rate by 10%.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510204701` **ChangeProperty** — 秋日守望者-生命值下降% · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0\|7#10000` |

- `510204702` **ChangeProperty** — 秋日守望者-攻击力提升% · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `510204703` **ChangeProperty** — 秋日守望者-暴击率提升% · combineType Block, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000` | `1#1000\|2#0\|7#10000` |
