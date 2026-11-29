# Tweech — Kibo Arena

JP ツイーチ · id `500605` · element Wind · tier 4 · race Unique, Feather · role Healing

[← Tweech](../kibo/Tweech.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Restorative Dust — Arena Special Skill

id `50060506` · JP 回復の粉塵 · internal 治疗粉尘 · element Wind

Continuously restores HP to nearby allied Kibo.

> Circles in the air, healing nearby allied Kibo up to 3 times. Restores 3.2% of this Kibo's Max HP per 1 heal.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500605003` **Damage** — 治疗 (target 8%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*320)/10000` | `1#320\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020606` · JP 特性 · internal 信使

When using a Kibo Special Skill, increases this Kibo's Healing Bonus. Can stack. While off-field, continuously restores this Kibo's Energy.

> Using a Kibo Special Skill increases own Healing Bonus by 6%, up to 5 stacks. While waiting to be deployed, restores 25 Energy to self every second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510206062` **ChangeProperty** — 飞信雀-被动 (生命值下降10%) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0\|7#10000` |

- `510206063` **ChangeProperty** — 飞信雀-被动 (治疗效果上升42%) · combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `3000` | `1#3000\|2#0\|7#10000` |

- `510206064` **ChangeProperty** — 【擂台】飞信雀-被动 治疗效果提升 · combineType Overlying, combineNumber 5, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `600` | `1#600\|2#0\|7#10000` |
