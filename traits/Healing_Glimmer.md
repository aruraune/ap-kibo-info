# Healing Glimmer

[← traits](README.md)

## Healing Glimmer

id `5101403` · JP 癒しの微光 · internal 治愈微光

After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

> After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Restore HP to all allies equal to 20% of own Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 27% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `510140302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2700\|2#0`

  </details>

## Kibo with this trait

- [Fiar](../kibo/Fiar.md) — fixed trait
- [Picarin](../kibo/Picarin.md) — fixed trait
- [Speekle](../kibo/Speekle.md) — fixed trait
