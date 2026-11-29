# Golden Eternity

[← traits](README.md)

## Golden Eternity

id `520184` · JP 黄金の永遠 · internal 黄金永恒

When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

> When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `520184008` **Damage** — 被动-黄金丰穗-治疗效果 · combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*3000)/10000` | `1#3000\|2#0` |

## Kibo with this trait

- [Seresha](../kibo/Seresha.md) — fixed trait
