# Bromol — Kibo Arena

JP ブローモル · id `500137` · element Earth · tier 4 · race Unique, Beast · role One Hit

[← Bromol](../kibo/Bromol.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Rock Spike — Skill

id `5060011` · JP 岩錐 · internal 岩锥 · element Earth

Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Spike - Damage — 20% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of ATK[0] of self |
  | 2 | none | 20% of ATK[0] of self |
  | 3 | none | 20% of ATK[0] of self |
  | 4 | none | 20% of ATK[0] of self |
  | 5 | none | 20% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `506001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2000\|2#0\|3#0\|7#10000`

  </details>

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Armored Charge — Arena Special Skill

id `50013708` · JP 装甲の突撃 · internal 护甲冲锋 · element Earth

Lets out a short roar, shielding nearby allied Kibo and Taunting nearby enemies. Then charges the target, stopping on hit and dealing Earth DMG to enemies in the area.

> Lets out a short bark, giving nearby allied Kibo a shield equal to 5% of this Kibo's Max HP for 10s. Also Taunts nearby enemies for 6s. Then charges at the target, stopping on contact and dealing Earth DMG equal to 215% of ATK to enemies in range.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Shield — Shield equal to 5% Max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 0 s | 5% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500137019` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] 1-hit collision damage — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 86% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137023` (ConfigTDamageElementParams) · maxCount 9999, combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8600\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] 1-hit ram damage — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 129% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137024` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12900\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] 1-hit ram damage - multi-hit hit1 — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 43.33% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137025` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4333\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020137` · JP 特性 · internal 威慑

After using a Kibo Special Skill, reduces this Kibo's DMG Taken.

> After using a Kibo Special Skill, reduces own DMG Taken by 40% for 5s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Boulderbeast - Rage Buildup - energy on hit taken*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510201372` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Boulderbeast - Intimidate - damage reduction*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 5 s | 4000 |

  <details><summary>raw data</summary>

  element `510201374` (ConfigTChangePropertyElementParams) · combineType Cover, frequency 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>
