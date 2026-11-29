# Silkbloom Spiritfox — Kibo Arena

JP 綺華の霊狐 · id `500610` · element Fire Attribute, Wind · tier 6 · race Unique, Beast · role Support

[← Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Silkbloom Bondfire — Arena Special Skill

id `50061005` · JP 綺芳縁火 · internal 绮芳缘火 · element Fire Attribute

Gathers flames and deals Fire DMG to enemies. While "Interwoven Bonds" is active, also fires spiritfox flames for Fire DMG. "Interwoven Bonds": Further increases Fire DMG dealt.

> Gathers 3 spirit fox flames to attack enemies, dealing up to 180% of ATK as Fire DMG. While "Gathered Bonds" is active, fires 2 additional spirit fox flames and 1 enhanced spirit fox flame, dealing up to 211% of ATK as Fire DMG. "Gathered Bonds": The bearer deals an additional 20% Fire DMG.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500610004` **Damage** — 【擂台】绯红灵焰-子弹伤害 (35%-火属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*6000)/10000` | `1#6000\|2#0\|7#10000` |

- `500610007` **Damage** — 【擂台】绯红灵焰-强化子弹爆炸伤害 (35%-火属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*9100)/10000` | `1#9100\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020610` · JP 特性 · internal 结缘

Each use of a Kibo Special Skill grants "Bond" to allied Kibo. Can stack. "Bond": Increases Fire DMG dealt. At 9 stacks, grants "Interwoven Bonds". "Interwoven Bonds": Further increases Fire DMG dealt.

> Each use of a Kibo Special Skill grants allied Kibo 3 stacks of "Bond". "Bond": Increases Fire DMG dealt by {0} per 1 stack. Lasts 16s, max 9 stacks. At 9 stacks, also gains "Interwoven Bonds" for 16s. "Interwoven Bonds": Increases Fire DMG dealt by an additional {1}.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 3% | 20% |
