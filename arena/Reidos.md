# Reidos — Kibo Arena

JP レイドス · id `500751` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

[← Reidos](../kibo/Reidos.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Forest Guardian's Bind — Arena Special Skill

id `50075105` · JP 森の守護者の拘束 · internal 森境束缚 · element Wood Attribute

Attacks enemies, dealing Wood DMG and inflicting "Bind". "Bind": The target cannot move.

> Summons a thicket. Its vines extend to deal Wood DMG equal to 460% of ATK to enemies and inflict "Bind" for 6s. "Bind": The target cannot move.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Pet Latia Forest Binding damage — 246%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 460% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500751007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#46000\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Pet Latia Forest Binding control effect — 6s*

  | Lv | duration |  |
  |---|---|
  | 1 | 5 s |  |

  <details><summary>raw data</summary>

  element `500751008` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 11 `A` (ms)

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020751` · JP 特性 · internal 鹿茸生长

When using a Special Skill, grants shields to allied Kibo on the field and heals them. While off-field, continuously restores this Kibo's Energy.

> Using a Kibo Special Skill shields allied Kibo on the field for 5% of their respective Max HP and restores 0.5% of their respective Max HP every second for 10s. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Latia - trait shield — 5% shield*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 5% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `510207513` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 108 `(target.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#500\|2#10000\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Latia - trait recovery — Restore 1% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.5% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `510207514` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#50\|2#0\|7#10000`

  </details>
