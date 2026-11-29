# Drablaze — Kibo Arena

JP ドラグブレイズ · id `500766` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

[← Drablaze](../kibo/Drablaze.md) · [arena index](README.md)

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

## Dragonfire Descent — Arena Special Skill

id `50076610` · JP 竜炎降臨 · internal 龙炎降世 · element Fire Attribute

Hits enemies repeatedly, dealing Fire DMG. Enhances this skill once "Ragefire" reaches the required amount. "Ragefire": Increases the target's Max HP.

> The fire dragon dives into the target area, dealing Fire Damage equal to 8% of this Kibo's Max HP. It then breathes fire, dealing up to 16% of this Kibo's Max HP as Fire Damage. At the following "Fury" thresholds, the skill gains additional effects: 60 stacks: The breath leaves embers in its path. After the second sweep, they explode, dealing additional Fire Damage equal to 18% of this Kibo's Max HP to enemies in range. 120 stacks: The additional effect deals Fire Damage that ignores DEF. 180 stacks: All damage from this skill is Fire Damage that ignores DEF. "Fury": Each stack increases the holder's Max HP by 1.5%.

**Cooldown in the Kibo Arena:** 6 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Ground Slam Long Knockback damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500766045` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#800\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Flamethrower damage — 5% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500766046` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#800\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Explosion damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 18% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500766047` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1800\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Explosion damage (enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 18% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500766053` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1800\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Ground Slam Long Knockback damage (enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500766054` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#800\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Flamethrower damage (enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500766055` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#800\|2#0`

  </details>

## Trait — Arena Trait

id `51020766` · JP 特性 · internal 龙怒

Accumulates "Smoldering Ragefire" whenever it takes DMG. Using a Kibo Special Skill consumes all accumulated "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP.

> Gains 1 stack of "Smoldering Ragefire" each time it takes DMG. Using a Kibo Special Skill consumes all "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP by 1.5% per 1 stack.
