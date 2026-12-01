# Azur Promilia Kibo database

- [Traits](traits/README.md) · [Factors](factors/README.md) · [Kibo Arena](arena/README.md)

## How to read the effects

Each skill lists its **effects** as the game's battle config defines them.

- **Effect line**: what it changes. *flat +* adds a fixed amount, *+%* adds a percentage, *set to* forces a
  value (the developers' own descriptions: 额外值增加 / 百分比提升 / 强制赋值).
- **re-apply**: what happens when the same effect lands again: *overwrite* (覆盖), *stack* (叠加),
  *coexist* (共存), *mutually exclusive* (互斥), *block* (阻挡).
- **duration**: how long it lasts. *none* = the effect type has no duration (e.g. one hit of damage).
  *-1 (as stored)* = the raw value -1, meaning not confirmed.
- **amount**: the game's formula with that skill level's numbers filled in.
- **Stats in formulas** are written *word Stat[n] of unit*, e.g. `base Max HP[4] of source`. The number
  is the game's own index for which value of the stat the formula reads:

  | index | shown as | value the game reads |
  |---|---|---|
  | [0] | current | the unit's current (final) stat |
  | [1] | external base | the external base value |
  | [2] | external flat | the external flat bonus |
  | [3] | external % | the external % bonus |
  | [4] | base | the base stat |
  | [5] | in-battle flat change | flat changes applied during battle |
  | [6] | in-battle % change | % changes applied during battle |

- **self / target / source** are the game's names for the units a formula reads from. For an ally buff
  cast by a Kibo, *source* is that Kibo (Trango's buff reads its own base Max HP through *source*).
- **Developer note (machine-translated)**: the developers' internal Chinese note, machine-translated. It
  can be out of date; the numbers in the tables come from the config, not from the note.
- **Where it spawns / spawns in**: maps (the game's `world_city` names) with spawn or encounter points
  for the Kibo in the map data, most first. Some only appear during story steps or events. Kibo without spawn
  points (egg-only, event, boss variants) have no list.
- **raw data** (collapsed): the original formula, `valueParam` and internal fields, as stored.

## Kibo

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Kibo | JP | id | element | tier | role | evolves into | |
|---|---|---|---|---|---|---|---|---|
| <img src="img/kibo/500264.png" width="160" alt=""> | [Abby](kibo/Abby.md) | アビィ | `500264` | Water Attribute, Wood Attribute | 0 |  |  |  | [arena](arena/Abby.md) |
| <img src="img/kibo/500066.png" width="160" alt=""> | [Airay](kibo/Airay.md) | ピョンルー | `500066` | Water Attribute | 4 | Attack | Sprout Valley, Fleece City, map 942, … | [Flyly](kibo/Flyly.md) Lv30 | [arena](arena/Airay.md) |
| <img src="img/kibo/500040.png" width="160" alt=""> | [Airo](kibo/Airo.md) | アイロ | `500040` | Earth | 5 | Attack | Sprout Valley, Fleece City, Charlulu Village, … | [Trimanda](kibo/Trimanda.md) Lv40 | [arena](arena/Airo.md) |
| <img src="img/kibo/500084.png" width="160" alt=""> | [Almaro](kibo/Almaro.md) | アルマロ | `500084` | Fire Attribute, Earth | 4 | Support | Sprout Valley, Charlulu Village, map 643, … | [Magmalos](kibo/Magmalos.md) Lv60 | [arena](arena/Almaro.md) |
| <img src="img/kibo/500364.png" width="160" alt=""> | [Amalteia](kibo/Amalteia.md) | アマルテイア | `500364` | Water Attribute, Light | 8 | Support | Fleece City, map 6855, map 6867, … |  | [arena](arena/Amalteia.md) |
| <img src="img/kibo/500470.png" width="160" alt=""> | [Autamit](kibo/Autamit.md) | オータミット | `500470` | Earth | 4 | Attack | Fleece City, Rockwall Shield Lv. 5, map 6359, … |  | [arena](arena/Autamit.md) |
| | [Autamit](kibo/Autamit_500562.md) | オータミット | `500562` | Earth | 0 | Attack | Fleece City |  | [arena](arena/Autamit_500562.md) |
| <img src="img/kibo/500490.png" width="160" alt=""> | [Azaley](kibo/Azaley.md) | アザレイ | `500490` | Lightning | 5 | Attack |  |  | [arena](arena/Azaley.md) |
| <img src="img/kibo/500026.png" width="160" alt=""> | [Azudran](kibo/Azudran.md) | アズドラーン | `500026` | Water Attribute, Wood Attribute | 6 | Burst | "Deeper in the Forest", map 901, map 933 |  | [arena](arena/Azudran.md) |
| <img src="img/kibo/500248.png" width="160" alt=""> | [Ballmou](kibo/Ballmou.md) | ボールモウ | `500248` | Lightning | 4 | Attack | Fleece City, Sprout Valley | [Flufous](kibo/Flufous.md) Lv60 | [arena](arena/Ballmou.md) |
| <img src="img/kibo/500573.png" width="160" alt=""> | [Batty](kibo/Batty.md) | バッティ | `500573` | Dark, Wind | 5 | Attack | Sprout Valley, map 6566 | [Niybat](kibo/Niybat.md) Lv30 | [arena](arena/Batty.md) |
| <img src="img/kibo/500261.png" width="160" alt=""> | [Beaver](kibo/Beaver.md) | ビリバー | `500261` | Water Attribute | 5 | Burst | Charlulu Village, Sprout Valley | [Waver](kibo/Waver.md) Lv40 | [arena](arena/Beaver.md) |
| <img src="img/kibo/500538.png" width="160" alt=""> | [Berserk Cabbird](kibo/Berserk_Cabbird.md) | 狂化キャバード | `500538` | Dark | 0 |  |  |  | [arena](arena/Berserk_Cabbird.md) |
| <img src="img/kibo/500750.png" width="160" alt=""> | [Big Chalky & Inky](kibo/Big_Chalky__Inky.md) | 大白大黒 | `500750` | Dark | 4 | Support |  |  | [arena](arena/Big_Chalky__Inky.md) |
| <img src="img/kibo/500023.png" width="160" alt=""> | [Birdling](kibo/Birdling.md) | キャベッコ | `500023` | Wood Attribute | 3 | Attack | Charlulu Village, Sprout Valley, Charlulu Village Mirror, … | [Cabbird](kibo/Cabbird.md) Lv40 | [arena](arena/Birdling.md) |
| <img src="img/kibo/500297.png" width="160" alt=""> | [Birdling](kibo/Birdling_500297.md) | キャベッコ | `500297` | Wood Attribute | 3 | Attack |  | [Cabbird](kibo/Cabbird_500298.md) Lv30 | [arena](arena/Birdling_500297.md) |
| <img src="img/kibo/500186.png" width="160" alt=""> | [Bluda](kibo/Bluda.md) | ブルーダ | `500186` | Water Attribute | 5 | Burst | Fleece City, map 942, Rockwall Shield Lv. 4, … | [Blue Signa](kibo/Blue_Signa.md) Lv60 | [arena](arena/Bluda.md) |
| <img src="img/kibo/500187.png" width="160" alt=""> | [Blue Signa](kibo/Blue_Signa.md) | ブルーシィグナ | `500187` | Water Attribute | 5 | Burst | Fleece City, map 901, map 933, … |  | [arena](arena/Blue_Signa.md) |
| <img src="img/kibo/500025.png" width="160" alt=""> | [Boaraga](kibo/Boaraga.md) | ボアラーガ | `500025` | Lightning, Earth | 5 | Support | Sprout Valley, "Deeper in the Forest", Sprout Valley - Medium, … | [King Raga](kibo/King_Raga.md) Lv60 | [arena](arena/Boaraga.md) |
| <img src="img/kibo/500039.png" width="160" alt=""> | [Breios](kibo/Breios.md) | ブレイオス | `500039` | Fire Attribute | 4 | Attack | Sprout Valley, map 901, map 933, … |  | [arena](arena/Breios.md) |
| | [Broken-Fang King-Raga](kibo/Broken-Fang_King-Raga.md) | 断牙キングラーガ | `500613` | Lightning, Earth | 0 |  |  |  | [arena](arena/Broken-Fang_King-Raga.md) |
| <img src="img/kibo/500137.png" width="160" alt=""> | [Bromol](kibo/Bromol.md) | ブローモル | `500137` | Earth | 4 | Burst | Sprout Valley, Evergreen Ward Lv. 4, Rockwall Shield Lv. 3, … |  | [arena](arena/Bromol.md) |
| <img src="img/kibo/500135.png" width="160" alt=""> | [Bron](kibo/Bron.md) | ブロン | `500135` | Earth | 4 | Burst | Sprout Valley, Evergreen Ward Lv. 4, Rockwall Shield Lv. 3, … | [Bromol](kibo/Bromol.md) Lv60 | [arena](arena/Bron.md) |
| <img src="img/kibo/500208.png" width="160" alt=""> | [Browdy](kibo/Browdy.md) | ブラウディ | `500208` | Wood Attribute | 4 | Support | Fleece City, Sprout Valley, Delivery Dash Dungeon 1-1, … | [Foundy](kibo/Foundy.md) Lv60 | [arena](arena/Browdy.md) |
| <img src="img/kibo/500649.png" width="160" alt=""> | [Bulwark Knight](kibo/Bulwark_Knight.md) | 審問の堅壁騎士 | `500649` | Light | 0 |  |  |  | [arena](arena/Bulwark_Knight.md) |
| <img src="img/kibo/500091.png" width="160" alt=""> | [Bunbun](kibo/Bunbun.md) | ブルル | `500091` | Lightning, Earth | 5 | Support | Charlulu Village, Sprout Valley, Charlulu Village Mirror, … |  | [arena](arena/Bunbun.md) |
| <img src="img/kibo/500024.png" width="160" alt=""> | [Cabbird](kibo/Cabbird.md) | キャバード | `500024` | Wood Attribute | 3 | Attack | Sprout Valley, Fleece City, Charlulu Village, … |  | [arena](arena/Cabbird.md) |
| <img src="img/kibo/500298.png" width="160" alt=""> | [Cabbird](kibo/Cabbird_500298.md) | キャバード | `500298` | Wood Attribute | 3 | Attack |  |  | [arena](arena/Cabbird_500298.md) |
| <img src="img/kibo/500035.png" width="160" alt=""> | [Camereus](kibo/Camereus.md) | カメレウス | `500035` | Wood Attribute | 2 | Support | Sprout Valley, map 610, Sprout Valley - Medium, … |  | [arena](arena/Camereus.md) |
| <img src="img/kibo/500179.png" width="160" alt=""> | [Cheeky](kibo/Cheeky.md) | チーキィ | `500179` | Dark | 4 | Support | map 942, Fleece City, Lampblack Mine: Upper, … | [Titterbat](kibo/Titterbat.md) Lv40 | [arena](arena/Cheeky.md) |
| <img src="img/kibo/500181.png" width="160" alt=""> | [Cheshabat](kibo/Cheshabat.md) | チェシャバット | `500181` | Dark | 4 | Support | Sprout Valley, Fleece City, map 901, … |  | [arena](arena/Cheshabat.md) |
| <img src="img/kibo/500254.png" width="160" alt=""> | [Chiko](kibo/Chiko.md) | チーコ | `500254` | Ice | 5 | Attack | Fleece City, map 6578, map 6864 | [Teaga](kibo/Teaga.md) Lv40 | [arena](arena/Chiko.md) |
| <img src="img/kibo/500812.png" width="160" alt=""> | [Chofuko](kibo/Chofuko.md) | チョフコ | `500812` | Fire Attribute, Earth | 5 | Burst | Fleece City, map 6572, map 6587, … | [Fireraga](kibo/Fireraga.md) Lv40 | [arena](arena/Chofuko.md) |
| <img src="img/kibo/500057.png" width="160" alt=""> | [Chonoko](kibo/Chonoko.md) | チョノコ | `500057` | Lightning, Earth | 5 | Support | Sprout Valley, Charlulu Village, Sprout Valley - Medium, … | [Boaraga](kibo/Boaraga.md) Lv40 | [arena](arena/Chonoko.md) |
| <img src="img/kibo/500399.png" width="160" alt=""> | [Clodime](kibo/Clodime.md) | クロディーメ | `500399` | Water Attribute | 5 | Healing | Fleece City, map 940, map 6223, … |  | [arena](arena/Clodime.md) |
| <img src="img/kibo/500715.png" width="160" alt=""> | [Cobaltag](kibo/Cobaltag.md) | コボルターグ | `500715` | Ice, Earth | 4 | Support | Fleece City, Bittercold Wall Lv. 5, map 62008, … |  | [arena](arena/Cobaltag.md) |
| <img src="img/kibo/500140.png" width="160" alt=""> | [Crimzol](kibo/Crimzol.md) | クリムゾル | `500140` | Fire Attribute, Earth | 4 | Support | map 901, map 933, map 6217, … |  | [arena](arena/Crimzol.md) |
| <img src="img/kibo/500063.png" width="160" alt=""> | [Dalcs](kibo/Dalcs.md) | ダルク | `500063` | Dark | 0 |  | Sprout Valley, map 841, Fleece City, … |  | |
| <img src="img/kibo/500551.png" width="160" alt=""> | [DARC Commander](kibo/DARC_Commander.md) | ダルクコマンド | `500551` | Dark | 0 |  |  |  | [arena](arena/DARC_Commander.md) |
| <img src="img/kibo/500550.png" width="160" alt=""> | [DARC Knight](kibo/DARC_Knight.md) | ダルクナイト | `500550` | Dark | 0 |  |  |  | [arena](arena/DARC_Knight.md) |
| <img src="img/kibo/500062.png" width="160" alt=""> | [Deegarm](kibo/Deegarm.md) | ディーガルム | `500062` | Dark | 0 |  |  |  | [arena](arena/Deegarm.md) |
| | [Didi](kibo/Didi.md) | ディディ | `500182` | Earth | 0 | Burst | Charlulu Village, Charlulu Village Mirror, map 6209 |  | |
| <img src="img/kibo/500313.png" width="160" alt=""> | [Downybrinny](kibo/Downybrinny.md) | モフリーネ | `500313` | Light, Fire Attribute | 9 | Support | Fleece City, map 901, map 933, … |  | [arena](arena/Downybrinny.md) |
| <img src="img/kibo/500766.png" width="160" alt=""> | [Drablaze](kibo/Drablaze.md) | ドラグブレイズ | `500766` | Fire Attribute | 6 | Attack | map 901, map 933 |  | [arena](arena/Drablaze.md) |
| <img src="img/kibo/500765.png" width="160" alt=""> | [Draforg](kibo/Draforg.md) | ドラフォルグ | `500765` | Fire Attribute | 6 | Attack |  | [Drablaze](kibo/Drablaze.md) Lv60 | [arena](arena/Draforg.md) |
| <img src="img/kibo/500764.png" width="160" alt=""> | [Draphy](kibo/Draphy.md) | ドラフィ | `500764` | Fire Attribute | 6 | Attack |  | [Draforg](kibo/Draforg.md) Lv40 | [arena](arena/Draphy.md) |
| <img src="img/kibo/500611.png" width="160" alt=""> | [Dreambloom Nine-Tail](kibo/Dreambloom_Nine-Tail.md) | 夢華の九尾 | `500611` | Fire Attribute, Wind | 6 | Support | map 901, map 933 |  | [arena](arena/Dreambloom_Nine-Tail.md) |
| <img src="img/kibo/500095.png" width="160" alt=""> | [Drogeco](kibo/Drogeco.md) | ドロゲコ | `500095` | Dark | 3 | Support | Sprout Valley, Fleece City, TBD Lv. 3, … | [Folrog](kibo/Folrog.md) Lv40 | [arena](arena/Drogeco.md) |
| <img src="img/kibo/500132.png" width="160" alt=""> | [Dur](kibo/Dur.md) | ドゥル | `500132` | Earth | 1 | Attack | Sprout Valley, Charlulu Village, Charlulu Village Mirror, … |  | [arena](arena/Dur.md) |
| <img src="img/kibo/500069.png" width="160" alt=""> | [Electrily](kibo/Electrily.md) | エレキリー | `500069` | Lightning, Light | 6 | Attack | Fleece City | [Electrocutter](kibo/Electrocutter.md) Lv60 | [arena](arena/Electrily.md) |
| <img src="img/kibo/500070.png" width="160" alt=""> | [Electrocutter](kibo/Electrocutter.md) | エレキカッター | `500070` | Lightning, Light | 6 | Attack | Fleece City |  | [arena](arena/Electrocutter.md) |
| <img src="img/kibo/500552.png" width="160" alt=""> | [Evil Eye](kibo/Evil_Eye.md) | イビルアイ | `500552` | Dark | 0 |  |  |  | [arena](arena/Evil_Eye.md) |
| <img src="img/kibo/500554.png" width="160" alt=""> | [Evolutionary Order Defender](kibo/Evolutionary_Order_Defender.md) | 進化教団護教家 | `500554` | Dark | 0 |  | Sprout Valley, Fleece City |  | [arena](arena/Evolutionary_Order_Defender.md) |
| <img src="img/kibo/500555.png" width="160" alt=""> | [Evolutionary Order Missionary](kibo/Evolutionary_Order_Missionary.md) | 進化教団宣教師 | `500555` | Dark | 0 |  | Sprout Valley |  | [arena](arena/Evolutionary_Order_Missionary.md) |
| <img src="img/kibo/500553.png" width="160" alt=""> | [Evolutionary Order Priestess](kibo/Evolutionary_Order_Priestess.md) | 進化教団女祭司 | `500553` | Dark | 0 |  | Sprout Valley, Fleece City |  | [arena](arena/Evolutionary_Order_Priestess.md) |
| <img src="img/kibo/500636.png" width="160" alt=""> | [Ezio](kibo/Ezio.md) | エツィオ | `500636` | Fire Attribute, Earth | 0 |  |  |  | [arena](arena/Ezio.md) |
| <img src="img/kibo/500815.png" width="160" alt=""> | [Fearclaw](kibo/Fearclaw.md) | フィアーク | `500815` | Dark, Earth | 4 | Attack | Fleece City, map 6551, map 6557, … | [Nightmit](kibo/Nightmit.md) Lv60 | [arena](arena/Fearclaw.md) |
| <img src="img/kibo/500366.png" width="160" alt=""> | [Fiar](kibo/Fiar.md) | フィアール | `500366` | Light | 3 | Healing | Fleece City, Sprout Valley, TBD Lv. 4, … | [Speekle](kibo/Speekle.md) Lv60 | [arena](arena/Fiar.md) |
| <img src="img/kibo/500211.png" width="160" alt=""> | [Fidro](kibo/Fidro.md) | フィドロ | `500211` | Fire Attribute | 5 | Support | Sprout Valley, Blazing Ward Lv. 5, map 6844 | [Firock](kibo/Firock.md) Lv60 | [arena](arena/Fidro.md) |
| <img src="img/kibo/500005.png" width="160" alt=""> | [Fifi](kibo/Fifi.md) | フィフィ | `500005` | Fire Attribute | 1 | Support | Sprout Valley, map 1105 | [Firel](kibo/Firel.md) Lv20 | [arena](arena/Fifi.md) |
| <img src="img/kibo/500006.png" width="160" alt=""> | [Firel](kibo/Firel.md) | ファイエル | `500006` | Fire Attribute | 1 | Support | Sprout Valley, Fleece City, Charlulu Village, … | [Ignest](kibo/Ignest.md) Lv40 | [arena](arena/Firel.md) |
| <img src="img/kibo/500813.png" width="160" alt=""> | [Fireraga](kibo/Fireraga.md) | フィアラーガ | `500813` | Fire Attribute, Earth | 5 | Burst | Fleece City, map 6587, map 6557, … | [Flame Raga](kibo/Flame_Raga.md) Lv60 | [arena](arena/Fireraga.md) |
| <img src="img/kibo/500212.png" width="160" alt=""> | [Firock](kibo/Firock.md) | フィーロック | `500212` | Fire Attribute | 5 | Support | Sprout Valley, map 901, map 933, … |  | [arena](arena/Firock.md) |
| <img src="img/kibo/500245.png" width="160" alt=""> | [Flaimo](kibo/Flaimo.md) | フレイモ | `500245` | Fire Attribute | 5 | Attack |  | [Taurick](kibo/Taurick.md) Lv60 | [arena](arena/Flaimo.md) |
| <img src="img/kibo/500814.png" width="160" alt=""> | [Flame Raga](kibo/Flame_Raga.md) | フレイムラーガ | `500814` | Fire Attribute, Earth | 5 | Burst | Fleece City, map 6538, map 6574, … |  | [arena](arena/Flame_Raga.md) |
| <img src="img/kibo/500037.png" width="160" alt=""> | [Flamme](kibo/Flamme.md) | フラーメ | `500037` | Fire Attribute | 4 | Attack | Sprout Valley, Sprout Valley - Low, Charlulu Village, … | [Igneep](kibo/Igneep.md) Lv30 | [arena](arena/Flamme.md) |
| <img src="img/kibo/500747.png" width="160" alt=""> | [Flammy](kibo/Flammy.md) | フラミー | `500747` | Fire Attribute | 3 | Attack | Sprout Valley, Fleece City, Charlulu Village Mirror, … |  | [arena](arena/Flammy.md) |
| <img src="img/kibo/500244.png" width="160" alt=""> | [Flamoo](kibo/Flamoo.md) | モーモ | `500244` | Fire Attribute | 5 | Attack | Sprout Valley, Charlulu Village | [Flaimo](kibo/Flaimo.md) Lv40 | [arena](arena/Flamoo.md) |
| <img src="img/kibo/500259.png" width="160" alt=""> | [Flattail](kibo/Flattail.md) | フラテール | `500259` | Wood Attribute | 5 | Support |  | [Kronek](kibo/Kronek.md) Lv60 | [arena](arena/Flattail.md) |
| <img src="img/kibo/500249.png" width="160" alt=""> | [Flufous](kibo/Flufous.md) | フルーフォウス | `500249` | Lightning | 4 | Attack | Fleece City |  | [arena](arena/Flufous.md) |
| <img src="img/kibo/500067.png" width="160" alt=""> | [Flyly](kibo/Flyly.md) | フライリー | `500067` | Water Attribute | 4 | Attack | Sprout Valley, Charlulu Village, Fleece City, … | [Staray](kibo/Staray.md) Lv60 | [arena](arena/Flyly.md) |
| <img src="img/kibo/500518.png" width="160" alt=""> | [Foley](kibo/Foley.md) | フォーリー | `500518` | Wood Attribute | 5 | Attack | Fleece City, Evergreen Ward Lv. 5, map 6821, … |  | [arena](arena/Foley.md) |
| <img src="img/kibo/500096.png" width="160" alt=""> | [Folrog](kibo/Folrog.md) | フォローグ | `500096` | Dark | 3 | Support | Sprout Valley, Lampblack Mine: Upper, map 901, … |  | [arena](arena/Folrog.md) |
| <img src="img/kibo/500209.png" width="160" alt=""> | [Foundy](kibo/Foundy.md) | ファウンディ | `500209` | Wood Attribute | 4 | Support | Fleece City, Sprout Valley, map 901, … |  | [arena](arena/Foundy.md) |
| <img src="img/kibo/500247.png" width="160" alt=""> | [Frau](kibo/Frau.md) | フラウ | `500247` | Lightning | 4 | Attack | Fleece City | [Ballmou](kibo/Ballmou.md) Lv40 | [arena](arena/Frau.md) |
| <img src="img/kibo/500370.png" width="160" alt=""> | [Frogremi](kibo/Frogremi.md) | フログレーミ | `500370` | Wind, Lightning | 4 | Support | Fleece City, map 901, map 933, … |  | [arena](arena/Frogremi.md) |
| <img src="img/kibo/500369.png" width="160" alt=""> | [Frogure](kibo/Frogure.md) | フログーレ | `500369` | Wind, Lightning | 4 | Support | Fleece City, Sprout Valley, map 6587, … | [Frogremi](kibo/Frogremi.md) Lv60 | [arena](arena/Frogure.md) |
| <img src="img/kibo/500116.png" width="160" alt=""> | [Frozest](kibo/Frozest.md) | フローゼスト | `500116` | Ice | 1 | Attack | Sprout Valley - Medium, map 6812, map 6830, … |  | [arena](arena/Frozest.md) |
| <img src="img/kibo/500124.png" width="160" alt=""> | [Fulief](kibo/Fulief.md) | フリィフ | `500124` | Wind | 2 | Support | Sprout Valley, Fleece City, Skyward Ward Lv. 2, … | [Furnefi](kibo/Furnefi.md) Lv60 | [arena](arena/Fulief.md) |
| <img src="img/kibo/500123.png" width="160" alt=""> | [Fumo](kibo/Fumo.md) | フーモ | `500123` | Wind | 2 | Support | Sprout Valley, Fleece City | [Fulief](kibo/Fulief.md) Lv30 | [arena](arena/Fumo.md) |
| <img src="img/kibo/500125.png" width="160" alt=""> | [Furnefi](kibo/Furnefi.md) | フルネフィ | `500125` | Wind | 2 | Support | map 901, map 933, Fleece City, … |  | [arena](arena/Furnefi.md) |
| <img src="img/kibo/500133.png" width="160" alt=""> | [Gadori](kibo/Gadori.md) | ガドリ | `500133` | Earth | 3 | Support | Sprout Valley, map 942, map 6300, … | [Gayak](kibo/Gayak.md) Lv20 | [arena](arena/Gadori.md) |
| <img src="img/kibo/500256.png" width="160" alt=""> | [Galtigar](kibo/Galtigar.md) | ガルティガー | `500256` | Ice | 5 | Attack | Fleece City, map 901, map 933, … |  | [arena](arena/Galtigar.md) |
| <img src="img/kibo/500897.png" width="160" alt=""> | [Garlicbird](kibo/Garlicbird.md) | 蒜鳥 | `500897` | Wood Attribute | 3 | Burst | Sprout Valley, Fleece City |  | [arena](arena/Garlicbird.md) |
| <img src="img/kibo/500896.png" width="160" alt=""> | [Garlicfluff](kibo/Garlicfluff.md) | 蒜絨 | `500896` | Wood Attribute | 3 | Burst | Sprout Valley, Fleece City | [Garlicbird](kibo/Garlicbird.md) Lv60 | [arena](arena/Garlicfluff.md) |
| <img src="img/kibo/500134.png" width="160" alt=""> | [Gayak](kibo/Gayak.md) | ガヤック | `500134` | Earth | 3 | Support | Sprout Valley, Sprout Valley - Medium, Charlulu Village, … |  | [arena](arena/Gayak.md) |
| <img src="img/kibo/500042.png" width="160" alt=""> | [Giganshaula](kibo/Giganshaula.md) | ギガンシャウラ | `500042` | Earth | 6 | Attack | Sprout Valley, map 901, map 919, … |  | [arena](arena/Giganshaula.md) |
| <img src="img/kibo/500083.png" width="160" alt=""> | [Grago](kibo/Grago.md) | グラゴ | `500083` | Fire Attribute, Earth | 4 | Support | Sprout Valley, Fleece City, Lampblack Mine: Upper, … | [Almaro](kibo/Almaro.md) Lv30 | [arena](arena/Grago.md) |
| <img src="img/kibo/500421.png" width="160" alt=""> | [Graintarg](kibo/Graintarg.md) | グレイターグ | `500421` | Wood Attribute, Earth | 5 | Healing | Fleece City, map 6308, map 901, … |  | [arena](arena/Graintarg.md) |
| <img src="img/kibo/500419.png" width="160" alt=""> | [Grainy](kibo/Grainy.md) | グレイニー | `500419` | Wood Attribute, Earth | 5 | Healing | Fleece City, map 6587 | [Grenard](kibo/Grenard.md) Lv40 | [arena](arena/Grainy.md) |
| <img src="img/kibo/500053.png" width="160" alt=""> | [Granzalos](kibo/Granzalos.md) | グランザロス | `500053` | Earth | 4 | Support | Sprout Valley, Fleece City, Lampblack Mine: Upper, … |  | [arena](arena/Granzalos.md) |
| <img src="img/kibo/500356.png" width="160" alt=""> | [Great Wolf Ur](kibo/Great_Wolf_Ur.md) | 大狼ウル | `500356` | Ice | 5 | Attack |  |  | [arena](arena/Great_Wolf_Ur.md) |
| <img src="img/kibo/501018.png" width="160" alt=""> | [Great Wolf Ur](kibo/Great_Wolf_Ur_501018.md) | 大狼ウル | `501018` | Ice | 5 | Attack |  |  | [arena](arena/Great_Wolf_Ur_501018.md) |
| <img src="img/kibo/500420.png" width="160" alt=""> | [Grenard](kibo/Grenard.md) | グレナード | `500420` | Wood Attribute, Earth | 5 | Healing | Fleece City, map 6577, map 6587, … | [Graintarg](kibo/Graintarg.md) Lv60 | [arena](arena/Grenard.md) |
| <img src="img/kibo/500054.png" width="160" alt=""> | [Griffa](kibo/Griffa.md) | グリファ | `500054` | Wind, Light | 6 | Attack |  | [Griffon](kibo/Griffon.md) Lv40 | [arena](arena/Griffa.md) |
| <img src="img/kibo/500055.png" width="160" alt=""> | [Griffon](kibo/Griffon.md) | グリフォン | `500055` | Wind, Light | 6 | Attack |  | [Wingriff](kibo/Wingriff.md) Lv60 | [arena](arena/Griffon.md) |
| <img src="img/kibo/500319.png" width="160" alt=""> | [Grinmask](kibo/Grinmask.md) | 笑般若 | `500319` | Dark, Fire Attribute | 5 | Attack |  | [Wrathmask](kibo/Wrathmask.md) Lv40 | [arena](arena/Grinmask.md) |
| <img src="img/kibo/500131.png" width="160" alt=""> | [Gurumonk](kibo/Gurumonk.md) | グルマンク | `500131` | Lightning | 4 | Attack | map 901, map 933, Fleece City, … |  | [arena](arena/Gurumonk.md) |
| <img src="img/kibo/500213.png" width="160" alt=""> | [Gururu](kibo/Gururu.md) | グルル | `500213` | Dark | 1 | Support | Fleece City, Sprout Valley, Sprout Valley - Low, … |  | [arena](arena/Gururu.md) |
| <img src="img/kibo/500353.png" width="160" alt=""> | [Gusthawk](kibo/Gusthawk.md) | シュラーク | `500353` | Wind | 4 | Burst | Sprout Valley, map 6560, map 6568, … | [Skyhawk](kibo/Skyhawk.md) Lv60 | [arena](arena/Gusthawk.md) |
| <img src="img/kibo/500044.png" width="160" alt=""> | [Halcy](kibo/Halcy.md) | ハルシィ | `500044` | Wind, Light | 5 | Attack | Sprout Valley, map 644, Fleece City, … | [Lepidelic](kibo/Lepidelic.md) Lv45 | [arena](arena/Halcy.md) |
| <img src="img/kibo/500043.png" width="160" alt=""> | [Halu](kibo/Halu.md) | ハルウ | `500043` | Wind, Light | 5 | Attack | Sprout Valley, map 942 | [Halcy](kibo/Halcy.md) Lv30 | [arena](arena/Halu.md) |
| <img src="img/kibo/500120.png" width="160" alt=""> | [Harcha](kibo/Harcha.md) | ハーチャ | `500120` | Wind | 2 | Attack | Sprout Valley - Low, Sprout Valley, map 610, … |  | [arena](arena/Harcha.md) |
| <img src="img/kibo/500064.png" width="160" alt=""> | [Hawkle](kibo/Hawkle.md) | ホークル | `500064` | Wind | 4 | Burst | Sprout Valley, Charlulu Village Mirror, map 6209, … | [Gusthawk](kibo/Gusthawk.md) Lv30 | [arena](arena/Hawkle.md) |
| <img src="img/kibo/500468.png" width="160" alt=""> | [Heavylo](kibo/Heavylo.md) | ヘヴィーロ | `500468` | Earth | 4 | Burst | Fleece City, map 6328, map 942 |  | [arena](arena/Heavylo.md) |
| <img src="img/kibo/500544.png" width="160" alt=""> | [Heidi](kibo/Heidi.md) | ハイディ | `500544` | Wind, Light | 6 | Support |  |  | [arena](arena/Heidi.md) |
| <img src="img/kibo/500321.png" width="160" alt=""> | [Hellmask](kibo/Hellmask.md) | 獄鬼面 | `500321` | Dark, Fire Attribute | 5 | Burst | map 901, map 933 |  | [arena](arena/Hellmask.md) |
| <img src="img/kibo/500129.png" width="160" alt=""> | [Homey](kibo/Homey.md) | ホーミィ | `500129` | Lightning | 4 | Attack | Fleece City, map 942, Sprout Valley - Medium, … | [Waokey](kibo/Waokey.md) Lv40 | [arena](arena/Homey.md) |
| <img src="img/kibo/500606.png" width="160" alt=""> | [Homiro](kibo/Homiro.md) | ホーミーロウ | `500606` | Wind | 4 | Healing | Fleece City, map 6332, map 901, … |  | [arena](arena/Homiro.md) |
| <img src="img/kibo/500115.png" width="160" alt=""> | [Icel](kibo/Icel.md) | アイシエル | `500115` | Ice | 1 | Attack | Sprout Valley, Sprout Valley - Medium, Sprout Valley - Low, … | [Frozest](kibo/Frozest.md) Lv40 | [arena](arena/Icel.md) |
| <img src="img/kibo/500114.png" width="160" alt=""> | [Icy](kibo/Icy.md) | アイシィ | `500114` | Ice | 1 | Attack | Sprout Valley, Sprout Valley - Low, Sprout Valley - Medium, … | [Icel](kibo/Icel.md) Lv20 | [arena](arena/Icy.md) |
| <img src="img/kibo/500038.png" width="160" alt=""> | [Igneep](kibo/Igneep.md) | イグニープ | `500038` | Fire Attribute | 4 | Attack | Sprout Valley, Fleece City, map 610, … | [Breios](kibo/Breios.md) Lv60 | [arena](arena/Igneep.md) |
| <img src="img/kibo/500007.png" width="160" alt=""> | [Ignest](kibo/Ignest.md) | イグネスト | `500007` | Fire Attribute | 1 | Support | map 6836, Sprout Valley, map 6844, … |  | [arena](arena/Ignest.md) |
| <img src="img/kibo/500558.png" width="160" alt=""> | [Inkchalk Haunt](kibo/Inkchalk_Haunt.md) | 黒白無安 | `500558` | Dark | 4 | Support | Fleece City, Tutorial - Lan Xiangzi SR, map 901, … |  | [arena](arena/Inkchalk_Haunt.md) |
| <img src="img/kibo/500557.png" width="160" alt=""> | [Inky & Chalky](kibo/Inky__Chalky.md) | 小黒小白 | `500557` | Dark | 4 | Support | Fleece City | [Inkchalk Haunt](kibo/Inkchalk_Haunt.md) Lv60 | [arena](arena/Inky__Chalky.md) |
| <img src="img/kibo/500609.png" width="160" alt=""> | [Jadefox](kibo/Jadefox.md) | 青華の幼狐 | `500609` | Fire Attribute, Wind | 6 | Support |  | [Silkbloom Spiritfox](kibo/Silkbloom_Spiritfox.md) Lv40 | [arena](arena/Jadefox.md) |
| <img src="img/kibo/500871.png" width="160" alt=""> | [Jadeion](kibo/Jadeion.md) | ジェイディオン | `500871` | Ice | 8 | Support |  |  | [arena](arena/Jadeion.md) |
| <img src="img/kibo/500648.png" width="160" alt=""> | [Judgment Knight](kibo/Judgment_Knight.md) | 審問の聖裁騎士 | `500648` | Light | 0 |  |  |  | [arena](arena/Judgment_Knight.md) |
| <img src="img/kibo/500752.png" width="160" alt=""> | [Kaea](kibo/Kaea.md) | カエア | `500752` | Water Attribute | 5 | Support |  |  | [arena](arena/Kaea.md) |
| <img src="img/kibo/500754.png" width="160" alt=""> | [Kikugi](kibo/Kikugi.md) | キクギ | `500754` | Earth | 3 | Healing | Fleece City, Charlulu Village, Charlulu Village Mirror, … |  | [arena](arena/Kikugi.md) |
| <img src="img/kibo/500231.png" width="160" alt=""> | [King Raga](kibo/King_Raga.md) | キングラーガ | `500231` | Lightning, Earth | 5 | Support | Sprout Valley, Fleece City, map 610, … |  | [arena](arena/King_Raga.md) |
| <img src="img/kibo/500207.png" width="160" alt=""> | [Kinoka](kibo/Kinoka.md) | キノカ | `500207` | Wood Attribute | 4 | Support | Sprout Valley, Fleece City, map 901, … | [Browdy](kibo/Browdy.md) Lv40 | [arena](arena/Kinoka.md) |
| <img src="img/kibo/500117.png" width="160" alt=""> | [Kirami](kibo/Kirami.md) | キラミィ | `500117` | Light | 4 | Attack | Fleece City, map 6587, TBD Lv. 5, … | [Starmy](kibo/Starmy.md) Lv60 | [arena](arena/Kirami.md) |
| <img src="img/kibo/500537.png" width="160" alt=""> | [Krisha](kibo/Krisha.md) | セレーシャ | `500537` | Wood Attribute, Light | 8 | Healing | Fleece City, map 6220, map 6376, … |  | [arena](arena/Krisha.md) |
| <img src="img/kibo/500260.png" width="160" alt=""> | [Kronek](kibo/Kronek.md) | クローネック | `500260` | Wood Attribute | 5 | Support | map 901, map 933 |  | [arena](arena/Kronek.md) |
| <img src="img/kibo/500304.png" width="160" alt=""> | [Kuku](kibo/Kuku.md) | クック | `500304` | Wind, Water Attribute | 6 | Attack | Sprout Valley, map 942 | [Kukul](kibo/Kukul.md) Lv40 | [arena](arena/Kuku.md) |
| <img src="img/kibo/500305.png" width="160" alt=""> | [Kukul](kibo/Kukul.md) | クックル | `500305` | Wind, Water Attribute | 6 | Attack | Sprout Valley, map 6332, map 6360, … | [Kukulk](kibo/Kukulk.md) Lv60 | [arena](arena/Kukul.md) |
| <img src="img/kibo/500306.png" width="160" alt=""> | [Kukulk](kibo/Kukulk.md) | クックルク | `500306` | Wind, Water Attribute | 6 | Attack | Sprout Valley, map 901, map 933, … |  | [arena](arena/Kukulk.md) |
| | [Lan Xiangzi](kibo/Lan_Xiangzi.md) | 蘭香子 | `198003` | Dark, Ice | 0 |  |  |  | [arena](arena/Lan_Xiangzi.md) |
| <img src="img/kibo/500820.png" width="160" alt=""> | [Larappo](kibo/Larappo.md) | ララッポ | `500820` | Lightning | 3 | Support | Sprout Valley, map 901, map 933, … |  | [arena](arena/Larappo.md) |
| <img src="img/kibo/500819.png" width="160" alt=""> | [Larati](kibo/Larati.md) | ララティ | `500819` | Lightning | 3 | Support | Sprout Valley | [Larappo](kibo/Larappo.md) Lv60 | [arena](arena/Larati.md) |
| <img src="img/kibo/500111.png" width="160" alt=""> | [Lazaduna](kibo/Lazaduna.md) | ラザドゥーナ | `500111` | Water Attribute, Wood Attribute | 6 | Burst |  | [Azudran](kibo/Azudran.md) Lv70 | [arena](arena/Lazaduna.md) |
| <img src="img/kibo/500110.png" width="160" alt=""> | [Lazulin](kibo/Lazulin.md) | ラズリン | `500110` | Water Attribute, Wood Attribute | 6 | Burst | Fleece City | [Lazaduna](kibo/Lazaduna.md) Lv50 | [arena](arena/Lazulin.md) |
| <img src="img/kibo/500258.png" width="160" alt=""> | [Leafox](kibo/Leafox.md) | リーフォ | `500258` | Wood Attribute | 5 | Support | Sprout Valley, map 924 | [Flattail](kibo/Flattail.md) Lv40 | [arena](arena/Leafox.md) |
| <img src="img/kibo/500216.png" width="160" alt=""> | [Leoburn](kibo/Leoburn.md) | レオバーンド | `500216` | Fire Attribute | 5 | Attack | Fleece City, map 901, map 933, … |  | [arena](arena/Leoburn.md) |
| <img src="img/kibo/500045.png" width="160" alt=""> | [Lepidelic](kibo/Lepidelic.md) | ハルシヨン | `500045` | Wind, Light | 5 | Attack | Sprout Valley, map 901, map 933, … | [Phantomfly](kibo/Phantomfly.md) Lv60 | [arena](arena/Lepidelic.md) |
| <img src="img/kibo/500517.png" width="160" alt=""> | [Lindy](kibo/Lindy.md) | リンディ | `500517` | Wood Attribute | 5 | Attack | Fleece City, map 6584, Evergreen Ward Lv. 5, … | [Foley](kibo/Foley.md) Lv60 | [arena](arena/Lindy.md) |
| <img src="img/kibo/500022.png" width="160" alt=""> | [Luporime](kibo/Luporime.md) | フィンヴォルフ | `500022` | Ice | 4 | Attack | Sprout Valley, map 6227, map 809, … |  | [arena](arena/Luporime.md) |
| <img src="img/kibo/500600.png" width="160" alt=""> | [Maefon](kibo/Maefon.md) | メーフォン | `500600` | Earth | 4 | Attack | Fleece City, map 6557, map 6830, … | [Maewolf](kibo/Maewolf.md) Lv60 | [arena](arena/Maefon.md) |
| <img src="img/kibo/500295.png" width="160" alt=""> | [Maelshark](kibo/Maelshark.md) | メイルジャーク | `500295` | Water Attribute, Fire Attribute | 5 | Attack | Fleece City, map 901, map 933, … |  | [arena](arena/Maelshark.md) |
| <img src="img/kibo/500601.png" width="160" alt=""> | [Maewolf](kibo/Maewolf.md) | メーウルフ | `500601` | Earth | 4 | Attack | Fleece City, map 901, map 933, … |  | [arena](arena/Maewolf.md) |
| <img src="img/kibo/500858.png" width="160" alt=""> | [Magatsumaru](kibo/Magatsumaru.md) | 禍津丸 | `500858` | Dark, Fire Attribute | 0 |  |  |  | [arena](arena/Magatsumaru.md) |
| <img src="img/kibo/500085.png" width="160" alt=""> | [Magmalos](kibo/Magmalos.md) | マグマロス | `500085` | Fire Attribute, Earth | 4 | Support | Sprout Valley, map 901, map 933, … |  | [arena](arena/Magmalos.md) |
| <img src="img/kibo/500426.png" width="160" alt=""> | [Maze Gazer](kibo/Maze_Gazer.md) | メイズゲイザー | `500426` | Non-elemental | 0 |  |  |  | |
| <img src="img/kibo/500234.png" width="160" alt=""> | [Maze Keeper](kibo/Maze_Keeper.md) | メイズキーパー | `500234` | Non-elemental | 0 |  | map 6224, Fleece City |  | |
| <img src="img/kibo/500215.png" width="160" alt=""> | [Melareed](kibo/Melareed.md) | メラリード | `500215` | Fire Attribute | 5 | Attack | Fleece City, map 6319, map 6557, … | [Leoburn](kibo/Leoburn.md) Lv60 | [arena](arena/Melareed.md) |
| <img src="img/kibo/500093.png" width="160" alt=""> | [Melomey](kibo/Melomey.md) | メロウミー | `500093` | Light | 3 | Healing | Sprout Valley, Fleece City, Sprout Valley - Low, … |  | [arena](arena/Melomey.md) |
| <img src="img/kibo/500157.png" width="160" alt=""> | [Melppo](kibo/Melppo.md) | メルッポ | `500157` | Fire Attribute | 3 | Attack | Sprout Valley, Sprout Valley - Low, map 610, … | [Scarleck](kibo/Scarleck.md) Lv40 | [arena](arena/Melppo.md) |
| <img src="img/kibo/500602.png" width="160" alt=""> | [Mimic](kibo/Mimic.md) | ミミック | `500602` | Dark | 3 | Support |  |  | [arena](arena/Mimic.md) |
| <img src="img/kibo/500061.png" width="160" alt=""> | [Mistelf](kibo/Mistelf.md) | ミステルフ | `500061` | Dark | 0 |  | Sprout Valley, Fleece City |  | |
| <img src="img/kibo/500371.png" width="160" alt=""> | [Mokoon](kibo/Mokoon.md) | モーキュン | `500371` | Wind | 3 | Support | Fleece City, Fleece Lord's Manor |  | [arena](arena/Mokoon.md) |
| <img src="img/kibo/500214.png" width="160" alt=""> | [Monya](kibo/Monya.md) | モーニャ | `500214` | Fire Attribute | 5 | Attack | Fleece City, Azure Thunder Boon Lv. 4, Blazing Ward Lv. 3, … | [Melareed](kibo/Melareed.md) Lv40 | [arena](arena/Monya.md) |
| <img src="img/kibo/500263.png" width="160" alt=""> | [Mustiva](kibo/Mustiva.md) | マスティーバ | `500263` | Water Attribute | 5 | Burst | map 901, map 933 |  | [arena](arena/Mustiva.md) |
| <img src="img/kibo/500220.png" width="160" alt=""> | [Nebulion](kibo/Nebulion.md) | ネビュリオン | `500220` | Dark, Lightning | 9 | Support | Sprout Valley, map 901, map 933, … |  | [arena](arena/Nebulion.md) |
| <img src="img/kibo/500816.png" width="160" alt=""> | [Nightmit](kibo/Nightmit.md) | ニートミット | `500816` | Dark, Earth | 4 | Attack | Fleece City, map 6557, map 6359, … |  | [arena](arena/Nightmit.md) |
| <img src="img/kibo/500574.png" width="160" alt=""> | [Niybat](kibo/Niybat.md) | ニィバット | `500574` | Dark, Wind | 5 | Attack | Sprout Valley, map 6355, map 6559 | [Shadiva](kibo/Shadiva.md) Lv45 | [arena](arena/Niybat.md) |
| <img src="img/kibo/500368.png" width="160" alt=""> | [Notepole](kibo/Notepole.md) | ピアッド | `500368` | Wind, Lightning | 4 | Support | Sprout Valley, Fleece City, map 6587, … | [Frogure](kibo/Frogure.md) Lv40 | [arena](arena/Notepole.md) |
| <img src="img/kibo/500354.png" width="160" alt=""> | [Nyahoo](kibo/Nyahoo.md) | ニャアホ | `500354` | Dark | 4 | Burst | Fleece City, Sprout Valley, map 6557, … | [Owlnighter](kibo/Owlnighter.md) Lv30 | [arena](arena/Nyahoo.md) |
| <img src="img/kibo/500355.png" width="160" alt=""> | [Owlnighter](kibo/Owlnighter.md) | ニィトール | `500355` | Dark | 4 | Burst | Fleece City, map 901, map 933, … |  | [arena](arena/Owlnighter.md) |
| <img src="img/kibo/500296.png" width="160" alt=""> | [Pamora](kibo/Pamora.md) | パモーラ | `500296` | Lightning, Wind | 4 | Burst | Sprout Valley, Charlulu Village Mirror, map 6205, … |  | [arena](arena/Pamora.md) |
| <img src="img/kibo/500156.png" width="160" alt=""> | [Peachy](kibo/Peachy.md) | ピーチィ | `500156` | Fire Attribute | 3 | Attack | Sprout Valley, Sprout Valley - Low, Sprout Valley - Medium, … | [Melppo](kibo/Melppo.md) Lv20 | [arena](arena/Peachy.md) |
| | [Pegasus Nova](kibo/Pegasus_Nova.md) | ペガサスノヴァ | `500078` | Light | 5 | Support |  |  | |
| <img src="img/kibo/500818.png" width="160" alt=""> | [Pepperbird](kibo/Pepperbird.md) | カラバード | `500818` | Fire Attribute | 3 | Support | Fleece City, map 6309, map 6557, … |  | [arena](arena/Pepperbird.md) |
| <img src="img/kibo/500817.png" width="160" alt=""> | [Pepperling](kibo/Pepperling.md) | カラベッコ | `500817` | Fire Attribute | 3 | Support | Fleece City, map 6557, map 6551, … | [Pepperbird](kibo/Pepperbird.md) Lv60 | [arena](arena/Pepperling.md) |
| <img src="img/kibo/500185.png" width="160" alt=""> | [Phantomfly](kibo/Phantomfly.md) | モルフォーレ | `500185` | Wind, Light | 6 | Attack | Sprout Valley, map 996, map 610, … |  | [arena](arena/Phantomfly.md) |
| <img src="img/kibo/500365.png" width="160" alt=""> | [Picarin](kibo/Picarin.md) | ピカリン | `500365` | Light | 3 | Healing | Fleece City, Sprout Valley, "Deeper in the Forest" | [Fiar](kibo/Fiar.md) Lv30 | [arena](arena/Picarin.md) |
| <img src="img/kibo/500467.png" width="160" alt=""> | [Ponylo](kibo/Ponylo.md) | ポニーロ | `500467` | Earth | 4 | Burst | Fleece City, map 942, map 6328, … | [Heavylo](kibo/Heavylo.md) Lv60 | [arena](arena/Ponylo.md) |
| <img src="img/kibo/500357.png" width="160" alt=""> | [Popoty](kibo/Popoty.md) | ポポティ | `500357` | Wind, Wood Attribute | 4 | Healing | Fleece City, map 6557 | [Whoappo](kibo/Whoappo.md) Lv60 | [arena](arena/Popoty.md) |
| | [Pu-chan](kibo/Pu-chan.md) | ぷーちゃん | `500075` | Lightning, Earth | 0 |  | Sprout Valley, Delivery Dash Dungeon 1-1, Charlulu Village, … |  | |
| <img src="img/kibo/500293.png" width="160" alt=""> | [Puffershark](kibo/Puffershark.md) | ボマーク | `500293` | Water Attribute, Fire Attribute | 5 | Attack | Fleece City, map 923, map 942, … | [Rageshark](kibo/Rageshark.md) Lv40 | [arena](arena/Puffershark.md) |
| <img src="img/kibo/500168.png" width="160" alt=""> | [Radiva](kibo/Radiva.md) | ラディーバ | `500168` | Lightning | 5 | Support | map 901, map 933 |  | [arena](arena/Radiva.md) |
| <img src="img/kibo/500167.png" width="160" alt=""> | [Rafau](kibo/Rafau.md) | ラファウ | `500167` | Lightning | 5 | Support |  | [Radiva](kibo/Radiva.md) Lv40 | [arena](arena/Rafau.md) |
| <img src="img/kibo/500294.png" width="160" alt=""> | [Rageshark](kibo/Rageshark.md) | レイジャーク | `500294` | Water Attribute, Fire Attribute | 5 | Attack | Fleece City, map 6587, map 6328, … | [Maelshark](kibo/Maelshark.md) Lv60 | [arena](arena/Rageshark.md) |
| <img src="img/kibo/500082.png" width="160" alt=""> | [Raikaumo](kibo/Raikaumo.md) | ライカウモ | `500082` | Lightning, Earth | 5 | Attack | Sprout Valley, Fleece City, Fleece Lord's Manor, … |  | [arena](arena/Raikaumo.md) |
| <img src="img/kibo/500003.png" width="160" alt=""> | [Rainel](kibo/Rainel.md) | レインエル | `500003` | Water Attribute | 1 | Healing | Sprout Valley, Sprout Valley - Medium, Sprout Valley - Low, … | [Tidalest](kibo/Tidalest.md) Lv40 | [arena](arena/Rainel.md) |
| <img src="img/kibo/500002.png" width="160" alt=""> | [Rainy](kibo/Rainy.md) | レイニィ | `500002` | Water Attribute | 1 | Healing | Sprout Valley, Sprout Valley - Medium, Sprout Valley - Low, … | [Rainel](kibo/Rainel.md) Lv20 | [arena](arena/Rainy.md) |
| <img src="img/kibo/500576.png" width="160" alt=""> | [Raithump](kibo/Raithump.md) | ライドン | `500576` | Lightning, Earth | 5 | Attack | Fleece City, map 6587 | [Raikaumo](kibo/Raikaumo.md) Lv70 | [arena](arena/Raithump.md) |
| <img src="img/kibo/500486.png" width="160" alt=""> | [Red Scorpion Archer](kibo/Red_Scorpion_Archer.md) | 赤蠍針の射手 | `500486` | Non-elemental | 0 |  |  |  | [arena](arena/Red_Scorpion_Archer.md) |
| <img src="img/kibo/500637.png" width="160" alt=""> | [Red Scorpion Mage](kibo/Red_Scorpion_Mage.md) | 赤蠍眼の術士 | `500637` | Non-elemental | 0 |  |  |  | [arena](arena/Red_Scorpion_Mage.md) |
| <img src="img/kibo/500489.png" width="160" alt=""> | [Red Scorpion Raider](kibo/Red_Scorpion_Raider.md) | 赤蠍爪の略奪者 | `500489` | Non-elemental | 0 |  |  |  | [arena](arena/Red_Scorpion_Raider.md) |
| <img src="img/kibo/500488.png" width="160" alt=""> | [Red Scorpion Shell Warrior](kibo/Red_Scorpion_Shell_Warrior.md) | 赤蠍甲の闘士 | `500488` | Non-elemental | 0 |  |  |  | [arena](arena/Red_Scorpion_Shell_Warrior.md) |
| <img src="img/kibo/500487.png" width="160" alt=""> | [Red Scorpion Thug](kibo/Red_Scorpion_Thug.md) | 赤蠍螯の暴徒 | `500487` | Non-elemental | 0 |  |  |  | [arena](arena/Red_Scorpion_Thug.md) |
| <img src="img/kibo/500164.png" width="160" alt=""> | [Reemo](kibo/Reemo.md) | リーモ | `500164` | Lightning | 2 | Support | Sprout Valley | [Rulief](kibo/Rulief.md) Lv20 | [arena](arena/Reemo.md) |
| <img src="img/kibo/500751.png" width="160" alt=""> | [Reidos](kibo/Reidos.md) | レイドス | `500751` | Wood Attribute | 4 | Support |  |  | [arena](arena/Reidos.md) |
| <img src="img/kibo/500051.png" width="160" alt=""> | [Roccolo](kibo/Roccolo.md) | ロッコロ | `500051` | Earth | 4 | Support | Sprout Valley, Fleece City, map 6856, … | [Senzaro](kibo/Senzaro.md) Lv40 | [arena](arena/Roccolo.md) |
| <img src="img/kibo/500309.png" width="160" alt=""> | [Royle](kibo/Royle.md) | ロイレー | `500309` | Light | 5 | Attack | Fleece City |  | [arena](arena/Royle.md) |
| <img src="img/kibo/500139.png" width="160" alt=""> | [Rubeetle](kibo/Rubeetle.md) | ルビートル | `500139` | Fire Attribute, Earth | 4 | Support | Sprout Valley, map 6587, Fleece City, … | [Crimzol](kibo/Crimzol.md) Lv40 | [arena](arena/Rubeetle.md) |
| <img src="img/kibo/500138.png" width="160" alt=""> | [Rubitz](kibo/Rubitz.md) | ルビッツ | `500138` | Fire Attribute, Earth | 4 | Support | Sprout Valley, Fleece City, map 6574, … | [Rubeetle](kibo/Rubeetle.md) Lv25 | [arena](arena/Rubitz.md) |
| <img src="img/kibo/500165.png" width="160" alt=""> | [Rulief](kibo/Rulief.md) | ルリィフ | `500165` | Lightning | 2 | Support | Sprout Valley, Azure Thunder Boon Lv. 1, Azure Thunder Boon Lv. 2, … | [Rulnefi](kibo/Rulnefi.md) Lv40 | [arena](arena/Rulief.md) |
| <img src="img/kibo/500166.png" width="160" alt=""> | [Rulnefi](kibo/Rulnefi.md) | ルルネフィ | `500166` | Lightning | 2 | Support | Sprout Valley, Charlulu Village, Luruka's House, … |  | [arena](arena/Rulnefi.md) |
| <img src="img/kibo/500058.png" width="160" alt=""> | [Salamand](kibo/Salamand.md) | サラマンド | `500058` | Fire Attribute | 4 | Attack | Sprout Valley, Fleece City, map 901, … |  | [arena](arena/Salamand.md) |
| <img src="img/kibo/500713.png" width="160" alt=""> | [Sapitz](kibo/Sapitz.md) | サピッツ | `500713` | Ice, Earth | 4 | Support | Lampblack Mine: Upper, Fleece City, map 6553, … | [Sapphiras](kibo/Sapphiras.md) Lv40 | [arena](arena/Sapitz.md) |
| <img src="img/kibo/500714.png" width="160" alt=""> | [Sapphiras](kibo/Sapphiras.md) | サピーラス | `500714` | Ice, Earth | 4 | Support | Fleece City, Lampblack Mine: Upper, map 6587, … | [Cobaltag](kibo/Cobaltag.md) Lv60 | [arena](arena/Sapphiras.md) |
| <img src="img/kibo/500469.png" width="160" alt=""> | [Scareclaw](kibo/Scareclaw.md) | スキャーク | `500469` | Earth | 4 | Attack | Fleece City, Rockwall Shield Lv. 5, map 6557, … | [Autamit](kibo/Autamit.md) Lv60 | [arena](arena/Scareclaw.md) |
| <img src="img/kibo/500158.png" width="160" alt=""> | [Scarleck](kibo/Scarleck.md) | スカーレック | `500158` | Fire Attribute | 3 | Attack | Sprout Valley, map 901, map 933, … |  | [arena](arena/Scarleck.md) |
| <img src="img/kibo/500001.png" width="160" alt=""> | [Schnelf](kibo/Schnelf.md) | シュネルフ | `500001` | Wind | 3 | Attack | Sprout Valley, Fleece City, Sprout Valley - Medium, … |  | [arena](arena/Schnelf.md) |
| <img src="img/kibo/500359.png" width="160" alt=""> | [Seaclid](kibo/Seaclid.md) | シークリッド | `500359` | Fire Attribute | 0 |  | Sprout Valley |  | [arena](arena/Seaclid.md) |
| <img src="img/kibo/500097.png" width="160" alt=""> | [Seadro](kibo/Seadro.md) | シードロ | `500097` | Water Attribute | 5 | Support | Fleece City, map 942, map 62139, … | [Searock](kibo/Searock.md) Lv60 | [arena](arena/Seadro.md) |
| <img src="img/kibo/500098.png" width="160" alt=""> | [Searock](kibo/Searock.md) | シーロック | `500098` | Water Attribute | 5 | Support | Fleece City, map 901, map 933, … |  | [arena](arena/Searock.md) |
| <img src="img/kibo/500052.png" width="160" alt=""> | [Senzaro](kibo/Senzaro.md) | センザロ | `500052` | Earth | 4 | Support | Fleece City, Sprout Valley, map 802, … | [Granzalos](kibo/Granzalos.md) Lv60 | [arena](arena/Senzaro.md) |
| <img src="img/kibo/500575.png" width="160" alt=""> | [Shadiva](kibo/Shadiva.md) | シェディーバ | `500575` | Dark, Wind | 5 | Attack | Sprout Valley, map 652, map 6561 | [Vespervamp](kibo/Vespervamp.md) Lv60 | [arena](arena/Shadiva.md) |
| <img src="img/kibo/500081.png" width="160" alt=""> | [Sharbit](kibo/Sharbit.md) | シャルビット | `500081` | Ice | 6 | Burst | map 6821, map 6832, map 6838, … |  | [arena](arena/Sharbit.md) |
| <img src="img/kibo/500599.png" width="160" alt=""> | [Shwoof](kibo/Shwoof.md) | メーフィ | `500599` | Earth | 4 | Attack | Fleece City, map 62008, map 62010, … | [Maefon](kibo/Maefon.md) Lv40 | [arena](arena/Shwoof.md) |
| <img src="img/kibo/500610.png" width="160" alt=""> | [Silkbloom Spiritfox](kibo/Silkbloom_Spiritfox.md) | 綺華の霊狐 | `500610` | Fire Attribute, Wind | 6 | Support |  | [Dreambloom Nine-Tail](kibo/Dreambloom_Nine-Tail.md) Lv60 | [arena](arena/Silkbloom_Spiritfox.md) |
| <img src="img/kibo/500065.png" width="160" alt=""> | [Skyhawk](kibo/Skyhawk.md) | スカイホーク | `500065` | Wind | 4 | Burst | Sprout Valley, map 901, map 933, … |  | [arena](arena/Skyhawk.md) |
| <img src="img/kibo/500079.png" width="160" alt=""> | [Snowbow](kibo/Snowbow.md) | スノボウ | `500079` | Ice | 6 | Burst | map 6832, map 942 | [Snowmy](kibo/Snowmy.md) Lv40 | [arena](arena/Snowbow.md) |
| <img src="img/kibo/500080.png" width="160" alt=""> | [Snowmy](kibo/Snowmy.md) | スノウミー | `500080` | Ice | 6 | Burst | map 6864, map 6817, map 6868, … | [Sharbit](kibo/Sharbit.md) Lv60 | [arena](arena/Snowmy.md) |
| <img src="img/kibo/500020.png" width="160" alt=""> | [Snowpup](kibo/Snowpup.md) | モフンガ | `500020` | Ice | 4 | Attack | map 809, Charlulu Village, map 6213, … | [Ysgar](kibo/Ysgar.md) Lv30 | [arena](arena/Snowpup.md) |
| <img src="img/kibo/500367.png" width="160" alt=""> | [Speekle](kibo/Speekle.md) | スピークル | `500367` | Light | 3 | Healing | Fleece City, Sprout Valley, map 901, … |  | [arena](arena/Speekle.md) |
| | [Star Link Mark](kibo/Star_Link_Mark.md) | スターリンクの印 | `500314` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Link_Mark.md) |
| | [Star Link Mark](kibo/Star_Link_Mark_500315.md) | スターリンクの印 | `500315` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Link_Mark_500315.md) |
| | [Star Ridge Tower](kibo/Star_Ridge_Tower.md) | 星稜の塔 | `500626` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Ridge_Tower.md) |
| | [Star Ridge Tower](kibo/Star_Ridge_Tower_500627.md) | 星稜の塔 | `500627` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Ridge_Tower_500627.md) |
| | [Star Ridge Tower](kibo/Star_Ridge_Tower_500682.md) | 星稜の塔 | `500682` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Ridge_Tower_500682.md) |
| | [Star Ridge Tower](kibo/Star_Ridge_Tower_500683.md) | 星稜の塔 | `500683` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Ridge_Tower_500683.md) |
| | [Star Ridge Tower](kibo/Star_Ridge_Tower_500684.md) | 星稜の塔 | `500684` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Ridge_Tower_500684.md) |
| | [Star Ridge Tower](kibo/Star_Ridge_Tower_500685.md) | 星稜の塔 | `500685` | Non-elemental | 0 |  |  |  | [arena](arena/Star_Ridge_Tower_500685.md) |
| <img src="img/kibo/500068.png" width="160" alt=""> | [Staray](kibo/Staray.md) | メテオール | `500068` | Water Attribute | 4 | Attack | Sprout Valley, map 901, map 933, … |  | [arena](arena/Staray.md) |
| <img src="img/kibo/500118.png" width="160" alt=""> | [Starmy](kibo/Starmy.md) | スターミィ | `500118` | Light | 4 | Attack | Fleece City, map 6587, TBD Lv. 5, … |  | [arena](arena/Starmy.md) |
| <img src="img/kibo/500753.png" width="160" alt=""> | [Starmy of the Perishing Light](kibo/Starmy_of_the_Perishing_Light.md) | 滅びゆく光のスターミィ | `500753` | Dark, Fire Attribute | 4 | Support |  |  | [arena](arena/Starmy_of_the_Perishing_Light.md) |
| <img src="img/kibo/500629.png" width="160" alt=""> | [Sunya Dragon Soldier](kibo/Sunya_Dragon_Soldier.md) | スーニヤ竜兵 | `500629` | Dark | 0 |  | map 6228 |  | |
| <img src="img/kibo/500092.png" width="160" alt=""> | [Sweega](kibo/Sweega.md) | スウィーガ | `500092` | Wind | 3 | Attack | Sprout Valley, Fleece City, map 1500, … | [Schnelf](kibo/Schnelf.md) Lv20 | [arena](arena/Sweega.md) |
| | [Tana](kibo/Tana.md) | タナ | `500071` | Ice | 0 | Attack | Sprout Valley, Sea of Innocence, map 809, … |  | |
| <img src="img/kibo/500748.png" width="160" alt=""> | [Tangtang](kibo/Tangtang.md) | 糖啾 | `500748` | Fire Attribute | 2 | Attack |  |  | [arena](arena/Tangtang.md) |
| <img src="img/kibo/500246.png" width="160" alt=""> | [Taurick](kibo/Taurick.md) | タウリック | `500246` | Fire Attribute | 5 | Attack | map 901, map 933 |  | [arena](arena/Taurick.md) |
| <img src="img/kibo/500255.png" width="160" alt=""> | [Teaga](kibo/Teaga.md) | ティーガ | `500255` | Ice | 5 | Attack | Fleece City, map 6355, map 6557, … | [Galtigar](kibo/Galtigar.md) Lv60 | [arena](arena/Teaga.md) |
| <img src="img/kibo/500128.png" width="160" alt=""> | [Tempest](kibo/Tempest.md) | テンペスト | `500128` | Wind | 1 | Support | map 6565 |  | [arena](arena/Tempest.md) |
| <img src="img/kibo/500174.png" width="160" alt=""> | [Thundel](kibo/Thundel.md) | サンデル | `500174` | Lightning | 1 | Attack | Sprout Valley, map 663, map 685 | [Voltest](kibo/Voltest.md) Lv40 | [arena](arena/Thundel.md) |
| <img src="img/kibo/500173.png" width="160" alt=""> | [Thundy](kibo/Thundy.md) | サンディ | `500173` | Lightning | 1 | Attack | Sprout Valley | [Thundel](kibo/Thundel.md) Lv20 | [arena](arena/Thundy.md) |
| <img src="img/kibo/500004.png" width="160" alt=""> | [Tidalest](kibo/Tidalest.md) | タイダレスト | `500004` | Water Attribute | 1 | Healing | Sprout Valley, map 6558, Charlulu Village, … |  | [arena](arena/Tidalest.md) |
| <img src="img/kibo/500180.png" width="160" alt=""> | [Titterbat](kibo/Titterbat.md) | ニャバット | `500180` | Dark | 4 | Support | Fleece City, Lampblack Mine: Upper, map 6557, … | [Cheshabat](kibo/Cheshabat.md) Lv60 | [arena](arena/Titterbat.md) |
| <img src="img/kibo/500206.png" width="160" alt=""> | [Trango](kibo/Trango.md) | トランゴ | `500206` | Light | 3 | Support | Fleece City, Sprout Valley, "Deeper in the Forest", … |  | [arena](arena/Trango.md) |
| <img src="img/kibo/500041.png" width="160" alt=""> | [Trimanda](kibo/Trimanda.md) | トリマンダ | `500041` | Earth | 5 | Attack | Sprout Valley, map 610, Fleece City, … | [Giganshaula](kibo/Giganshaula.md) Lv60 | [arena](arena/Trimanda.md) |
| <img src="img/kibo/500047.png" width="160" alt=""> | [Tsulief](kibo/Tsulief.md) | ツリィフ | `500047` | Wood Attribute | 2 | Healing | Sprout Valley, Sprout Valley - Medium, Sprout Valley - Low, … | [Tsurnefi](kibo/Tsurnefi.md) Lv60 | [arena](arena/Tsulief.md) |
| <img src="img/kibo/500046.png" width="160" alt=""> | [Tsumo](kibo/Tsumo.md) | ツーモ | `500046` | Wood Attribute | 2 | Healing | Sprout Valley, Sprout Valley - Medium, Uncharted Woodland, … | [Tsulief](kibo/Tsulief.md) Lv30 | [arena](arena/Tsumo.md) |
| <img src="img/kibo/500048.png" width="160" alt=""> | [Tsurnefi](kibo/Tsurnefi.md) | ツルネフィ | `500048` | Wood Attribute | 2 | Healing | Sprout Valley, Fleece City, map 901, … |  | [arena](arena/Tsurnefi.md) |
| <img src="img/kibo/500640.png" width="160" alt=""> | [Tushan Xiaoyu](kibo/Tushan_Xiaoyu.md) | 塗山小玉 | `500640` | Wind, Light | 0 | Support |  |  | [arena](arena/Tushan_Xiaoyu.md) |
| <img src="img/kibo/500605.png" width="160" alt=""> | [Tweech](kibo/Tweech.md) | ツイーチ | `500605` | Wind | 4 | Healing | Fleece City, Tutorial - Cathbelle SR, Tutorial - Morwyn SSR, … | [Homiro](kibo/Homiro.md) Lv60 | [arena](arena/Tweech.md) |
| <img src="img/kibo/500516.png" width="160" alt=""> | [Udda](kibo/Udda.md) | ウッダ | `500516` | Wood Attribute | 5 | Attack | Fleece City | [Lindy](kibo/Lindy.md) Lv40 | [arena](arena/Udda.md) |
| <img src="img/kibo/500072.png" width="160" alt=""> | [Ur](kibo/Ur.md) | ウル | `500072` | Ice | 4 | Attack |  |  | [arena](arena/Ur.md) |
| <img src="img/kibo/501017.png" width="160" alt=""> | [Ur](kibo/Ur_501017.md) | ウル | `501017` | Ice | 4 | Attack | Charlulu Village, Sprout Valley, Fleece City, … |  | [arena](arena/Ur_501017.md) |
| <img src="img/kibo/500755.png" width="160" alt=""> | [Velvet](kibo/Velvet.md) | ベルベット | `500755` | Light, Fire Attribute | 9 | Attack |  |  | [arena](arena/Velvet.md) |
| <img src="img/kibo/500360.png" width="160" alt=""> | [Vespervamp](kibo/Vespervamp.md) | ナイトフォール | `500360` | Dark, Wind | 6 | Attack | Sprout Valley, map 600, map 62139, … |  | [arena](arena/Vespervamp.md) |
| <img src="img/kibo/500149.png" width="160" alt=""> | [Vindest](kibo/Vindest.md) | バインデスト | `500149` | Wood Attribute | 1 | Attack | Sprout Valley, Fleece City, map 6817 |  | [arena](arena/Vindest.md) |
| | [Vivian's Griffon](kibo/Vivians_Griffon.md) | ヴィヴィアンのグリフォン | `500638` | Wind, Light | 0 |  |  |  | |
| <img src="img/kibo/500175.png" width="160" alt=""> | [Voltest](kibo/Voltest.md) | ヴォルテスト | `500175` | Lightning | 1 | Attack | Sprout Valley, map 6827, map 6336, … |  | [arena](arena/Voltest.md) |
| <img src="img/kibo/500130.png" width="160" alt=""> | [Waokey](kibo/Waokey.md) | ワオッキー | `500130` | Lightning | 4 | Attack | Fleece City, map 6587, map 6808, … | [Gurumonk](kibo/Gurumonk.md) Lv60 | [arena](arena/Waokey.md) |
| <img src="img/kibo/500262.png" width="160" alt=""> | [Waver](kibo/Waver.md) | ウェイバー | `500262` | Water Attribute | 5 | Burst | map 666 | [Mustiva](kibo/Mustiva.md) Lv60 | [arena](arena/Waver.md) |
| <img src="img/kibo/500358.png" width="160" alt=""> | [Whoappo](kibo/Whoappo.md) | ホワッポ | `500358` | Wind, Wood Attribute | 4 | Healing | Fleece City, map 901, map 933, … |  | [arena](arena/Whoappo.md) |
| <img src="img/kibo/500127.png" width="160" alt=""> | [Windel](kibo/Windel.md) | ウィンデル | `500127` | Wind | 1 | Support | Sprout Valley, map 924 | [Tempest](kibo/Tempest.md) Lv40 | [arena](arena/Windel.md) |
| <img src="img/kibo/500126.png" width="160" alt=""> | [Windy](kibo/Windy.md) | ウィンディ | `500126` | Wind | 1 | Support | Sprout Valley | [Windel](kibo/Windel.md) Lv20 | [arena](arena/Windy.md) |
| <img src="img/kibo/500056.png" width="160" alt=""> | [Wingriff](kibo/Wingriff.md) | ウィングリフ | `500056` | Wind, Light | 6 | Attack | map 901, map 933 |  | [arena](arena/Wingriff.md) |
| <img src="img/kibo/500148.png" width="160" alt=""> | [Woodel](kibo/Woodel.md) | ウッデル | `500148` | Wood Attribute | 1 | Attack | Sprout Valley, map 860, Fleece City, … | [Vindest](kibo/Vindest.md) Lv40 | [arena](arena/Woodel.md) |
| <img src="img/kibo/500147.png" width="160" alt=""> | [Woody](kibo/Woody.md) | ウッディ | `500147` | Wood Attribute | 1 | Attack | Sprout Valley, map 6806 | [Woodel](kibo/Woodel.md) Lv20 | [arena](arena/Woody.md) |
| <img src="img/kibo/500320.png" width="160" alt=""> | [Wrathmask](kibo/Wrathmask.md) | 憤怨坊 | `500320` | Dark, Fire Attribute | 5 | Attack | Tutorial - Lan Xiangzi SR, map 6309 | [Hellmask](kibo/Hellmask.md) Lv60 | [arena](arena/Wrathmask.md) |
| <img src="img/kibo/500933.png" width="160" alt=""> | [Yellow Albi](kibo/Yellow_Albi.md) | イエローアルビ | `500933` | Light | 5 | Support | Sprout Valley, map 6853 |  | [arena](arena/Yellow_Albi.md) |
| <img src="img/kibo/500932.png" width="160" alt=""> | [Yellowda](kibo/Yellowda.md) | イエローダ | `500932` | Light | 5 | Support | Sprout Valley | [Yellow Albi](kibo/Yellow_Albi.md) Lv60 | [arena](arena/Yellowda.md) |
| <img src="img/kibo/500021.png" width="160" alt=""> | [Ysgar](kibo/Ysgar.md) | イースガル | `500021` | Ice | 4 | Attack | Charlulu Village, map 6213, map 6345, … | [Luporime](kibo/Luporime.md) Lv60 | [arena](arena/Ysgar.md) |
