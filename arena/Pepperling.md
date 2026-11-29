# Pepperling — Kibo Arena

JP カラベッコ · id `500817` · element Fire Attribute · tier 3 · race Unique, Feather · role Support

[← Pepperling](../kibo/Pepperling.md) · [arena index](README.md)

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

## It's Getting Hot — Arena Special Skill

id `50081704` · JP 熱くなってきた · internal 太燃了 · element Fire Attribute

Deals Fire DMG to enemies and increases their Fire DMG Taken.

> Flies up, then dives at enemies and crashes into the ground. On hit, deals Fire DMG equal to 208% of ATK and increases the Fire DMG enemies take by 20% for 16s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ultimate damage - ground slam*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 208% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500817006` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#20800\|2#0\|7#10000`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Fire resistance down — Fire resistance down 20%, lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2000 |

  <details><summary>raw data</summary>

  element `500817007` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020818` · JP 特性 · internal 燃起来

After using a Kibo Special Skill, restores Deployment Cost. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> After using a Kibo Special Skill, restores 1 Deployment Cost, up to 5 per 1 battle. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.
