# Great Wolf Ur — Kibo Arena

JP 大狼ウル · id `501018` · element Ice · tier 5 · race Unique, Beast · role Attack

[← Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Ice Pillar Storm — Arena Special Skill

id `50035605` · JP 氷柱ストーム · internal 冰锥风暴 · element Ice

Attacks with ice pillars multiple times, dealing Ice DMG and inflicting "Freeze" on enemies hit.

> Conjures an Ice Pillar Tempest and fires 3 waves of pillars. Each wave deals Ice DMG equal to 24% of ATK 9 times. Then fires a giant ice pillar, dealing Ice DMG equal to 137% of ATK and inflicting "Freeze" for 3s on enemies hit. When the giant pillar bursts, it deals Ice DMG equal to 152% of ATK. "Freeze": The target cannot act.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Great Wolf Ur - small bullet damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500356009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Great Wolf Ur - large bullet damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 137% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500356010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#13700\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Great Wolf Ur - large bullet ground break damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 152% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500356012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#15200\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020356` · JP 特性 · internal 霜爪

Continuously restores this Kibo's Energy while off-field. Dealing DMG to enemies inflicts "Frostbite". Stacks. "Frostbite": Reduces the target's Healing Received.

> While off-field, restores 25 Energy to self every second. Dealing DMG to an enemy inflicts 1 stack of "Frostbite". "Frostbite": Reduces the bearer's Healing Received by 1.6% per 1 stack. Lasts 12s, max 50 stacks.
