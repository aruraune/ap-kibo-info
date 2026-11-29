# Dreambloom Nine-Tail — Kibo Arena

JP 夢華の九尾 · id `500611` · element Fire Attribute, Wind · tier 6 · race Unique, Beast · role Support

[← Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) · [arena index](README.md)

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

## Crimson Duskfire — Arena Special Skill

id `50061105` · JP 緋霞熾炎 · internal 绯霞炽炎 · element Fire Attribute

Gathers flames and deals Fire DMG to enemies. While "Interwoven Bonds" is active, also fires spiritfox flames for Fire DMG. "Interwoven Bonds": Further increases Fire DMG dealt.

> Gathers 9 spirit fox flames to attack enemies, dealing up to 540% of ATK as Fire DMG. While "Gathered Bonds" is active, fires 3 additional enhanced spirit fox flames, dealing up to 273% of ATK as Fire DMG. "Gathered Bonds": The bearer deals an additional 20% Fire DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dreambloom Nine-Tail - Crimson Blaze Fireball - Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 60% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500611004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Crimson Spirit Flame - Enhanced Bullet Explosion Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 91% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500611005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#9100\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020611` · JP 特性 · internal 结缘

Each use of a Kibo Special Skill grants "Bond" to allied Kibo. Can stack. "Bond": Increases Fire DMG dealt. At 9 stacks, grants "Interwoven Bonds". "Interwoven Bonds": Further increases Fire DMG dealt.

> Each use of a Kibo Special Skill grants allied Kibo 3 stacks of "Bond". "Bond": Increases the bearer's Fire DMG by 3% per 1 stack. Lasts 16s, max 9 stacks. At 9 stacks, also gains "Gathered Bonds" for 16s. "Gathered Bonds": The bearer deals an additional 20% Fire DMG.
