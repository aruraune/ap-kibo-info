# Flammable Body

[← traits](README.md)

## Flammable Body

id `5101226` · JP 引火体質 · internal 引火体质

Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

> Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510122601` **rigger** — 引火 (特技伤害有30%概率施加燃烧。) · maxCount -1, combineType Cover, elementType TriggerElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | -0.001 s |  | `1#0\|2#0` |

## Kibo with this trait

- [Chofuko](../kibo/Chofuko.md) — fixed trait
- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — fixed trait
- [Fireraga](../kibo/Fireraga.md) — fixed trait
- [Flame Raga](../kibo/Flame_Raga.md) — fixed trait
- [Leoburn](../kibo/Leoburn.md) — fixed trait
- [Melareed](../kibo/Melareed.md) — fixed trait
- [Monya](../kibo/Monya.md) — fixed trait
