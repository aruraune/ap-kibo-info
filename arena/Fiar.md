# Fiar — Kibo Arena

JP フィアール · id `500366` · element Light · tier 3 · race Fantasy, Spirit · role Healing

[← Fiar](../kibo/Fiar.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Fiar's Dance — Arena Special Skill

id `50036604` · JP フィアールの舞 · internal 闪萤之舞 · element Light

Continuously restores HP to allied Kibo in the area. When the effect ends, restores additional HP to the nearest allied Kibo.

> For 4s, restores HP equal to 26% of this Kibo's ATK to allied Kibo in range every second. Afterwards, heals the nearest allied Kibo for an additional 145% of this Kibo's ATK.

**Cooldown in the Kibo Arena:** 6.3 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500366005` **Damage** — 【擂台】专属1-最终恢复 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*14500)/10000` | `1#14500\|2#0\|7#10000` |

- `500366006` **Damage** — 【擂台】专属1-恢复 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*2600)/10000` | `1#2600\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020367` · JP 特性 · internal 愈合

After an allied Kibo uses a Special Skill, restores HP to that Kibo. Continuously restores this Kibo's Energy while off-field.

> After an allied Kibo uses a Special Skill, restores HP to that Kibo equal to 15% of this Kibo's ATK. While waiting to be deployed, restores 25 Energy to self every second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510203672` **ChangeProperty** — 【擂台】晶晶萤-愈合-生命值越低受到治疗效果越高 · combineType Cover, combineNumber 1, frequency 1, attributeID SUFFER_HEALUP, calculateType Extra, checkType Away, elementType ChangePropertyElement
  - amount: formula 241 `F_MIN(B,(target.MAXHP[0]-target.CURRENT_HEALTH)/target.MAXHP[0]*A)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 0.001 s | `F_MIN(5000,(target.MAXHP[0]-target.CURRENT_HEALTH)/target.MAXHP[0]*6667)` | `1#6667\|2#5000\|7#10000` |

- `510203675` **Damage** — 【擂台】晶晶莹-被动回血 · combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*1500)/10000` | `1#1500\|2#0\|7#10000` |
