# Unorthodox

[← factors](README.md)

JP 奇想天外 · id `533810` · rarity 6 · type Special Effects

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 0 of 19200 (0.00%), pool 1002: weight 0 of 19900 (0.00%)

## Unorthodox

id `533810` · JP 奇想天外 · internal 突发奇想

Increases this Kibo's ATK by 11%. After using a Kibo Special Skill, has a 100% chance to immediately reset the Kibo Skill cooldown.

> Increases this Kibo's ATK by 11%. After using a Kibo Special Skill, has a 100% chance to immediately reset the Kibo Skill cooldown.

**Stat bonus**

- **PER_ATK +11%** (攻击_百分比) — `skillsub_attrup` `1001#1100`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): After casting a special skill, 3% chance to immediately reset the Kibo skill cooldown*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → always passes (Z = 0)
  - then applies element `533810002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `533810001` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Factor effect - character ultimate - remaining cooldown % - X — Flash*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | -100% |

  <details><summary>raw data</summary>

  element `533810002` (ConfigTSpElementParams) · maxCount -1, combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  Lv1: valueParam `1#-10000\|2#0`

  </details>

## Kibo that list it

- [Airo](../kibo/Airo.md) — shiny factor pool
- [Autamit](../kibo/Autamit.md) — shiny factor pool
- [Azaley](../kibo/Azaley.md) — shiny factor pool
- [Ballmou](../kibo/Ballmou.md) — shiny factor pool
- [Batty](../kibo/Batty.md) — shiny factor pool
- [Birdling](../kibo/Birdling.md) — shiny factor pool
- [Birdling](../kibo/Birdling_500297.md) — shiny factor pool
- [Bomark](../kibo/Bomark.md) — shiny factor pool
- [Breios](../kibo/Breios.md) — shiny factor pool
- [Cabbird](../kibo/Cabbird.md) — shiny factor pool
- [Cabbird](../kibo/Cabbird_500298.md) — shiny factor pool
- [Chiko](../kibo/Chiko.md) — shiny factor pool
- [Clodime](../kibo/Clodime.md) — shiny factor pool
- [Drablaze](../kibo/Drablaze.md) — shiny factor pool
- [Draforg](../kibo/Draforg.md) — shiny factor pool
- [Draphy](../kibo/Draphy.md) — shiny factor pool
- [Dur](../kibo/Dur.md) — shiny factor pool
- [Electrily](../kibo/Electrily.md) — shiny factor pool
- [Electrocutter](../kibo/Electrocutter.md) — shiny factor pool
- [Fearclaw](../kibo/Fearclaw.md) — shiny factor pool
- [Fiar](../kibo/Fiar.md) — shiny factor pool
- [Flaimo](../kibo/Flaimo.md) — shiny factor pool
- [Flamme](../kibo/Flamme.md) — shiny factor pool
- [Flammy](../kibo/Flammy.md) — shiny factor pool
- [Flufous](../kibo/Flufous.md) — shiny factor pool
- [Flyly](../kibo/Flyly.md) — shiny factor pool
- [Foley](../kibo/Foley.md) — shiny factor pool
- [Frau](../kibo/Frau.md) — shiny factor pool
- [Frozest](../kibo/Frozest.md) — shiny factor pool
- [Galtigar](../kibo/Galtigar.md) — shiny factor pool
- [Giganshaula](../kibo/Giganshaula.md) — shiny factor pool
- [Graintarg](../kibo/Graintarg.md) — shiny factor pool
- [Grainy](../kibo/Grainy.md) — shiny factor pool
- [Great Wolf Ur](../kibo/Great_Wolf_Ur.md) — shiny factor pool
- [Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) — shiny factor pool
- [Grenard](../kibo/Grenard.md) — shiny factor pool
- [Griffa](../kibo/Griffa.md) — shiny factor pool
- [Griffon](../kibo/Griffon.md) — shiny factor pool
- [Grinmask](../kibo/Grinmask.md) — shiny factor pool
- [Gurumonk](../kibo/Gurumonk.md) — shiny factor pool
- [Halcy](../kibo/Halcy.md) — shiny factor pool
- [Halu](../kibo/Halu.md) — shiny factor pool
- [Harcha](../kibo/Harcha.md) — shiny factor pool
- [Homey](../kibo/Homey.md) — shiny factor pool
- [Homiro](../kibo/Homiro.md) — shiny factor pool
- [Icel](../kibo/Icel.md) — shiny factor pool
- [Icy](../kibo/Icy.md) — shiny factor pool
- [Igneep](../kibo/Igneep.md) — shiny factor pool
- [Kirami](../kibo/Kirami.md) — shiny factor pool
- [Kuku](../kibo/Kuku.md) — shiny factor pool
- [Kukul](../kibo/Kukul.md) — shiny factor pool
- [Kukulk](../kibo/Kukulk.md) — shiny factor pool
- [Leoburn](../kibo/Leoburn.md) — shiny factor pool
- [Lepidelic](../kibo/Lepidelic.md) — shiny factor pool
- [Lindy](../kibo/Lindy.md) — shiny factor pool
- [Luporime](../kibo/Luporime.md) — shiny factor pool
- [Maefon](../kibo/Maefon.md) — shiny factor pool
- [Maelshark](../kibo/Maelshark.md) — shiny factor pool
- [Maewolf](../kibo/Maewolf.md) — shiny factor pool
- [Melareed](../kibo/Melareed.md) — shiny factor pool
- [Melomey](../kibo/Melomey.md) — shiny factor pool
- [Melppo](../kibo/Melppo.md) — shiny factor pool
- [Mephi](../kibo/Mephi.md) — shiny factor pool
- [Mohunga](../kibo/Mohunga.md) — shiny factor pool
- [Monya](../kibo/Monya.md) — shiny factor pool
- [Moomo](../kibo/Moomo.md) — shiny factor pool
- [Nightmit](../kibo/Nightmit.md) — shiny factor pool
- [Niybat](../kibo/Niybat.md) — shiny factor pool
- [Peachy](../kibo/Peachy.md) — shiny factor pool
- [Phantomfly](../kibo/Phantomfly.md) — shiny factor pool
- [Picarin](../kibo/Picarin.md) — shiny factor pool
- [Popoty](../kibo/Popoty.md) — shiny factor pool
- [Pyonru](../kibo/Pyonru.md) — shiny factor pool
- [Rageshark](../kibo/Rageshark.md) — shiny factor pool
- [Raikaumo](../kibo/Raikaumo.md) — shiny factor pool
- [Rainel](../kibo/Rainel.md) — shiny factor pool
- [Rainy](../kibo/Rainy.md) — shiny factor pool
- [Raithump](../kibo/Raithump.md) — shiny factor pool
- [Royle](../kibo/Royle.md) — shiny factor pool
- [Salamand](../kibo/Salamand.md) — shiny factor pool
- [Scareclaw](../kibo/Scareclaw.md) — shiny factor pool
- [Scarleck](../kibo/Scarleck.md) — shiny factor pool
- [Schnelf](../kibo/Schnelf.md) — shiny factor pool
- [Seresha](../kibo/Seresha.md) — shiny factor pool
- [Shadiva](../kibo/Shadiva.md) — shiny factor pool
- [Speekle](../kibo/Speekle.md) — shiny factor pool
- [Staray](../kibo/Staray.md) — shiny factor pool
- [Starmy](../kibo/Starmy.md) — shiny factor pool
- [Sugarcheep](../kibo/Sugarcheep.md) — shiny factor pool
- [Sweega](../kibo/Sweega.md) — shiny factor pool
- [Tana](../kibo/Tana.md) — shiny factor pool
- [Taurick](../kibo/Taurick.md) — shiny factor pool
- [Teaga](../kibo/Teaga.md) — shiny factor pool
- [Thundel](../kibo/Thundel.md) — shiny factor pool
- [Thundy](../kibo/Thundy.md) — shiny factor pool
- [Tidalest](../kibo/Tidalest.md) — shiny factor pool
- [Trimanda](../kibo/Trimanda.md) — shiny factor pool
- [Tsulief](../kibo/Tsulief.md) — shiny factor pool
- [Tsumo](../kibo/Tsumo.md) — shiny factor pool
- [Tsurnefi](../kibo/Tsurnefi.md) — shiny factor pool
- [Tweech](../kibo/Tweech.md) — shiny factor pool
- [Udda](../kibo/Udda.md) — shiny factor pool
- [Ur](../kibo/Ur.md) — shiny factor pool
- [Ur](../kibo/Ur_501017.md) — shiny factor pool
- [Velvet](../kibo/Velvet.md) — shiny factor pool
- [Vespervamp](../kibo/Vespervamp.md) — shiny factor pool
- [Vindest](../kibo/Vindest.md) — shiny factor pool
- [Voltest](../kibo/Voltest.md) — shiny factor pool
- [Waokey](../kibo/Waokey.md) — shiny factor pool
- [Whoappo](../kibo/Whoappo.md) — shiny factor pool
- [Wingriff](../kibo/Wingriff.md) — shiny factor pool
- [Woodel](../kibo/Woodel.md) — shiny factor pool
- [Woody](../kibo/Woody.md) — shiny factor pool
- [Wrathmask](../kibo/Wrathmask.md) — shiny factor pool
- [Ysgar](../kibo/Ysgar.md) — shiny factor pool
