# Sharp Mind

[← factors](README.md)

JP 頭脳明晰 · id `533817` · rarity 6 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 0 of 19200 (0.00%), pool 1002: weight 0 of 19900 (0.00%)

## Sharp Mind

id `533817` · JP 頭脳明晰 · internal 灵巧聪慧

When this Kibo deals DMG to an enemy, increases the All Elemental DMG that enemy takes by 15% for 10s.

> When dealing DMG, increases the enemy's All Elemental DMG Taken by 25% for 10s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — On attack, applies All Elemental RES Down 1%.*
  - then applies element `533817002`: **NORMAL_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817004`: **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817005`: **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817006`: **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817007`: **ICE_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817008`: **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817009`: **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817010`: **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*
  - then applies element `533817011`: **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `533817001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **NORMAL_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817002` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID NORMAL_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817004` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817005` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID EARTH_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817006` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID WOOD_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **ICE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817007` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID ICE_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817008` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817009` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817010` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID LIGHT_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Misfortune — All elemental resistance -1%*

  duration: 10 s · amount: -1500

  <details><summary>raw data</summary>

  element `533817011` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0`

  </details>

- `533817003`: no config asset
## Kibo that list it

- [Almaro](../kibo/Almaro.md) — shiny factor pool
- [Amalteia](../kibo/Amalteia.md) — shiny factor pool
- [Beaflow](../kibo/Beaflow.md) — shiny factor pool
- [Beaver](../kibo/Beaver.md) — shiny factor pool
- [Big Chalky & Inky](../kibo/Big_Chalky__Inky.md) — shiny factor pool
- [Bluda](../kibo/Bluda.md) — shiny factor pool
- [Blue Signa](../kibo/Blue_Signa.md) — shiny factor pool
- [Boaraga](../kibo/Boaraga.md) — shiny factor pool
- [Bromol](../kibo/Bromol.md) — shiny factor pool
- [Bron](../kibo/Bron.md) — shiny factor pool
- [Browdy](../kibo/Browdy.md) — shiny factor pool
- [Bunbun](../kibo/Bunbun.md) — shiny factor pool
- [Cheeky](../kibo/Cheeky.md) — shiny factor pool
- [Cheshabat](../kibo/Cheshabat.md) — shiny factor pool
- [Chofuko](../kibo/Chofuko.md) — shiny factor pool
- [Chonoko](../kibo/Chonoko.md) — shiny factor pool
- [Cobaltag](../kibo/Cobaltag.md) — shiny factor pool
- [Corovulpe](../kibo/Corovulpe.md) — shiny factor pool
- [Crimzol](../kibo/Crimzol.md) — shiny factor pool
- [Didi](../kibo/Didi.md) — shiny factor pool
- [Downybrinny](../kibo/Downybrinny.md) — shiny factor pool
- [Drazure](../kibo/Drazure.md) — shiny factor pool
- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — shiny factor pool
- [Drogeco](../kibo/Drogeco.md) — shiny factor pool
- [Fidro](../kibo/Fidro.md) — shiny factor pool
- [Fifi](../kibo/Fifi.md) — shiny factor pool
- [Firel](../kibo/Firel.md) — shiny factor pool
- [Fireraga](../kibo/Fireraga.md) — shiny factor pool
- [Firock](../kibo/Firock.md) — shiny factor pool
- [Flame Raga](../kibo/Flame_Raga.md) — shiny factor pool
- [Floratail](../kibo/Floratail.md) — shiny factor pool
- [Folimelus](../kibo/Folimelus.md) — shiny factor pool
- [Folrog](../kibo/Folrog.md) — shiny factor pool
- [Foundy](../kibo/Foundy.md) — shiny factor pool
- [Froglee](../kibo/Froglee.md) — shiny factor pool
- [Frogremi](../kibo/Frogremi.md) — shiny factor pool
- [Fulief](../kibo/Fulief.md) — shiny factor pool
- [Fumo](../kibo/Fumo.md) — shiny factor pool
- [Furnefi](../kibo/Furnefi.md) — shiny factor pool
- [Gadori](../kibo/Gadori.md) — shiny factor pool
- [Garlicbird](../kibo/Garlicbird.md) — shiny factor pool
- [Garlicfluff](../kibo/Garlicfluff.md) — shiny factor pool
- [Gayak](../kibo/Gayak.md) — shiny factor pool
- [Goldleaf Oni](../kibo/Goldleaf_Oni.md) — shiny factor pool
- [Grago](../kibo/Grago.md) — shiny factor pool
- [Granzalos](../kibo/Granzalos.md) — shiny factor pool
- [Gururu](../kibo/Gururu.md) — shiny factor pool
- [Gusthawk](../kibo/Gusthawk.md) — shiny factor pool
- [Hawkle](../kibo/Hawkle.md) — shiny factor pool
- [Heavylo](../kibo/Heavylo.md) — shiny factor pool
- [Heidi](../kibo/Heidi.md) — shiny factor pool
- [Hellmask](../kibo/Hellmask.md) — shiny factor pool
- [Ignest](../kibo/Ignest.md) — shiny factor pool
- [Inkchalk Haunt](../kibo/Inkchalk_Haunt.md) — shiny factor pool
- [Inky & Chalky](../kibo/Inky__Chalky.md) — shiny factor pool
- [Jadefox](../kibo/Jadefox.md) — shiny factor pool
- [Jadeion](../kibo/Jadeion.md) — shiny factor pool
- [Kaea](../kibo/Kaea.md) — shiny factor pool
- [King Raga](../kibo/King_Raga.md) — shiny factor pool
- [Kinoka](../kibo/Kinoka.md) — shiny factor pool
- [Larappo](../kibo/Larappo.md) — shiny factor pool
- [Larati](../kibo/Larati.md) — shiny factor pool
- [Lazaduna](../kibo/Lazaduna.md) — shiny factor pool
- [Lazulin](../kibo/Lazulin.md) — shiny factor pool
- [Leafox](../kibo/Leafox.md) — shiny factor pool
- [Magmalos](../kibo/Magmalos.md) — shiny factor pool
- [Master Beaver](../kibo/Master_Beaver.md) — shiny factor pool
- [Mimic](../kibo/Mimic.md) — shiny factor pool
- [Mokoon](../kibo/Mokoon.md) — shiny factor pool
- [Nebula Eon](../kibo/Nebula_Eon.md) — shiny factor pool
- [Notepole](../kibo/Notepole.md) — shiny factor pool
- [Nyahoo](../kibo/Nyahoo.md) — shiny factor pool
- [Owlnighter](../kibo/Owlnighter.md) — shiny factor pool
- [Pamora](../kibo/Pamora.md) — shiny factor pool
- [Pepperbird](../kibo/Pepperbird.md) — shiny factor pool
- [Pepperling](../kibo/Pepperling.md) — shiny factor pool
- [Ponylo](../kibo/Ponylo.md) — shiny factor pool
- [Radiva](../kibo/Radiva.md) — shiny factor pool
- [Rafau](../kibo/Rafau.md) — shiny factor pool
- [Reemo](../kibo/Reemo.md) — shiny factor pool
- [Reidos](../kibo/Reidos.md) — shiny factor pool
- [Roccolo](../kibo/Roccolo.md) — shiny factor pool
- [Rubeetle](../kibo/Rubeetle.md) — shiny factor pool
- [Rubitz](../kibo/Rubitz.md) — shiny factor pool
- [Rulief](../kibo/Rulief.md) — shiny factor pool
- [Rulnefi](../kibo/Rulnefi.md) — shiny factor pool
- [Sapitz](../kibo/Sapitz.md) — shiny factor pool
- [Sapphiras](../kibo/Sapphiras.md) — shiny factor pool
- [Seadro](../kibo/Seadro.md) — shiny factor pool
- [Searock](../kibo/Searock.md) — shiny factor pool
- [Senzaro](../kibo/Senzaro.md) — shiny factor pool
- [Sharbit](../kibo/Sharbit.md) — shiny factor pool
- [Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) — shiny factor pool
- [Skyhawk](../kibo/Skyhawk.md) — shiny factor pool
- [Snowbow](../kibo/Snowbow.md) — shiny factor pool
- [Snowmy](../kibo/Snowmy.md) — shiny factor pool
- [Starmy of the Falling Light](../kibo/Starmy_of_the_Falling_Light.md) — shiny factor pool
- [Tempest](../kibo/Tempest.md) — shiny factor pool
- [Titterbat](../kibo/Titterbat.md) — shiny factor pool
- [Towtow](../kibo/Towtow.md) — shiny factor pool
- [Windel](../kibo/Windel.md) — shiny factor pool
- [Windy](../kibo/Windy.md) — shiny factor pool
- [Yellow Albi](../kibo/Yellow_Albi.md) — shiny factor pool
- [Yellowda](../kibo/Yellowda.md) — shiny factor pool
