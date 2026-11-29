# Kaea — Kibo Arena

JP カエア · id `500752` · element Water Attribute · tier 5 · race Unique, Beast · role Support

[← Kaea](../kibo/Kaea.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Rainbow Rain — Arena Special Skill

id `50075204` · JP 虹の雨 · internal 彩虹之雨 · element Water Attribute

Summons a field that increases DEF and Healing Received for allied Kibo inside. Also deals Water DMG to enemies in the field.

> Summons a field that lasts 10s. Increases DEF of allied Kibo inside by 20% for 10s, and their Healing Received by 15% for 10s. Also deals up to 380% of ATK as Water DMG to enemies in the field.

**Cooldown in the Kibo Arena:** 12 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500752010` **ChangeProperty** — 【擂台】盖娅-受到治疗增益1 (受到治疗效果提升【10%】，持续4秒) · combineType Block, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `1500` | `1#1500\|2#0\|7#10000` |

- `500752011` **ChangeProperty** — 【擂台】盖娅-物理防御增益1 (物理防御提升【2.40%】，持续4秒) · combineType Block, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `2000/10000` | `1#2000\|2#0\|7#10000` |

- `500752018` **Damage** — 【擂台】对领域内的敌人造成伤害 · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*3800)/10000` | `1#3800\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020752` · JP 特性 · internal 治愈云朵

When dealing DMG, has a chance to restore HP to allied Kibo on the field. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> When dealing DMG, has a 30% chance to heal each on-field allied Kibo for 1% of its Max HP. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510752002` **Damage** — 【擂台】浮云治疗 (target 8%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*100)/10000` | `1#100\|2#0\|7#10000` |
