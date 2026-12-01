# Gladiator

[← traits](README.md)

## Gladiator

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101614` · JP 剣闘士 · internal 角斗者

Increases this Kibo's ATK by 10% when dealing DMG to a boss.

> Increases this Kibo's ATK by 10% when dealing DMG to a boss.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Against boss enemies, ATK increased by 10% when dealing damage*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10% |

  <details><summary>raw data</summary>

  element `510161401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0`

  </details>

## Kibo with this trait

- [Giganshaula](../kibo/Giganshaula.md) — fixed trait
