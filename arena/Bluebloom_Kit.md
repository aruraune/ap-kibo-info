# Bluebloom Kit — Kibo Arena

JP 青華の幼狐 · id `500609` · element Fire Attribute, Wind · tier 6 · race Unique, Beast · role Support

[← Bluebloom Kit](../kibo/Bluebloom_Kit.md) · [arena index](README.md)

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

## Peach Blossom Spiritfire — Arena Special Skill

id `50060905` · JP 桃華の霊焔 · internal 桃华灵焰 · element Fire Attribute

Gathers flames and deals Fire DMG to enemies. While "Interwoven Bonds" is active, also fires spiritfox flames for Fire DMG. "Interwoven Bonds": Further increases Fire DMG dealt.

> Condenses 1 spiritfox flame to attack enemies, dealing up to 60% of ATK as Fire DMG. While "Gathered Bonds" is active, fires 2 additional spiritfox flames for up to 120% of ATK as Fire DMG. "Gathered Bonds": Further increases Fire DMG dealt by 20%.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Fireball-Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 60% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500609004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020609` · JP 特性 · internal 结缘

Each use of a Kibo Special Skill grants "Bond" to allied Kibo. Can stack. "Bond": Increases Fire DMG dealt. At 9 stacks, grants "Interwoven Bonds". "Interwoven Bonds": Further increases Fire DMG dealt.

> Each use of a Kibo Special Skill grants allied Kibo 3 stacks of "Bond". "Bond": Increases Fire DMG dealt by {0} per 1 stack. Lasts 16s, max 9 stacks. At 9 stacks, also gains "Interwoven Bonds" for 16s. "Interwoven Bonds": Increases Fire DMG dealt by an additional {1}.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 3% | 20% |
