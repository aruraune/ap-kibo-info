# Rainel — Kibo Arena

JP レインエル · id `500003` · element Water Attribute · tier 1 · race Fantasy, Elemental · role Healing

[← Rainel](../kibo/Rainel.md) · [arena index](README.md)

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

## Water Spirit Ripple — Arena Special Skill

id `50000305` · JP 水霊の波紋 · internal 灵偶涟漪 · element Water Attribute

Restores HP to allied Kibo on the field, then changes the weather to "Rain". "Rain": Increases Water DMG dealt by all Water Kibo on the field and continuously applies "Damp" to all Kibo. "Damp": A common Water effect. Some Kibo can use it to trigger other powerful effects.

> Sends out 1 ripple, restoring HP to allied Kibo on the field equal to 43% of this Kibo's ATK. Also restores 1% of its own Max HP every 2s for 10s. Then resonates with a Star Vessel to change the weather to "Overcast Rain" for 30s. "Overcast Rain": Increases Water DMG dealt by all Water Kibo on the field by 30%, and all Kibo on the field gain "Soaked" every second. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500003011` **Damage** — 【擂台】涌泉激荡-恢复 (52%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*4300)/10000` | `1#4300\|2#0\|7#10000` |

- `500003012` **Damage** — 【擂台】涌泉激荡-持续恢复 (2%最大生命值) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*100)/10000` | `1#100\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020004` · JP 特性 · internal 治愈水体

While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field. When near defeat, restores Energy to allied Water Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Water Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200041` **ChangeProperty** — 【擂台】汐灵偶-能量充盈-加回能效果 (水属性奇波回能效率提升20%) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 2 s | `2000` | `1#2000\|2#0\|7#10000` |

- `510200042` **Sp** — 【擂台】汐灵偶-能量充盈-死亡回能 (立即加300点能量) · combineType Cover, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#300\|2#0\|7#10000` |
