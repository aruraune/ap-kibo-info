# Maelshark — Kibo Arena

JP メイルジャーク · id `500295` · element Water Attribute, Fire Attribute · tier 5 · race Unique, Scale · role Attack

[← Maelshark](../kibo/Maelshark.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Maelshark's infiltration — Arena Special Skill

id `50029510` · JP メイルジャークの潜行 · internal 潜行狂鲨 · element Water Attribute

Swims forward and rams enemies, dealing Water DMG. For a short time afterward, dealing DMG to an enemy affected by "Damp" removes the effect and deals additional Water DMG. "Damp": A shared Water effect. Some Kibo can use it to trigger other powerful effects.

> Swims forward close to the ground, then bursts out and rams enemies, dealing up to 524% of ATK as Water DMG. For a short time afterward, dealing DMG to an enemy affected by "Soaked" removes that effect and deals additional Water DMG equal to 70% of ATK. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500295402` **Damage** — 【擂台】专属1-潜行爆冲-挥砍伤害 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(20400*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20400\|2#0\|7#10000` |

- `500295405` **Damage** — 【擂台】专属1-潜行爆冲-撞击-水 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(52400*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#52400\|2#0\|7#10000` |

- `500295412` **Damage** — 【擂台】猎燃狂鲨-对【湿润】额外伤害 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(7000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#7000\|2#0\|7#10000` |

## Trait — Arena Trait

id `510200295` · JP 特性 · internal 水火不容

Each use of a Kibo Special Skill increases this Kibo's ATK. Stacks. Continuously restores this Kibo's Energy while off-field.

> Each use of a Kibo Special Skill increases own ATK by 5% (max 10 stacks, lasts 15s). While waiting to deploy, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `101003229` **Damage** — 【擂台】猎燃狂鲨引爆伤害 (160%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|7#10000` |

- `510200297` **ChangeProperty** — 猎燃狂鲨加攻击 · combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `500/10000` | `1#500\|2#0\|7#10000` |
