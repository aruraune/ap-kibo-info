# Dauntless I

[← factors](README.md)

JP 剛胆・普通 · id `532047` · rarity 3 · type Damage Boost

Mutates into: [Dauntless II](Dauntless_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Dauntless I

id `532047` · JP 剛胆・普通 · internal 胆识·普通

Increases the CRIT Rate of this Kibo's Kibo Special Skill by 5% and its CRIT DMG by 11.3%.

> Increases the CRIT Rate of this Kibo's Kibo Special Skill by 5% and its CRIT DMG by 11.3%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532047001` **ChangeProperty** — 攻-破锋Ⅰ (【职业因子】特技伤害的暴击率提升4%) · maxCount -1, combineType Cover, combineNumber 6, frequency -1, frequencyType CauseDmgCount, attributeID CRI, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0` |

- `532047002` **ChangeProperty** — 攻-破锋Ⅰ (【职业因子】特技伤害的暴伤提升20%) · maxCount -1, combineType Cover, combineNumber 6, frequency -1, frequencyType CauseDmgCount, attributeID CRI_DMG, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1130` | `1#1130\|2#0` |

## Kibo that list it

- [Ballmou](../kibo/Ballmou.md) — innate factor pool
- [Billiver](../kibo/Billiver.md) — innate factor pool
- [Birdling](../kibo/Birdling.md) — innate factor pool
- [Birdling](../kibo/Birdling_500297.md) — innate factor pool
- [Cabbird](../kibo/Cabbird.md) — innate factor pool
- [Cabbird](../kibo/Cabbird_500298.md) — innate factor pool
- [Flaimo](../kibo/Flaimo.md) — innate factor pool
- [Flufous](../kibo/Flufous.md) — innate factor pool
- [Foley](../kibo/Foley.md) — innate factor pool
- [Frau](../kibo/Frau.md) — innate factor pool
- [Grinmask](../kibo/Grinmask.md) — innate factor pool
- [Gurumonk](../kibo/Gurumonk.md) — innate factor pool
- [Hawkle](../kibo/Hawkle.md) — innate factor pool
- [Hellmask](../kibo/Hellmask.md) — innate factor pool
- [Homey](../kibo/Homey.md) — innate factor pool
- [Leoburn](../kibo/Leoburn.md) — innate factor pool
- [Lindy](../kibo/Lindy.md) — innate factor pool
- [Luporime](../kibo/Luporime.md) — innate factor pool
- [Melareed](../kibo/Melareed.md) — innate factor pool
- [Melppo](../kibo/Melppo.md) — innate factor pool
- [Mohunga](../kibo/Mohunga.md) — innate factor pool
- [Monya](../kibo/Monya.md) — innate factor pool
- [Moomo](../kibo/Moomo.md) — innate factor pool
- [Mustiva](../kibo/Mustiva.md) — innate factor pool
- [Peachy](../kibo/Peachy.md) — innate factor pool
- [Salamand](../kibo/Salamand.md) — innate factor pool
- [Scarleck](../kibo/Scarleck.md) — innate factor pool
- [Shurak](../kibo/Shurak.md) — innate factor pool
- [Skyhawk](../kibo/Skyhawk.md) — innate factor pool
- [Taurick](../kibo/Taurick.md) — innate factor pool
- [Tempest](../kibo/Tempest.md) — innate factor pool
- [Udda](../kibo/Udda.md) — innate factor pool
- [Waokey](../kibo/Waokey.md) — innate factor pool
- [Waver](../kibo/Waver.md) — innate factor pool
- [Windel](../kibo/Windel.md) — innate factor pool
- [Windy](../kibo/Windy.md) — innate factor pool
- [Wrathmask](../kibo/Wrathmask.md) — innate factor pool
- [Ysgar](../kibo/Ysgar.md) — innate factor pool
