# Frugal III

[← factors](README.md)

JP 質素・卓越 · id `532070` · rarity 5 · type Special Effects

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Frugal III

id `532070` · JP 質素・卓越 · internal 节俭·卓越

After using a Kibo Skill, restores 1.2% of this Kibo's Max Energy.

> After using a Kibo Skill, restores 1.2% of this Kibo's Max Energy.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Support - Energy Regen III — After using a Kibo skill, restore 2% of own max energy*
  - condition 11 with param 13
  - then applies element `532070002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532070001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 2% of max energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 1.2 × current MAXSP of self% |

  <details><summary>raw data</summary>

  element `532070002` (ConfigTSpElementParams) · maxCount -1, combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 266 `(self.MAXSP[0]*A)/10000`

  Lv1: valueParam `1#120\|2#0`

  </details>

## Kibo that list it

- [Crimzol](../kibo/Crimzol.md) — innate factor pool
- [Dur](../kibo/Dur.md) — innate factor pool
- [Fifi](../kibo/Fifi.md) — innate factor pool
- [Firel](../kibo/Firel.md) — innate factor pool
- [Frozest](../kibo/Frozest.md) — innate factor pool
- [Granzalos](../kibo/Granzalos.md) — innate factor pool
- [Gururu](../kibo/Gururu.md) — innate factor pool
- [Icel](../kibo/Icel.md) — innate factor pool
- [Icy](../kibo/Icy.md) — innate factor pool
- [Ignest](../kibo/Ignest.md) — innate factor pool
- [Inkchalk Haunt](../kibo/Inkchalk_Haunt.md) — innate factor pool
- [Inky & Chalky](../kibo/Inky__Chalky.md) — innate factor pool
- [Mimic](../kibo/Mimic.md) — innate factor pool
- [Pepperbird](../kibo/Pepperbird.md) — innate factor pool
- [Pepperling](../kibo/Pepperling.md) — innate factor pool
- [Roccolo](../kibo/Roccolo.md) — innate factor pool
- [Rubeetle](../kibo/Rubeetle.md) — innate factor pool
- [Rubitz](../kibo/Rubitz.md) — innate factor pool
- [Seadro](../kibo/Seadro.md) — innate factor pool
- [Searock](../kibo/Searock.md) — innate factor pool
- [Senzaro](../kibo/Senzaro.md) — innate factor pool
- [Thundel](../kibo/Thundel.md) — innate factor pool
- [Thundy](../kibo/Thundy.md) — innate factor pool
- [Voltest](../kibo/Voltest.md) — innate factor pool
