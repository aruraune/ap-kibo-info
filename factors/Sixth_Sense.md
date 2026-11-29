# Sixth Sense

[← factors](README.md)

JP 第六感 · id `533807` · rarity 6 · type Damage Boost

## Sixth Sense

id `533807` · JP 第六感 · internal 第六感

Allied Kibo deal 12% more All Elemental DMG and take 5.5% less All Elemental DMG. Does not stack.

> Allied Kibo deal 12% more All Elemental DMG and take 5.5% less All Elemental DMG. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533807001`: no config asset
- `533807002` **ChangeProperty** — 伤害增幅+20%-无属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807003` **ChangeProperty** — 伤害增幅+20%-无属性-风属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807004` **ChangeProperty** — 伤害增幅+20%-无属性-地属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807005` **ChangeProperty** — 伤害增幅+20%-无属性-木属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807006` **ChangeProperty** — 伤害增幅+20%-无属性-冰属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807007` **ChangeProperty** — 伤害增幅+20%-无属性-水属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807008` **ChangeProperty** — 伤害增幅+20%-无属性-雷属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807009` **ChangeProperty** — 伤害增幅+20%-无属性-光属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

- `533807010` **ChangeProperty** — 伤害增幅+20%-无属性-暗属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID DARK_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807011` **ChangeProperty** — 抗性+20%-无属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID NORMAL_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807012` **ChangeProperty** — 抗性+20%-火属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807013` **ChangeProperty** — 抗性+20%-风属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807014` **ChangeProperty** — 抗性+20%-地属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807015` **ChangeProperty** — 全队奇波全属性伤害减免+2.6%-木属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807016` **ChangeProperty** — 抗性+20%-冰属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID WATER_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807017` **ChangeProperty** — 抗性+20%-水属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID WATER_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807018` **ChangeProperty** — 抗性+20%-雷属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807019` **ChangeProperty** — 全队奇波全属性伤害减免+2.6%-光属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `533807020` **ChangeProperty** — 全队奇波全属性伤害减免+2.6%-暗属性 · maxCount -1, combineType Cover, combineNumber -1, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

