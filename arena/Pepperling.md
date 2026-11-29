# Pepperling — Kibo Arena

JP カラベッコ · id `500817` · element Fire Attribute · tier 3 · race Unique, Feather · role Support

[← Pepperling](../kibo/Pepperling.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## It's Getting Hot — Arena Special Skill

id `50081704` · JP 熱くなってきた · internal 太燃了 · element Fire Attribute

Deals Fire DMG to enemies and increases their Fire DMG Taken.

> Flies up, then dives at enemies and crashes into the ground. On hit, deals Fire DMG equal to 208% of ATK and increases the Fire DMG enemies take by 20% for 16s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500817006` **Damage** — 【擂台】大招伤害-砸地 · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*20800)/10000` | `1#20800\|2#0\|7#10000` |

- `500817007` **ChangeProperty** — 【擂台】火元素抗性下降 (火元素抗性下降20%，持续16秒) · combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `-2000` | `1#-2000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020818` · JP 特性 · internal 燃起来

After using a Kibo Special Skill, restores Deployment Cost. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> After using a Kibo Special Skill, restores 1 Deployment Cost, up to 5 per 1 battle. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.
