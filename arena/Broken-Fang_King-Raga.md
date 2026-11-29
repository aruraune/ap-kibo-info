# Broken-Fang King-Raga — Kibo Arena

JP 断牙キングラーガ · id `500613` · element Lightning, Earth · tier 0 · race Unique, Beast · role 

[← Broken-Fang King-Raga](../kibo/Broken-Fang_King-Raga.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Raging Thunder Strike — Skill

id `507002` · JP 怒雷の閃撃 · internal 惊雷闪击 · element Lightning

Charges forward, dealing Lightning DMG to enemies in the area.

> Charges forward, dealing {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in the Kibo Arena:** 4.5 s · starts on cooldown for 1.5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701380` **Damage** — 【正式】惊雷闪击-伤害 (35%-雷属性-物理) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*3930)/10000` | `1#3930\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*4720)/10000` | `1#4720\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*5900)/10000` | `1#5900\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*7080)/10000` | `1#7080\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*7870)/10000` | `1#7870\|2#0\|3#0\|7#10000` |

## Lightning Strike — Skill

id `507003` · JP 落雷 · element Lightning

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 2.5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701381` **Damage** — 【正式】落雷-伤害 (35%-雷属性-魔法) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(4370*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4370\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(5240*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5240\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(6560*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6560\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(7870*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#7870\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(8740*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#8740\|2#0\|3#0\|7#10000` |

- `50701400` **Damage** — 【正式】落雷-伤害 (35%-雷属性-魔法) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(4370*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4370\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(5240*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5240\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(6560*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6560\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(7870*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#7870\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(8740*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#8740\|2#0\|3#0\|7#10000` |

## Boar King's Rush — Arena Special Skill

id `50023101` · JP 猪王の猛進撃 · internal 霸主奔袭 · element Lightning

Keeps charging forward and attacking enemies, dealing Lightning DMG. Also increases Lightning DMG dealt by all allies.

> Fires 1 lightning strike ahead, dealing {0} of ATK as Lightning DMG. Then charges forward wreathed in lightning, dealing up to {1} of ATK as Lightning DMG. Also increases Lightning DMG dealt by all allies by {2} for 16s. The increase rises by {3} per 100 of this Kibo's base EX Power, up to {4}.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 232% | 1160% | 2.1% | 0.6% | 10.5% |
| 2 | 278.3% | 1391.5% | 2.1% | 0.7% | 12.6% |
| 3 | 347.9% | 1739.5% | 2.1% | 0.9% | 15.8% |
| 4 | 417.5% | 2087.5% | 2.1% | 1.1% | 18.9% |
| 5 | 463.9% | 2319.5% | 2.1% | 1.3% | 21% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 6 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500231001` **Damage** — 500231001 (专属) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(23200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#23200\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(27830*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#27830\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(34790*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#34790\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(41750*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#41750\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(46390*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#46390\|2#0\|7#10000` |

- `500231012` **ChangeProperty** — 【正式】专属1-雷伤提高（超限） · combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `F_MIN(1050,(source.MASTERY[4]*5600)/10000+210)` | `1#5600\|2#1050\|7#10000\|8#210` |
  | 2 | 16 s | `F_MIN(1260,(source.MASTERY[4]*7000)/10000+210)` | `1#7000\|2#1260\|7#10000\|8#210` |
  | 3 | 16 s | `F_MIN(1580,(source.MASTERY[4]*9133)/10000+210)` | `1#9133\|2#1580\|7#10000\|8#210` |
  | 4 | 16 s | `F_MIN(1890,(source.MASTERY[4]*11200)/10000+210)` | `1#11200\|2#1890\|7#10000\|8#210` |
  | 5 | 16 s | `F_MIN(2100,(source.MASTERY[4]*12600)/10000+210)` | `1#12600\|2#2100\|7#10000\|8#210` |

## Trait — Arena Trait

id `51020231` · JP 特性 · internal 静电表皮

Increases this Kibo's CRIT Rate. The first time HP drops below 50%, gains a shield, increases this Kibo's CRIT Rate further, and reduces DMG taken. Continuously restores this Kibo's Energy while off-field.

> Increases own CRIT Rate by 5%. The first time own HP drops below 50%, gains a shield equal to 10% of Max HP for 10s. Also gains another 5% CRIT Rate and takes 5% less DMG. While off-field, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510202311` **ChangeProperty** — 【擂台】铁鬃霸主-野性迸发-基础暴击提升 (暴击率提升10%) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0\|7#10000` |

- `510202313` **Shield** — 【擂台】铁鬃霸主-血量低于50%触发护盾 (10%护盾) · combineType Coexist, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(self.MAXHP[0]*1000)/10000` | `1#1000\|2#10000\|7#10000` |

- `510202314` **ChangeProperty** — 【擂台】铁鬃霸主-血量低于50%额外暴击 (5%) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0\|7#10000` |

- `510202315` **ChangeProperty** — 【擂台】铁鬃霸主-血量低于50%额外减伤 (5%) · combineType Cover, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0\|7#10000` |
