# Ponylo — Kibo Arena

JP ポニーロ · id `500467` · element Earth · tier 4 · race Unique, Beast · role One Hit

[← Ponylo](../kibo/Ponylo.md) · [arena index](README.md)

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

## Ground-Shaking Strike — Arena Special Skill

id `50046705` · JP 地揺れの一撃 · internal 震踪踏击 · element Earth

Sends a shockwave at enemies, dealing Earth DMG repeatedly.

> Stomps the ground and sends 1 homing seismic wave at the target, dealing up to 504% of ATK as Earth DMG.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500467004` **Damage** — 【擂台】重岩踩踏-伤害 (35%-地属性-物理) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16800)/10000` | `1#16800\|2#0\|7#10000` |

## Trait — Arena Trait

id `510200468` · JP 特性 · internal 大地能量

When taking DMG, restores Energy to allied Kibo on the field.

> When taking DMG, restores 65 Energy to on-field allied Kibo. Can trigger up to 1 time every 5s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510468023` **Sp** — 【擂台】重岩蹄-受伤回能 (立即加50点能量) · combineType Cover, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#65\|2#0\|7#10000` |
