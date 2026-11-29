# Pepperbird — Kibo Arena

JP カラバード · id `500818` · element Fire Attribute · tier 3 · race Unique, Feather · role Support

[← Pepperbird](../kibo/Pepperbird.md) · [arena index](README.md)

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

## Burned Out — Arena Special Skill

id `50081804` · JP 燃え尽きた · internal 燃尽了 · element Fire Attribute

Deals Fire DMG to enemies and increases their Fire DMG Taken.

> Pounces forward after enemies, gathering the flames within and igniting them in a flash. The explosion deals Fire DMG equal to 434% of ATK to enemies and increases the Fire DMG they take by 20% for 16s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ultimate Damage - Explosion — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 434% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500818010` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#43400\|2#0\|7#10000`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Fire Element Resistance Down 2 — Fire Element Resistance Down [15%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2000 |

  <details><summary>raw data</summary>

  element `500818013` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020818` · JP 特性 · internal 燃起来

After using a Kibo Special Skill, restores Deployment Cost. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> After using a Kibo Special Skill, restores 1 Deployment Cost, up to 5 per 1 battle. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.
