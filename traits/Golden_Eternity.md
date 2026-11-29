# Golden Eternity

[← traits](README.md)

## Golden Eternity

id `520184` · JP 黄金の永遠 · internal 黄金永恒

When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

> When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - Healing effect*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `520184008` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#3000\|2#0`

  </details>

## Kibo with this trait

- [Seresha](../kibo/Seresha.md) — fixed trait
