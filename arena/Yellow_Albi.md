# Yellow Albi — Kibo Arena

JP イエローアルビ · id `500933` · element Light · tier 5 · race Unique, Feather · role Support

[← Yellow Albi](../kibo/Yellow_Albi.md) · [arena index](README.md)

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

## Iron Fist of Wisdom — Arena Special Skill

id `50093305` · JP 叡智の鉄拳 · internal 睿智勾拳 · element Light

Hits enemies repeatedly for Light DMG.

> Launches the enemy with an uppercut, dealing Light DMG equal to 180% of ATK. Then drops and slams the ground, dealing Light DMG equal to 297% of ATK and creating a Light Sigil. After a short delay, the Sigil explodes, dealing Light DMG equal to 396% of ATK.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Yellow Albi Strike — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 180% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500933007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18000\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Yellow Albi Strike Ground — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 297% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500933008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#29700\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Yellow Albi - Light Array Damage — 30%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 396% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500933009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#39600\|2#0`

  </details>

## Trait — Arena Trait

id `51020933` · JP 特性 · internal 黄羽阿尔比特性

Increases this Kibo's Light DMG. Takes more Dark DMG and less DMG from other elements.

> Increases own Light DMG by 20%, reduces non-Dark DMG taken by 10%, and increases Dark DMG taken by 10%.
