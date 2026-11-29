# Impulsive

[← factors](README.md)

JP 衝動的 · id `531054` · rarity 2 · type Self-Debuffs

## Impulsive

id `531054` · JP 衝動的 · internal 冲动

At the start of battle, reduces DEF by 45 for 15s.

> At the start of battle, reduces DEF by 45 for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MDEF flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Factor effect - On battle start - M.DEF - X — Light Red*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | -45 |

  <details><summary>raw data</summary>

  element `53105401` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID MDEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-45\|2#0\|7#10000`

  </details>

