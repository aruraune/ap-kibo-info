# Birdling — Kibo Arena

JP キャベッコ · id `500297` · element Wood Attribute · tier 3 · race Unique, Feather · role Attack

[← Birdling](../kibo/Birdling_500297.md) · [arena index](README.md)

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

## Seed Bomb — Arena Special Skill

id `50002310` · JP 種爆弾 · internal 种子爆弹 · element Wood Attribute

Fires seeds, dealing Wood DMG to enemies.

> Fires seeds at enemies, dealing Wood DMG equal to 445% of ATK.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500023009` **Damage** — 【擂台】伤害元素 (单次触发，对目标造成[类型]伤害128) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*44500)/10000` | `1#44500\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020024` · JP 特性 · internal 叶绿素

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200243` **ChangeKiBoVersusCost** — 【擂台】菜鸡-场上友方奇波阵亡回COST (立刻获得1COST) · combineType Cover, combineNumber -1, elementType ChangeKiBoVersusCostElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#1\|2#0\|7#10000` |

- `510200244` **ChangeProperty** — 【擂台】菜鸡-生命值上升15% · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000/10000` | `1#2000\|2#0\|7#10000` |

- `510200245` **ChangeKiBoVersusCost** — 【擂台】菜鸡-回复行动点 (立刻获得1COST) · combineType Cover, combineNumber -1, elementType ChangeKiBoVersusCostElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#1\|2#0\|7#10000` |
