# Might of the Frost King

[← traits](README.md)

## Might of the Frost King

id `5101643` · JP 極寒の王威 · internal 极寒王威

When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

> When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `520201028` **ChangeProperty** — 冰河诅咒-冰元素抗性下降 (冰元素抗性下降【5%+超限强度/100*2%】，持续16秒) · combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `F_MIN(-270,(source.MASTERY[4]*-1467)/10000+-50)` | `1#-1467\|2#-270\|7#10000\|8#-50` |

## Kibo with this trait

- [Jadeion](../kibo/Jadeion.md) — fixed trait
