# Lucky

[← factors](README.md)

JP 幸運 · id `533824` · rarity 6 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 0 of 19200 (0.00%), pool 1002: weight 0 of 19900 (0.00%)

## Lucky

id `533824` · JP 幸運 · internal 幸运

Using a Kibo Special Skill or Kibo Skill has a 30% chance to increase this Kibo's EX Power by 30% and CRIT DMG by 30% for 10s.

> When using a Kibo Special Skill or Kibo Skill, has a 30% chance to increase this Kibo's EX Power by 55% and CRIT DMG by 55% for 10s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When casting a skill, 10% chance to increase own Overlimit Intensity and Crit Damage by 10% for 10s*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>9000,1,0)` = **9.99%** chance
  - then applies element `533824002`: **MASTERY +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Transcendence intensity increases by 10% for 10s*
  - then applies element `533824003`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Crit damage increases by 10% for 10s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `533824001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Transcendence intensity increases by 10% for 10s*

  duration: 10 s · amount: 30%

  <details><summary>raw data</summary>

  element `533824002` (ConfigTChangePropertyElementParams) · time 10000, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3000\|2#0`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit damage increases by 10% for 10s*

  duration: 10 s · amount: 3000

  <details><summary>raw data</summary>

  element `533824003` (ConfigTChangePropertyElementParams) · time 10000, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0`

  </details>

## Kibo that list it

- [Airay](../kibo/Airay.md) — shiny factor pool
- [Airo](../kibo/Airo.md) — shiny factor pool
- [Almaro](../kibo/Almaro.md) — shiny factor pool
- [Amalteia](../kibo/Amalteia.md) — shiny factor pool
- [Autamit](../kibo/Autamit.md) — shiny factor pool
- [Azaley](../kibo/Azaley.md) — shiny factor pool
- [Ballmou](../kibo/Ballmou.md) — shiny factor pool
- [Batty](../kibo/Batty.md) — shiny factor pool
- [Big Chalky & Inky](../kibo/Big_Chalky__Inky.md) — shiny factor pool
- [Birdling](../kibo/Birdling.md) — shiny factor pool
- [Birdling](../kibo/Birdling_500297.md) — shiny factor pool
- [Boaraga](../kibo/Boaraga.md) — shiny factor pool
- [Boltantis](../kibo/Boltantis.md) — shiny factor pool
- [Breios](../kibo/Breios.md) — shiny factor pool
- [Browdy](../kibo/Browdy.md) — shiny factor pool
- [Bunbun](../kibo/Bunbun.md) — shiny factor pool
- [Cabbird](../kibo/Cabbird.md) — shiny factor pool
- [Cabbird](../kibo/Cabbird_500298.md) — shiny factor pool
- [Cheeky](../kibo/Cheeky.md) — shiny factor pool
- [Cheshabat](../kibo/Cheshabat.md) — shiny factor pool
- [Chiko](../kibo/Chiko.md) — shiny factor pool
- [Chonoko](../kibo/Chonoko.md) — shiny factor pool
- [Cobaltag](../kibo/Cobaltag.md) — shiny factor pool
- [Corovulpe](../kibo/Corovulpe.md) — shiny factor pool
- [Crimzol](../kibo/Crimzol.md) — shiny factor pool
- [Downybrinny](../kibo/Downybrinny.md) — shiny factor pool
- [Drablaze](../kibo/Drablaze.md) — shiny factor pool
- [Draforg](../kibo/Draforg.md) — shiny factor pool
- [Draphy](../kibo/Draphy.md) — shiny factor pool
- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — shiny factor pool
- [Drogeco](../kibo/Drogeco.md) — shiny factor pool
- [Dur](../kibo/Dur.md) — shiny factor pool
- [Electrily](../kibo/Electrily.md) — shiny factor pool
- [Fearclaw](../kibo/Fearclaw.md) — shiny factor pool
- [Fidro](../kibo/Fidro.md) — shiny factor pool
- [Fifi](../kibo/Fifi.md) — shiny factor pool
- [Firebull](../kibo/Firebull.md) — shiny factor pool
- [Firel](../kibo/Firel.md) — shiny factor pool
- [Firock](../kibo/Firock.md) — shiny factor pool
- [Flamme](../kibo/Flamme.md) — shiny factor pool
- [Flammy](../kibo/Flammy.md) — shiny factor pool
- [Flamoo](../kibo/Flamoo.md) — shiny factor pool
- [Floratail](../kibo/Floratail.md) — shiny factor pool
- [Flufous](../kibo/Flufous.md) — shiny factor pool
- [Flyly](../kibo/Flyly.md) — shiny factor pool
- [Foley](../kibo/Foley.md) — shiny factor pool
- [Folimelus](../kibo/Folimelus.md) — shiny factor pool
- [Folrog](../kibo/Folrog.md) — shiny factor pool
- [Foundy](../kibo/Foundy.md) — shiny factor pool
- [Frau](../kibo/Frau.md) — shiny factor pool
- [Froglee](../kibo/Froglee.md) — shiny factor pool
- [Frogremi](../kibo/Frogremi.md) — shiny factor pool
- [Frozest](../kibo/Frozest.md) — shiny factor pool
- [Fulief](../kibo/Fulief.md) — shiny factor pool
- [Fumo](../kibo/Fumo.md) — shiny factor pool
- [Furnefi](../kibo/Furnefi.md) — shiny factor pool
- [Gadori](../kibo/Gadori.md) — shiny factor pool
- [Galtigar](../kibo/Galtigar.md) — shiny factor pool
- [Gayak](../kibo/Gayak.md) — shiny factor pool
- [Giganshaula](../kibo/Giganshaula.md) — shiny factor pool
- [Goldleaf Oni](../kibo/Goldleaf_Oni.md) — shiny factor pool
- [Grago](../kibo/Grago.md) — shiny factor pool
- [Granzalos](../kibo/Granzalos.md) — shiny factor pool
- [Great Wolf Ur](../kibo/Great_Wolf_Ur.md) — shiny factor pool
- [Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) — shiny factor pool
- [Griffa](../kibo/Griffa.md) — shiny factor pool
- [Griffon](../kibo/Griffon.md) — shiny factor pool
- [Grinmask](../kibo/Grinmask.md) — shiny factor pool
- [Gurumonk](../kibo/Gurumonk.md) — shiny factor pool
- [Gururu](../kibo/Gururu.md) — shiny factor pool
- [Halcy](../kibo/Halcy.md) — shiny factor pool
- [Halu](../kibo/Halu.md) — shiny factor pool
- [Harcha](../kibo/Harcha.md) — shiny factor pool
- [Heidi](../kibo/Heidi.md) — shiny factor pool
- [Homey](../kibo/Homey.md) — shiny factor pool
- [Icel](../kibo/Icel.md) — shiny factor pool
- [Icy](../kibo/Icy.md) — shiny factor pool
- [Igneep](../kibo/Igneep.md) — shiny factor pool
- [Ignest](../kibo/Ignest.md) — shiny factor pool
- [Inkchalk Haunt](../kibo/Inkchalk_Haunt.md) — shiny factor pool
- [Inky & Chalky](../kibo/Inky__Chalky.md) — shiny factor pool
- [Jadefox](../kibo/Jadefox.md) — shiny factor pool
- [Jadeion](../kibo/Jadeion.md) — shiny factor pool
- [Kaea](../kibo/Kaea.md) — shiny factor pool
- [King Raga](../kibo/King_Raga.md) — shiny factor pool
- [Kinoka](../kibo/Kinoka.md) — shiny factor pool
- [Kirami](../kibo/Kirami.md) — shiny factor pool
- [Kuku](../kibo/Kuku.md) — shiny factor pool
- [Kukul](../kibo/Kukul.md) — shiny factor pool
- [Kukulk](../kibo/Kukulk.md) — shiny factor pool
- [Larappo](../kibo/Larappo.md) — shiny factor pool
- [Larati](../kibo/Larati.md) — shiny factor pool
- [Leafox](../kibo/Leafox.md) — shiny factor pool
- [Leoburn](../kibo/Leoburn.md) — shiny factor pool
- [Lepidelic](../kibo/Lepidelic.md) — shiny factor pool
- [Lindy](../kibo/Lindy.md) — shiny factor pool
- [Luporime](../kibo/Luporime.md) — shiny factor pool
- [Maefon](../kibo/Maefon.md) — shiny factor pool
- [Maelshark](../kibo/Maelshark.md) — shiny factor pool
- [Maewolf](../kibo/Maewolf.md) — shiny factor pool
- [Magmalos](../kibo/Magmalos.md) — shiny factor pool
- [Melareed](../kibo/Melareed.md) — shiny factor pool
- [Melppo](../kibo/Melppo.md) — shiny factor pool
- [Mimic](../kibo/Mimic.md) — shiny factor pool
- [Mokoon](../kibo/Mokoon.md) — shiny factor pool
- [Monya](../kibo/Monya.md) — shiny factor pool
- [Nebula Eon](../kibo/Nebula_Eon.md) — shiny factor pool
- [Nightmit](../kibo/Nightmit.md) — shiny factor pool
- [Niybat](../kibo/Niybat.md) — shiny factor pool
- [Notepole](../kibo/Notepole.md) — shiny factor pool
- [Peachy](../kibo/Peachy.md) — shiny factor pool
- [Pepperbird](../kibo/Pepperbird.md) — shiny factor pool
- [Pepperling](../kibo/Pepperling.md) — shiny factor pool
- [Phantomfly](../kibo/Phantomfly.md) — shiny factor pool
- [Puffershark](../kibo/Puffershark.md) — shiny factor pool
- [Radiva](../kibo/Radiva.md) — shiny factor pool
- [Rafau](../kibo/Rafau.md) — shiny factor pool
- [Rageshark](../kibo/Rageshark.md) — shiny factor pool
- [Raithump](../kibo/Raithump.md) — shiny factor pool
- [Reemo](../kibo/Reemo.md) — shiny factor pool
- [Reidos](../kibo/Reidos.md) — shiny factor pool
- [Roccolo](../kibo/Roccolo.md) — shiny factor pool
- [Royle](../kibo/Royle.md) — shiny factor pool
- [Rubeetle](../kibo/Rubeetle.md) — shiny factor pool
- [Rubitz](../kibo/Rubitz.md) — shiny factor pool
- [Rulief](../kibo/Rulief.md) — shiny factor pool
- [Rulnefi](../kibo/Rulnefi.md) — shiny factor pool
- [Salamand](../kibo/Salamand.md) — shiny factor pool
- [Sapitz](../kibo/Sapitz.md) — shiny factor pool
- [Sapphiras](../kibo/Sapphiras.md) — shiny factor pool
- [Scareclaw](../kibo/Scareclaw.md) — shiny factor pool
- [Scarleck](../kibo/Scarleck.md) — shiny factor pool
- [Schnelf](../kibo/Schnelf.md) — shiny factor pool
- [Seadro](../kibo/Seadro.md) — shiny factor pool
- [Searock](../kibo/Searock.md) — shiny factor pool
- [Senzaro](../kibo/Senzaro.md) — shiny factor pool
- [Shadiva](../kibo/Shadiva.md) — shiny factor pool
- [Shwoof](../kibo/Shwoof.md) — shiny factor pool
- [Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) — shiny factor pool
- [Snowpup](../kibo/Snowpup.md) — shiny factor pool
- [Staray](../kibo/Staray.md) — shiny factor pool
- [Starmy](../kibo/Starmy.md) — shiny factor pool
- [Starmy of the Falling Light](../kibo/Starmy_of_the_Falling_Light.md) — shiny factor pool
- [Striyak](../kibo/Striyak.md) — shiny factor pool
- [Sweega](../kibo/Sweega.md) — shiny factor pool
- [Tana](../kibo/Tana.md) — shiny factor pool
- [Tangtang](../kibo/Tangtang.md) — shiny factor pool
- [Taurick](../kibo/Taurick.md) — shiny factor pool
- [Teaga](../kibo/Teaga.md) — shiny factor pool
- [Tempest](../kibo/Tempest.md) — shiny factor pool
- [Thundel](../kibo/Thundel.md) — shiny factor pool
- [Thundy](../kibo/Thundy.md) — shiny factor pool
- [Titterbat](../kibo/Titterbat.md) — shiny factor pool
- [Towtow](../kibo/Towtow.md) — shiny factor pool
- [Trimanda](../kibo/Trimanda.md) — shiny factor pool
- [Udda](../kibo/Udda.md) — shiny factor pool
- [Ur](../kibo/Ur.md) — shiny factor pool
- [Ur](../kibo/Ur_501017.md) — shiny factor pool
- [Velvet](../kibo/Velvet.md) — shiny factor pool
- [Vespervamp](../kibo/Vespervamp.md) — shiny factor pool
- [Vindest](../kibo/Vindest.md) — shiny factor pool
- [Voltest](../kibo/Voltest.md) — shiny factor pool
- [Waokey](../kibo/Waokey.md) — shiny factor pool
- [Windel](../kibo/Windel.md) — shiny factor pool
- [Windy](../kibo/Windy.md) — shiny factor pool
- [Wingriff](../kibo/Wingriff.md) — shiny factor pool
- [Woodel](../kibo/Woodel.md) — shiny factor pool
- [Woody](../kibo/Woody.md) — shiny factor pool
- [Wrathmask](../kibo/Wrathmask.md) — shiny factor pool
- [Yellow Albi](../kibo/Yellow_Albi.md) — shiny factor pool
- [Yellowda](../kibo/Yellowda.md) — shiny factor pool
- [Ysgar](../kibo/Ysgar.md) — shiny factor pool
