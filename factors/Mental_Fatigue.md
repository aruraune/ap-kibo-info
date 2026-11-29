# Mental Fatigue

[← factors](README.md)

JP 精神衰弱 · id `531019` · rarity 1 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Mental Fatigue

id `531019` · JP 精神衰弱 · internal 心理阴影

After this Kibo deals DMG, reduces its All Elemental DMG by 0.5% for 8s, up to 2.5%.

> After this Kibo deals DMG, reduces its All Elemental DMG by 0.5% for 8s, up to 2.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53101903` **ChangeProperty** — 因子效果-命中-火属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101904` **ChangeProperty** — 因子效果-命中-水属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101905` **ChangeProperty** — 因子效果-命中-冰属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101906` **ChangeProperty** — 因子效果-命中-风属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101907` **ChangeProperty** — 因子效果-命中-木属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101908` **ChangeProperty** — 因子效果-命中-地属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101909` **ChangeProperty** — 因子效果-命中-雷属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101910` **ChangeProperty** — 因子效果-命中-光属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101911` **ChangeProperty** — 因子效果-命中-暗属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID DARK_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

- `53101912` **ChangeProperty** — 因子效果-命中-无属性增伤-X (深红) · combineType Overlying, combineNumber 5, attributeID NORMAL_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-50` | `1#-50\|2#0\|7#10000` |

