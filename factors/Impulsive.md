# Impulsive

[← factors](README.md)

JP 衝動的 · id `531054` · rarity 2 · type Self-Debuffs

## Impulsive

id `531054` · JP 衝動的 · internal 冲动

At the start of battle, reduces DEF by 45 for 15s.

> At the start of battle, reduces DEF by 45 for 15s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

