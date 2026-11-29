# Igneep — Kibo Arena

JP イグニープ · id `500038` · element Fire Attribute · tier 4 · race Unique, Beast · role Attack

[← Igneep](../kibo/Igneep.md) · [arena index](README.md)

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

## Blazing Stomp — Arena Special Skill

id `50003805` · JP 火焔の踏破 · internal 火焰踏击 · element Fire Attribute

Attacks enemies and triggers an explosion, dealing Fire DMG.

> Stomps on enemies and triggers an explosion, dealing up to 590% of ATK as Fire DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Igneep - Exclusive 1 - Flame Stomp first hit — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 280% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500038010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#28000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Igneep - Exclusive 1 - Flame Stomp second hit knock-up — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 310% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500038011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#31000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020039` · JP 特性 · internal 燃角

Increases this Kibo's ATK and CRIT Rate and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Increases own ATK by 10% and CRIT Rate by 5%, and reduces own Max HP by 10%. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Blazehorn Sheep - HP Reduced by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -10% |

  <details><summary>raw data</summary>

  element `510200391` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Blazehorn Sheep - Attack Increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510200392` (ConfigTChangePropertyElementParams) · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazehorn Sheep - Crit Rate Up — 13%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 500 |

  <details><summary>raw data</summary>

  element `510200393` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>
