# Boaraga — Kibo Arena

JP ボアラーガ · id `500025` · element Lightning, Earth · tier 5 · race Unique, Beast · role Support

[← Boaraga](../kibo/Boaraga.md) · [arena index](README.md)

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

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Raga's Charge — Arena Special Skill

id `50002509` · JP ラーガの猛進 · internal 拉加冲锋 · element Lightning

Grants this Kibo a shield, then cloaks itself in lightning and charges forward, dealing Lightning DMG to enemies. It explodes at the end of the charge, dealing Lightning DMG to nearby enemies. Also summons several slow-moving Lightning Orbs that deal Lightning DMG on hit.

> Gains a shield equal to 5% of Max HP for 10s. Then charges forward wreathed in lightning, dealing Lightning DMG equal to 157% of ATK. Explodes at the end, dealing Lightning DMG equal to 157% of ATK to nearby enemies. Also summons several slow-moving Thunder Balls for 5s. Each deals Lightning DMG equal to 18% of ATK on hit.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500025025` **Damage** — 【擂台】狂雷冲锋 (专属) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(15700*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#15700\|2#0\|7#10000` |

- `500025026` **Shield** — 【擂台】猪古力专属-自身护盾 (10%最大生命值) · combineType Coexist, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(self.MAXHP[0]*500)/10000` | `1#500\|2#10000\|7#10000` |

- `500025027` **Damage** — 【擂台】专属-残留雷球子弹伤害 (9%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*1800)/10000` | `1#1800\|2#0\|7#10000` |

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
