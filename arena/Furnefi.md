# Furnefi — Kibo Arena

JP フルネフィ · id `500125` · element Wind · tier 2 · race Fantasy, Spirit · role Support

[← Furnefi](../kibo/Furnefi.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Furnefi's Flight Dance — Arena Special Skill

id `50012505` · JP フルネフィの飛舞 · internal 飞绒漫舞 · element Wind

Continuously restores Energy to allied Kibo in range. Allies below 50% Energy recover more.

> Creates a wind field at its location and stirs up tufts of down. Every 2s, restores 38 Energy to allied Kibo inside. Allied Kibo below 50% Energy recover an additional 12 Energy every 2s for 8s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Energy recovery*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `500125006` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#38\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Low-energy extra energy recovery*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `500125007` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#12\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020125` · JP 特性 · internal 援助之风

While on-field, continuously restores Energy to the nearest allied Kibo. While off-field, continuously restores this Kibo's Energy.

> While on-field, restores 100 Energy to the nearest allied Kibo every 10s. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Lanhua - weak compensation - energy recovery*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510201252` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>
