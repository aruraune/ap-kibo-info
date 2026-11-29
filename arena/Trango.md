# Trango — Kibo Arena

JP トランゴ · id `500206` · element Light · tier 3 · race Unique, Scale · role Support

[← Trango](../kibo/Trango.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Earthquake Reverberation — Arena Special Skill

id `50020605` · JP 地揺れの残響 · internal 震地回响 · element Light

Deals Light DMG to nearby enemies and shields allied Kibo on the field. Allied Kibo with this shield deal more Light DMG.

> Stomps the ground for Light DMG equal to 172% of ATK to nearby enemies. Also grants on-field allied Kibo a shield equal to 8% of their individual Max HP for 10s. While shielded, they deal 20% more Light DMG.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500206007` **Shield** — 【擂台】驮驮回响 护盾效果 · combineType Coexist, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(self.MAXHP[0]*800)/10000` | `1#800\|2#10000\|7#10000` |

- `500206008` **ChangeProperty** — 【擂台】驮驮回响 加伤效果 · combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `2000` | `1#2000\|2#0\|7#10000` |

- `500206009` **Damage** — 【擂台】驮驮回响伤害 (单次触发，对目标造成[类型]伤害) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(17200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#17200\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020206` · JP 特性 · internal 光肤

Reduces own ATK and increases allied Kibo's DEF and Light DMG.

> Reduces own ATK by 10%, increases allied Kibo DEF by 20%, and increases their Light DMG dealt by 10%.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510202061` **ChangeProperty** — 驮驮龙-攻击力降低 · combineType Cover, frequency 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0\|7#10000` |

- `510202062` **ChangeProperty** — 驮驮龙-防御力提升 · combineType Cover, frequency 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000/10000` | `1#2000\|2#0\|7#10000` |

- `510202063` **ChangeProperty** — 驮驮龙-光属伤害提升 · combineType Cover, frequency 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000` | `1#1000\|2#0\|7#10000` |
