# Steel Tail

[← traits](README.md)

## Steel Tail

id `5101206` · JP 鋼の尾 · internal 钢尾

Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

> Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Blade Tail — On crit, apply Bleed to the target, dealing 20% of ATK as non-elemental true damage, lasting 15s, stacking up to 3 times;*
  - then applies element `14003`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510120601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dot Damage Universal Bleed*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |

  <details><summary>raw data</summary>

  element `14003` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 3, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

## Kibo with this trait

- [Gurumonk](../kibo/Gurumonk.md) — fixed trait
- [Homey](../kibo/Homey.md) — fixed trait
- [Kukulk](../kibo/Kukulk.md) — fixed trait
- [Waokey](../kibo/Waokey.md) — fixed trait
