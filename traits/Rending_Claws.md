# Rending Claws

[← traits](README.md)

## Rending Claws

id `5101204` · JP 引き裂きの爪 · internal 撕裂之爪

When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

> When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 20% chance to deal additional 10% ATK non-elemental damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 46% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `510120402` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4600\|2#0`

  </details>

## Kibo with this trait

- [Azaley](../kibo/Azaley.md) — fixed trait
- [Maefon](../kibo/Maefon.md) — fixed trait
- [Maewolf](../kibo/Maewolf.md) — fixed trait
- [Mephi](../kibo/Mephi.md) — fixed trait
- [Nyahoo](../kibo/Nyahoo.md) — fixed trait
- [Owlnighter](../kibo/Owlnighter.md) — fixed trait
