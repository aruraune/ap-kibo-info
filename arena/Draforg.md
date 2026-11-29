# Draforg — Kibo Arena

JP ドラフォルグ · id `500765` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

[← Draforg](../kibo/Draforg.md) · [arena index](README.md)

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

## Draforg's Blaze — Arena Special Skill

id `50076510` · JP ドラフォルグの烈火 · internal 炽焰煌煌 · element Fire Attribute

Hits enemies repeatedly, dealing Fire DMG. Enhances this skill once "Ragefire" reaches the required amount. "Ragefire": Increases the target's Max HP.

> Breathes scorching dragonfire across the enemy's area, dealing up to 14.4% of this Kibo's Max HP as Fire DMG. "Ragefire" enhances this skill at the following stack thresholds: 60 stacks: Adds an effect. Dragonfire leaves embers along its path. After the sweep, they explode, dealing additional Fire DMG equal to 16% of this Kibo's Max HP to enemies in the area. 120 stacks: The additional effect deals Fire DMG that ignores DEF. 180 stacks: All DMG becomes Fire DMG that ignores DEF. "Ragefire": Increases the bearer's Max HP by 1.5% per 1 stack.

**Cooldown in the Kibo Arena:** 5.26 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flamethrower Damage — 10% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.2% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500765076` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#720\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flamethrower Damage (Enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.2% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500765077` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#720\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Explosion - Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500765080` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1600\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Explosion - Damage (Enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500765081` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1600\|2#0`

  </details>

## Trait — Arena Trait

id `51020765` · JP 特性 · internal 龙怒

Accumulates "Smoldering Ragefire" whenever it takes DMG. Using a Kibo Special Skill consumes all accumulated "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP.

> Gains 1 stack of "Smoldering Ragefire" each time it takes DMG. Using a Kibo Special Skill consumes all "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP by 1.5% per 1 stack.
