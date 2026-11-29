# Tsurnefi — Kibo Arena

JP ツルネフィ · id `500048` · element Wood Attribute · tier 2 · race Fantasy, Spirit · role Healing

[← Tsurnefi](../kibo/Tsurnefi.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## The Reverberation of Tsurnefi — Arena Special Skill

id `50004806` · JP ツルネフィの残響 · internal 蔓音回响 · element Wood Attribute

Grants allied Kibo on the field an effect that restores their this Kibo's Energy every 1s while waiting to be deployed. Stacks. Then changes the weather to "Breath of the Forest". "Breath of the Forest": Increases Wood DMG dealt by all Kibo and continuously restores their HP.

> Grants allied Kibo on the field 1 stack of an effect that restores 10 of their own Energy every 1s while waiting to deploy (max 3 stacks). Then resonates with the Star Vessels to change the weather to "Breath of the Forest" for 30s. "Breath of the Forest": All on-field Kibo deal 30% more Wood DMG and recover 0.2% of their Max HP every 2s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Forest Breath Weather-Recovery — 0.5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.2% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `500048010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#20\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Default Heal — 234%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500048018` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3900\|2#0\|7#10000`

  </details>

- **SPR_SEC_BACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Vine Melody Flower-Increase Backline Energy Regen*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10 |

  <details><summary>raw data</summary>

  element `500048020` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020048` · JP 特性 · internal 木花苞

Increases nearby allied Kibo's ATK. Allied Wood Kibo also gain Healing Received. While off-field, continuously restores this Kibo's Energy.

> Increases nearby allied Kibo's ATK by 10%. Allied Wood Kibo also gain 15% Healing Received. While waiting to deploy, restores 25 own Energy per second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Attack buff effect — ATK increased by 16%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510200482` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Healing received buff effect — Healing received increased by 22%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1500 |

  <details><summary>raw data</summary>

  element `510200483` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>
