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
- **raw data** (collapsed): the original formula, `valueParam` and internal fields, as stored.

## Kibo

| Kibo | JP | id | element | tier | role | |
|---|---|---|---|---|---|---|
| [Abby](kibo/Abby.md) | アビィ | `500264` | Water Attribute, Wood Attribute | 0 |  | [arena](arena/Abby.md) |
| [Airo](kibo/Airo.md) | アイロ | `500040` | Earth | 5 | Attack | [arena](arena/Airo.md) |
| [Almaro](kibo/Almaro.md) | アルマロ | `500084` | Fire Attribute, Earth | 4 | Support | [arena](arena/Almaro.md) |
| [Amalteia](kibo/Amalteia.md) | アマルテイア | `500364` | Water Attribute, Light | 8 | Support | [arena](arena/Amalteia.md) |
| [Autamit](kibo/Autamit.md) | オータミット | `500470` | Earth | 4 | Attack | [arena](arena/Autamit.md) |
| [Autamit](kibo/Autamit_500562.md) | オータミット | `500562` | Earth | 0 | Attack | [arena](arena/Autamit_500562.md) |
| [Azaley](kibo/Azaley.md) | アザレイ | `500490` | Lightning | 5 | Attack | [arena](arena/Azaley.md) |
| [Azudran](kibo/Azudran.md) | アズドラーン | `500026` | Water Attribute, Wood Attribute | 6 | One Hit | [arena](arena/Azudran.md) |
| [Ballmou](kibo/Ballmou.md) | ボールモウ | `500248` | Lightning | 4 | Attack | [arena](arena/Ballmou.md) |
| [Batty](kibo/Batty.md) | バッティ | `500573` | Dark, Wind | 5 | Attack | [arena](arena/Batty.md) |
| [Berserk Cabbird](kibo/Berserk_Cabbird.md) | 狂化キャバード | `500538` | Dark | 0 |  | [arena](arena/Berserk_Cabbird.md) |
| [Big Chalky & Inky](kibo/Big_Chalky__Inky.md) | 大白大黒 | `500750` | Dark | 4 | Support | [arena](arena/Big_Chalky__Inky.md) |
| [Billiver](kibo/Billiver.md) | ビリバー | `500261` | Water Attribute | 5 | One Hit | [arena](arena/Billiver.md) |
| [Birdling](kibo/Birdling.md) | キャベッコ | `500023` | Wood Attribute | 3 | Attack | [arena](arena/Birdling.md) |
| [Birdling](kibo/Birdling_500297.md) | キャベッコ | `500297` | Wood Attribute | 3 | Attack | [arena](arena/Birdling_500297.md) |
| [Bluda](kibo/Bluda.md) | ブルーダ | `500186` | Water Attribute | 5 | One Hit | [arena](arena/Bluda.md) |
| [Blue Signa](kibo/Blue_Signa.md) | ブルーシィグナ | `500187` | Water Attribute | 5 | One Hit | [arena](arena/Blue_Signa.md) |
| [Bluebloom Kit](kibo/Bluebloom_Kit.md) | 青華の幼狐 | `500609` | Fire Attribute, Wind | 6 | Support | [arena](arena/Bluebloom_Kit.md) |
| [Boaraga](kibo/Boaraga.md) | ボアラーガ | `500025` | Lightning, Earth | 5 | Support | [arena](arena/Boaraga.md) |
| [Bomark](kibo/Bomark.md) | ボマーク | `500293` | Water Attribute, Fire Attribute | 5 | Attack | [arena](arena/Bomark.md) |
| [Breios](kibo/Breios.md) | ブレイオス | `500039` | Fire Attribute | 4 | Attack | [arena](arena/Breios.md) |
| [Broken-Fang King-Raga](kibo/Broken-Fang_King-Raga.md) | 断牙キングラーガ | `500613` | Lightning, Earth | 0 |  | [arena](arena/Broken-Fang_King-Raga.md) |
| [Bromol](kibo/Bromol.md) | ブローモル | `500137` | Earth | 4 | One Hit | [arena](arena/Bromol.md) |
| [Bron](kibo/Bron.md) | ブロン | `500135` | Earth | 4 | One Hit | [arena](arena/Bron.md) |
| [Browdy](kibo/Browdy.md) | ブラウディ | `500208` | Wood Attribute | 4 | Support | [arena](arena/Browdy.md) |
| [Bulwark Knight](kibo/Bulwark_Knight.md) | 審問の堅壁騎士 | `500649` | Light | 0 |  | [arena](arena/Bulwark_Knight.md) |
| [Bunbun](kibo/Bunbun.md) | ブルル | `500091` | Lightning, Earth | 5 | Support | [arena](arena/Bunbun.md) |
| [Cabbird](kibo/Cabbird.md) | キャバード | `500024` | Wood Attribute | 3 | Attack | [arena](arena/Cabbird.md) |
| [Cabbird](kibo/Cabbird_500298.md) | キャバード | `500298` | Wood Attribute | 3 | Attack | [arena](arena/Cabbird_500298.md) |
| [Camereus](kibo/Camereus.md) | カメレウス | `500035` | Wood Attribute | 2 | Support | [arena](arena/Camereus.md) |
| [Cheeky](kibo/Cheeky.md) | チーキィ | `500179` | Dark | 4 | Support | [arena](arena/Cheeky.md) |
| [Cheshabat](kibo/Cheshabat.md) | チェシャバット | `500181` | Dark | 4 | Support | [arena](arena/Cheshabat.md) |
| [Chiko](kibo/Chiko.md) | チーコ | `500254` | Ice | 5 | Attack | [arena](arena/Chiko.md) |
| [Chofuko](kibo/Chofuko.md) | チョフコ | `500812` | Fire Attribute, Earth | 5 | One Hit | [arena](arena/Chofuko.md) |
| [Chonoko](kibo/Chonoko.md) | チョノコ | `500057` | Lightning, Earth | 5 | Support | [arena](arena/Chonoko.md) |
| [Clodime](kibo/Clodime.md) | クロディーメ | `500399` | Water Attribute | 5 | Healing | [arena](arena/Clodime.md) |
| [Cobaltag](kibo/Cobaltag.md) | コボルターグ | `500715` | Ice, Earth | 4 | Support | [arena](arena/Cobaltag.md) |
| [Crimzol](kibo/Crimzol.md) | クリムゾル | `500140` | Fire Attribute, Earth | 4 | Support | [arena](arena/Crimzol.md) |
| [Dalcs](kibo/Dalcs.md) | ダルク | `500063` | Dark | 0 |  | |
| [DARC Commander](kibo/DARC_Commander.md) | ダルクコマンド | `500551` | Dark | 0 |  | [arena](arena/DARC_Commander.md) |
| [DARC Knight](kibo/DARC_Knight.md) | ダルクナイト | `500550` | Dark | 0 |  | [arena](arena/DARC_Knight.md) |
| [Deegarm](kibo/Deegarm.md) | ディーガルム | `500062` | Dark | 0 |  | [arena](arena/Deegarm.md) |
| [Didi](kibo/Didi.md) | ディディ | `500182` | Earth | 0 | One Hit | |
| [Downybrinny](kibo/Downybrinny.md) | モフリーネ | `500313` | Light, Fire Attribute | 9 | Support | [arena](arena/Downybrinny.md) |
| [Drablaze](kibo/Drablaze.md) | ドラグブレイズ | `500766` | Fire Attribute | 6 | Attack | [arena](arena/Drablaze.md) |
| [Draforg](kibo/Draforg.md) | ドラフォルグ | `500765` | Fire Attribute | 6 | Attack | [arena](arena/Draforg.md) |
| [Draphy](kibo/Draphy.md) | ドラフィ | `500764` | Fire Attribute | 6 | Attack | [arena](arena/Draphy.md) |
| [Dreambloom Nine-Tail](kibo/Dreambloom_Nine-Tail.md) | 夢華の九尾 | `500611` | Fire Attribute, Wind | 6 | Support | [arena](arena/Dreambloom_Nine-Tail.md) |
| [Drogeco](kibo/Drogeco.md) | ドロゲコ | `500095` | Dark | 3 | Support | [arena](arena/Drogeco.md) |
| [Dur](kibo/Dur.md) | ドゥル | `500132` | Earth | 1 | Attack | [arena](arena/Dur.md) |
| [Electrily](kibo/Electrily.md) | エレキリー | `500069` | Lightning, Light | 6 | Attack | [arena](arena/Electrily.md) |
| [Electrocutter](kibo/Electrocutter.md) | エレキカッター | `500070` | Lightning, Light | 6 | Attack | [arena](arena/Electrocutter.md) |
| [Evil Eye](kibo/Evil_Eye.md) | イビルアイ | `500552` | Dark | 0 |  | [arena](arena/Evil_Eye.md) |
| [Evolutionary Order Defender](kibo/Evolutionary_Order_Defender.md) | 進化教団護教家 | `500554` | Dark | 0 |  | [arena](arena/Evolutionary_Order_Defender.md) |
| [Evolutionary Order Missionary](kibo/Evolutionary_Order_Missionary.md) | 進化教団宣教師 | `500555` | Dark | 0 |  | [arena](arena/Evolutionary_Order_Missionary.md) |
| [Evolutionary Order Priestess](kibo/Evolutionary_Order_Priestess.md) | 進化教団女祭司 | `500553` | Dark | 0 |  | [arena](arena/Evolutionary_Order_Priestess.md) |
| [Ezio](kibo/Ezio.md) | エツィオ | `500636` | Fire Attribute, Earth | 0 |  | [arena](arena/Ezio.md) |
| [Fearclaw](kibo/Fearclaw.md) | フィアーク | `500815` | Dark, Earth | 4 | Attack | [arena](arena/Fearclaw.md) |
| [Fiar](kibo/Fiar.md) | フィアール | `500366` | Light | 3 | Healing | [arena](arena/Fiar.md) |
| [Fidro](kibo/Fidro.md) | フィドロ | `500211` | Fire Attribute | 5 | Support | [arena](arena/Fidro.md) |
| [Fifi](kibo/Fifi.md) | フィフィ | `500005` | Fire Attribute | 1 | Support | [arena](arena/Fifi.md) |
| [Firel](kibo/Firel.md) | ファイエル | `500006` | Fire Attribute | 1 | Support | [arena](arena/Firel.md) |
| [Fireraga](kibo/Fireraga.md) | フィアラーガ | `500813` | Fire Attribute, Earth | 5 | One Hit | [arena](arena/Fireraga.md) |
| [Firock](kibo/Firock.md) | フィーロック | `500212` | Fire Attribute | 5 | Support | [arena](arena/Firock.md) |
| [Flaimo](kibo/Flaimo.md) | フレイモ | `500245` | Fire Attribute | 5 | Attack | [arena](arena/Flaimo.md) |
| [Flame Raga](kibo/Flame_Raga.md) | フレイムラーガ | `500814` | Fire Attribute, Earth | 5 | One Hit | [arena](arena/Flame_Raga.md) |
| [Flamme](kibo/Flamme.md) | フラーメ | `500037` | Fire Attribute | 4 | Attack | [arena](arena/Flamme.md) |
| [Flammy](kibo/Flammy.md) | フラミー | `500747` | Fire Attribute | 3 | Attack | [arena](arena/Flammy.md) |
| [Flattail](kibo/Flattail.md) | フラテール | `500259` | Wood Attribute | 5 | Support | [arena](arena/Flattail.md) |
| [Flufous](kibo/Flufous.md) | フルーフォウス | `500249` | Lightning | 4 | Attack | [arena](arena/Flufous.md) |
| [Flyly](kibo/Flyly.md) | フライリー | `500067` | Water Attribute | 4 | Attack | [arena](arena/Flyly.md) |
| [Foley](kibo/Foley.md) | フォーリー | `500518` | Wood Attribute | 5 | Attack | [arena](arena/Foley.md) |
| [Followg](kibo/Followg.md) | フォローグ | `500096` | Dark | 3 | Support | [arena](arena/Followg.md) |
| [Foundy](kibo/Foundy.md) | ファウンディ | `500209` | Wood Attribute | 4 | Support | [arena](arena/Foundy.md) |
| [Frau](kibo/Frau.md) | フラウ | `500247` | Lightning | 4 | Attack | [arena](arena/Frau.md) |
| [Frogremi](kibo/Frogremi.md) | フログレーミ | `500370` | Wind, Lightning | 4 | Support | [arena](arena/Frogremi.md) |
| [Frogure](kibo/Frogure.md) | フログーレ | `500369` | Wind, Lightning | 4 | Support | [arena](arena/Frogure.md) |
| [Frozest](kibo/Frozest.md) | フローゼスト | `500116` | Ice | 1 | Attack | [arena](arena/Frozest.md) |
| [Fulief](kibo/Fulief.md) | フリィフ | `500124` | Wind | 2 | Support | [arena](arena/Fulief.md) |
| [Fumo](kibo/Fumo.md) | フーモ | `500123` | Wind | 2 | Support | [arena](arena/Fumo.md) |
| [Furnefi](kibo/Furnefi.md) | フルネフィ | `500125` | Wind | 2 | Support | [arena](arena/Furnefi.md) |
| [Gadori](kibo/Gadori.md) | ガドリ | `500133` | Earth | 3 | Support | [arena](arena/Gadori.md) |
| [Galtigar](kibo/Galtigar.md) | ガルティガー | `500256` | Ice | 5 | Attack | [arena](arena/Galtigar.md) |
| [Garlicbird](kibo/Garlicbird.md) | 蒜鳥 | `500897` | Wood Attribute | 3 | One Hit | [arena](arena/Garlicbird.md) |
| [Garlicfluff](kibo/Garlicfluff.md) | 蒜絨 | `500896` | Wood Attribute | 3 | One Hit | [arena](arena/Garlicfluff.md) |
| [Gayak](kibo/Gayak.md) | ガヤック | `500134` | Earth | 3 | Support | [arena](arena/Gayak.md) |
| [Giganshaula](kibo/Giganshaula.md) | ギガンシャウラ | `500042` | Earth | 6 | Attack | [arena](arena/Giganshaula.md) |
| [Grago](kibo/Grago.md) | グラゴ | `500083` | Fire Attribute, Earth | 4 | Support | [arena](arena/Grago.md) |
| [Graintarg](kibo/Graintarg.md) | グレイターグ | `500421` | Wood Attribute, Earth | 5 | Healing | [arena](arena/Graintarg.md) |
| [Grainy](kibo/Grainy.md) | グレイニー | `500419` | Wood Attribute, Earth | 5 | Healing | [arena](arena/Grainy.md) |
| [Granzalos](kibo/Granzalos.md) | グランザロス | `500053` | Earth | 4 | Support | [arena](arena/Granzalos.md) |
| [Great Wolf Ur](kibo/Great_Wolf_Ur.md) | 大狼ウル | `500356` | Ice | 5 | Attack | [arena](arena/Great_Wolf_Ur.md) |
| [Great Wolf Ur](kibo/Great_Wolf_Ur_501018.md) | 大狼ウル | `501018` | Ice | 5 | Attack | [arena](arena/Great_Wolf_Ur_501018.md) |
| [Grenard](kibo/Grenard.md) | グレナード | `500420` | Wood Attribute, Earth | 5 | Healing | [arena](arena/Grenard.md) |
| [Griffa](kibo/Griffa.md) | グリファ | `500054` | Wind, Light | 6 | Attack | [arena](arena/Griffa.md) |
| [Griffon](kibo/Griffon.md) | グリフォン | `500055` | Wind, Light | 6 | Attack | [arena](arena/Griffon.md) |
| [Grinmask](kibo/Grinmask.md) | 笑般若 | `500319` | Dark, Fire Attribute | 5 | Attack | [arena](arena/Grinmask.md) |
| [Gurumonk](kibo/Gurumonk.md) | グルマンク | `500131` | Lightning | 4 | Attack | [arena](arena/Gurumonk.md) |
| [Gururu](kibo/Gururu.md) | グルル | `500213` | Dark | 1 | Support | [arena](arena/Gururu.md) |
| [Halcy](kibo/Halcy.md) | ハルシィ | `500044` | Wind, Light | 5 | Attack | [arena](arena/Halcy.md) |
| [Halu](kibo/Halu.md) | ハルウ | `500043` | Wind, Light | 5 | Attack | [arena](arena/Halu.md) |
| [Harcha](kibo/Harcha.md) | ハーチャ | `500120` | Wind | 2 | Attack | [arena](arena/Harcha.md) |
| [Hawkle](kibo/Hawkle.md) | ホークル | `500064` | Wind | 4 | One Hit | [arena](arena/Hawkle.md) |
| [Heavylo](kibo/Heavylo.md) | ヘヴィーロ | `500468` | Earth | 4 | One Hit | [arena](arena/Heavylo.md) |
| [Heidi](kibo/Heidi.md) | ハイディ | `500544` | Wind, Light | 6 | Support | [arena](arena/Heidi.md) |
| [Hellmask](kibo/Hellmask.md) | 獄鬼面 | `500321` | Dark, Fire Attribute | 5 | One Hit | [arena](arena/Hellmask.md) |
| [Homey](kibo/Homey.md) | ホーミィ | `500129` | Lightning | 4 | Attack | [arena](arena/Homey.md) |
| [Homiro](kibo/Homiro.md) | ホーミーロウ | `500606` | Wind | 4 | Healing | [arena](arena/Homiro.md) |
| [Icel](kibo/Icel.md) | アイシエル | `500115` | Ice | 1 | Attack | [arena](arena/Icel.md) |
| [Icy](kibo/Icy.md) | アイシィ | `500114` | Ice | 1 | Attack | [arena](arena/Icy.md) |
| [Igneep](kibo/Igneep.md) | イグニープ | `500038` | Fire Attribute | 4 | Attack | [arena](arena/Igneep.md) |
| [Ignest](kibo/Ignest.md) | イグネスト | `500007` | Fire Attribute | 1 | Support | [arena](arena/Ignest.md) |
| [Inkchalk Haunt](kibo/Inkchalk_Haunt.md) | 黒白無安 | `500558` | Dark | 4 | Support | [arena](arena/Inkchalk_Haunt.md) |
| [Inky & Chalky](kibo/Inky__Chalky.md) | 小黒小白 | `500557` | Dark | 4 | Support | [arena](arena/Inky__Chalky.md) |
| [Jadeion](kibo/Jadeion.md) | ジェイディオン | `500871` | Ice | 8 | Support | [arena](arena/Jadeion.md) |
| [Judgment Knight](kibo/Judgment_Knight.md) | 審問の聖裁騎士 | `500648` | Light | 0 |  | [arena](arena/Judgment_Knight.md) |
| [Kaea](kibo/Kaea.md) | カエア | `500752` | Water Attribute | 5 | Support | [arena](arena/Kaea.md) |
| [Kikugi](kibo/Kikugi.md) | キクギ | `500754` | Earth | 3 | Healing | [arena](arena/Kikugi.md) |
| [King Raga](kibo/King_Raga.md) | キングラーガ | `500231` | Lightning, Earth | 5 | Support | [arena](arena/King_Raga.md) |
| [Kinoka](kibo/Kinoka.md) | キノカ | `500207` | Wood Attribute | 4 | Support | [arena](arena/Kinoka.md) |
| [Kirami](kibo/Kirami.md) | キラミィ | `500117` | Light | 4 | Attack | [arena](arena/Kirami.md) |
| [Kronek](kibo/Kronek.md) | クローネック | `500260` | Wood Attribute | 5 | Support | [arena](arena/Kronek.md) |
| [Kuku](kibo/Kuku.md) | クック | `500304` | Wind, Water Attribute | 6 | Attack | [arena](arena/Kuku.md) |
| [Kukul](kibo/Kukul.md) | クックル | `500305` | Wind, Water Attribute | 6 | Attack | [arena](arena/Kukul.md) |
| [Kukulk](kibo/Kukulk.md) | クックルク | `500306` | Wind, Water Attribute | 6 | Attack | [arena](arena/Kukulk.md) |
| [Lan Xiangzi](kibo/Lan_Xiangzi.md) | 蘭香子 | `198003` | Dark, Ice | 0 |  | [arena](arena/Lan_Xiangzi.md) |
| [Larappo](kibo/Larappo.md) | ララッポ | `500820` | Lightning | 3 | Support | [arena](arena/Larappo.md) |
| [Larati](kibo/Larati.md) | ララティ | `500819` | Lightning | 3 | Support | [arena](arena/Larati.md) |
| [Lazaduna](kibo/Lazaduna.md) | ラザドゥーナ | `500111` | Water Attribute, Wood Attribute | 6 | One Hit | [arena](arena/Lazaduna.md) |
| [Lazulin](kibo/Lazulin.md) | ラズリン | `500110` | Water Attribute, Wood Attribute | 6 | One Hit | [arena](arena/Lazulin.md) |
| [Leafo](kibo/Leafo.md) | リーフォ | `500258` | Wood Attribute | 5 | Support | [arena](arena/Leafo.md) |
| [Leoburn](kibo/Leoburn.md) | レオバーンド | `500216` | Fire Attribute | 5 | Attack | [arena](arena/Leoburn.md) |
| [Lepidelic](kibo/Lepidelic.md) | ハルシヨン | `500045` | Wind, Light | 5 | Attack | [arena](arena/Lepidelic.md) |
| [Lindy](kibo/Lindy.md) | リンディ | `500517` | Wood Attribute | 5 | Attack | [arena](arena/Lindy.md) |
| [Luporime](kibo/Luporime.md) | フィンヴォルフ | `500022` | Ice | 4 | Attack | [arena](arena/Luporime.md) |
| [Maefon](kibo/Maefon.md) | メーフォン | `500600` | Earth | 4 | Attack | [arena](arena/Maefon.md) |
| [Maelshark](kibo/Maelshark.md) | メイルジャーク | `500295` | Water Attribute, Fire Attribute | 5 | Attack | [arena](arena/Maelshark.md) |
| [Maewolf](kibo/Maewolf.md) | メーウルフ | `500601` | Earth | 4 | Attack | [arena](arena/Maewolf.md) |
| [Magatsumaru](kibo/Magatsumaru.md) | 禍津丸 | `500858` | Dark, Fire Attribute | 0 |  | [arena](arena/Magatsumaru.md) |
| [Magmalos](kibo/Magmalos.md) | マグマロス | `500085` | Fire Attribute, Earth | 4 | Support | [arena](arena/Magmalos.md) |
| [Maze Gazer](kibo/Maze_Gazer.md) | メイズゲイザー | `500426` | Non-elemental | 0 |  | |
| [Maze Keeper](kibo/Maze_Keeper.md) | メイズキーパー | `500234` | Non-elemental | 0 |  | |
| [Melareed](kibo/Melareed.md) | メラリード | `500215` | Fire Attribute | 5 | Attack | [arena](arena/Melareed.md) |
| [Melomey](kibo/Melomey.md) | メロウミー | `500093` | Light | 3 | Healing | [arena](arena/Melomey.md) |
| [Melppo](kibo/Melppo.md) | メルッポ | `500157` | Fire Attribute | 3 | Attack | [arena](arena/Melppo.md) |
| [Mephi](kibo/Mephi.md) | メーフィ | `500599` | Earth | 4 | Attack | [arena](arena/Mephi.md) |
| [Mimic](kibo/Mimic.md) | ミミック | `500602` | Dark | 3 | Support | [arena](arena/Mimic.md) |
| [Mistelf](kibo/Mistelf.md) | ミステルフ | `500061` | Dark | 0 |  | |
| [Mohunga](kibo/Mohunga.md) | モフンガ | `500020` | Ice | 4 | Attack | [arena](arena/Mohunga.md) |
| [Mokyun](kibo/Mokyun.md) | モーキュン | `500371` | Wind | 3 | Support | [arena](arena/Mokyun.md) |
| [Monya](kibo/Monya.md) | モーニャ | `500214` | Fire Attribute | 5 | Attack | [arena](arena/Monya.md) |
| [Moomo](kibo/Moomo.md) | モーモ | `500244` | Fire Attribute | 5 | Attack | [arena](arena/Moomo.md) |
| [Mustiva](kibo/Mustiva.md) | マスティーバ | `500263` | Water Attribute | 5 | One Hit | [arena](arena/Mustiva.md) |
| [Nebulion](kibo/Nebulion.md) | ネビュリオン | `500220` | Dark, Lightning | 9 | Support | [arena](arena/Nebulion.md) |
| [Nightmit](kibo/Nightmit.md) | ニートミット | `500816` | Dark, Earth | 4 | Attack | [arena](arena/Nightmit.md) |
| [Niybat](kibo/Niybat.md) | ニィバット | `500574` | Dark, Wind | 5 | Attack | [arena](arena/Niybat.md) |
| [Nyahoo](kibo/Nyahoo.md) | ニャアホ | `500354` | Dark | 4 | One Hit | [arena](arena/Nyahoo.md) |
| [Owlnighter](kibo/Owlnighter.md) | ニィトール | `500355` | Dark | 4 | One Hit | [arena](arena/Owlnighter.md) |
| [Pamora](kibo/Pamora.md) | パモーラ | `500296` | Lightning, Wind | 4 | One Hit | [arena](arena/Pamora.md) |
| [Peachy](kibo/Peachy.md) | ピーチィ | `500156` | Fire Attribute | 3 | Attack | [arena](arena/Peachy.md) |
| [Pegasus Nova](kibo/Pegasus_Nova.md) | ペガサスノヴァ | `500078` | Light | 5 | Support | |
| [Pepperbird](kibo/Pepperbird.md) | カラバード | `500818` | Fire Attribute | 3 | Support | [arena](arena/Pepperbird.md) |
| [Pepperling](kibo/Pepperling.md) | カラベッコ | `500817` | Fire Attribute | 3 | Support | [arena](arena/Pepperling.md) |
| [Phantomfly](kibo/Phantomfly.md) | モルフォーレ | `500185` | Wind, Light | 6 | Attack | [arena](arena/Phantomfly.md) |
| [Piad](kibo/Piad.md) | ピアッド | `500368` | Wind, Lightning | 4 | Support | [arena](arena/Piad.md) |
| [Picarin](kibo/Picarin.md) | ピカリン | `500365` | Light | 3 | Healing | [arena](arena/Picarin.md) |
| [Ponylo](kibo/Ponylo.md) | ポニーロ | `500467` | Earth | 4 | One Hit | [arena](arena/Ponylo.md) |
| [Popoty](kibo/Popoty.md) | ポポティ | `500357` | Wind, Wood Attribute | 4 | Healing | [arena](arena/Popoty.md) |
| [Pu-chan](kibo/Pu-chan.md) | ぷーちゃん | `500075` | Lightning, Earth | 0 |  | |
| [Pyonru](kibo/Pyonru.md) | ピョンルー | `500066` | Water Attribute | 4 | Attack | [arena](arena/Pyonru.md) |
| [Radiva](kibo/Radiva.md) | ラディーバ | `500168` | Lightning | 5 | Support | [arena](arena/Radiva.md) |
| [Rafau](kibo/Rafau.md) | ラファウ | `500167` | Lightning | 5 | Support | [arena](arena/Rafau.md) |
| [Rageshark](kibo/Rageshark.md) | レイジャーク | `500294` | Water Attribute, Fire Attribute | 5 | Attack | [arena](arena/Rageshark.md) |
| [Raikaumo](kibo/Raikaumo.md) | ライカウモ | `500082` | Lightning, Earth | 5 | Attack | [arena](arena/Raikaumo.md) |
| [Rainel](kibo/Rainel.md) | レインエル | `500003` | Water Attribute | 1 | Healing | [arena](arena/Rainel.md) |
| [Rainy](kibo/Rainy.md) | レイニィ | `500002` | Water Attribute | 1 | Healing | [arena](arena/Rainy.md) |
| [Raithump](kibo/Raithump.md) | ライドン | `500576` | Lightning, Earth | 5 | Attack | [arena](arena/Raithump.md) |
| [Red Scorpion Archer](kibo/Red_Scorpion_Archer.md) | 赤蠍針の射手 | `500486` | Non-elemental | 0 |  | [arena](arena/Red_Scorpion_Archer.md) |
| [Red Scorpion Mage](kibo/Red_Scorpion_Mage.md) | 赤蠍眼の術士 | `500637` | Non-elemental | 0 |  | [arena](arena/Red_Scorpion_Mage.md) |
| [Red Scorpion Raider](kibo/Red_Scorpion_Raider.md) | 赤蠍爪の略奪者 | `500489` | Non-elemental | 0 |  | [arena](arena/Red_Scorpion_Raider.md) |
| [Red Scorpion Shell Warrior](kibo/Red_Scorpion_Shell_Warrior.md) | 赤蠍甲の闘士 | `500488` | Non-elemental | 0 |  | [arena](arena/Red_Scorpion_Shell_Warrior.md) |
| [Red Scorpion Thug](kibo/Red_Scorpion_Thug.md) | 赤蠍螯の暴徒 | `500487` | Non-elemental | 0 |  | [arena](arena/Red_Scorpion_Thug.md) |
| [Reemo](kibo/Reemo.md) | リーモ | `500164` | Lightning | 2 | Support | [arena](arena/Reemo.md) |
| [Reidos](kibo/Reidos.md) | レイドス | `500751` | Wood Attribute | 4 | Support | [arena](arena/Reidos.md) |
| [Roccolo](kibo/Roccolo.md) | ロッコロ | `500051` | Earth | 4 | Support | [arena](arena/Roccolo.md) |
| [Royle](kibo/Royle.md) | ロイレー | `500309` | Light | 5 | Attack | [arena](arena/Royle.md) |
| [Rubeetle](kibo/Rubeetle.md) | ルビートル | `500139` | Fire Attribute, Earth | 4 | Support | [arena](arena/Rubeetle.md) |
| [Rubitz](kibo/Rubitz.md) | ルビッツ | `500138` | Fire Attribute, Earth | 4 | Support | [arena](arena/Rubitz.md) |
| [Rulief](kibo/Rulief.md) | ルリィフ | `500165` | Lightning | 2 | Support | [arena](arena/Rulief.md) |
| [Rulnefi](kibo/Rulnefi.md) | ルルネフィ | `500166` | Lightning | 2 | Support | [arena](arena/Rulnefi.md) |
| [Salamand](kibo/Salamand.md) | サラマンド | `500058` | Fire Attribute | 4 | Attack | [arena](arena/Salamand.md) |
| [Sapitz](kibo/Sapitz.md) | サピッツ | `500713` | Ice, Earth | 4 | Support | [arena](arena/Sapitz.md) |
| [Sapphiras](kibo/Sapphiras.md) | サピーラス | `500714` | Ice, Earth | 4 | Support | [arena](arena/Sapphiras.md) |
| [Scareclaw](kibo/Scareclaw.md) | スキャーク | `500469` | Earth | 4 | Attack | [arena](arena/Scareclaw.md) |
| [Scarleck](kibo/Scarleck.md) | スカーレック | `500158` | Fire Attribute | 3 | Attack | [arena](arena/Scarleck.md) |
| [Schnelf](kibo/Schnelf.md) | シュネルフ | `500001` | Wind | 3 | Attack | [arena](arena/Schnelf.md) |
| [Seaclid](kibo/Seaclid.md) | シークリッド | `500359` | Fire Attribute | 0 |  | [arena](arena/Seaclid.md) |
| [Seadro](kibo/Seadro.md) | シードロ | `500097` | Water Attribute | 5 | Support | [arena](arena/Seadro.md) |
| [Searock](kibo/Searock.md) | シーロック | `500098` | Water Attribute | 5 | Support | [arena](arena/Searock.md) |
| [Senzaro](kibo/Senzaro.md) | センザロ | `500052` | Earth | 4 | Support | [arena](arena/Senzaro.md) |
| [Seresha](kibo/Seresha.md) | セレーシャ | `500537` | Wood Attribute, Light | 8 | Healing | [arena](arena/Seresha.md) |
| [Shadiva](kibo/Shadiva.md) | シェディーバ | `500575` | Dark, Wind | 5 | Attack | [arena](arena/Shadiva.md) |
| [Sharbit](kibo/Sharbit.md) | シャルビット | `500081` | Ice | 6 | One Hit | [arena](arena/Sharbit.md) |
| [Shurak](kibo/Shurak.md) | シュラーク | `500353` | Wind | 4 | One Hit | [arena](arena/Shurak.md) |
| [Silkbloom Spiritfox](kibo/Silkbloom_Spiritfox.md) | 綺華の霊狐 | `500610` | Fire Attribute, Wind | 6 | Support | [arena](arena/Silkbloom_Spiritfox.md) |
| [Skyhawk](kibo/Skyhawk.md) | スカイホーク | `500065` | Wind | 4 | One Hit | [arena](arena/Skyhawk.md) |
| [Snowbow](kibo/Snowbow.md) | スノボウ | `500079` | Ice | 6 | One Hit | [arena](arena/Snowbow.md) |
| [Snowmy](kibo/Snowmy.md) | スノウミー | `500080` | Ice | 6 | One Hit | [arena](arena/Snowmy.md) |
| [Speekle](kibo/Speekle.md) | スピークル | `500367` | Light | 3 | Healing | [arena](arena/Speekle.md) |
| [Star Link Mark](kibo/Star_Link_Mark.md) | スターリンクの印 | `500314` | Non-elemental | 0 |  | [arena](arena/Star_Link_Mark.md) |
| [Star Link Mark](kibo/Star_Link_Mark_500315.md) | スターリンクの印 | `500315` | Non-elemental | 0 |  | [arena](arena/Star_Link_Mark_500315.md) |
| [Star Ridge Tower](kibo/Star_Ridge_Tower.md) | 星稜の塔 | `500626` | Non-elemental | 0 |  | [arena](arena/Star_Ridge_Tower.md) |
| [Star Ridge Tower](kibo/Star_Ridge_Tower_500627.md) | 星稜の塔 | `500627` | Non-elemental | 0 |  | [arena](arena/Star_Ridge_Tower_500627.md) |
| [Star Ridge Tower](kibo/Star_Ridge_Tower_500682.md) | 星稜の塔 | `500682` | Non-elemental | 0 |  | [arena](arena/Star_Ridge_Tower_500682.md) |
| [Star Ridge Tower](kibo/Star_Ridge_Tower_500683.md) | 星稜の塔 | `500683` | Non-elemental | 0 |  | [arena](arena/Star_Ridge_Tower_500683.md) |
| [Star Ridge Tower](kibo/Star_Ridge_Tower_500684.md) | 星稜の塔 | `500684` | Non-elemental | 0 |  | [arena](arena/Star_Ridge_Tower_500684.md) |
| [Star Ridge Tower](kibo/Star_Ridge_Tower_500685.md) | 星稜の塔 | `500685` | Non-elemental | 0 |  | [arena](arena/Star_Ridge_Tower_500685.md) |
| [Staray](kibo/Staray.md) | メテオール | `500068` | Water Attribute | 4 | Attack | [arena](arena/Staray.md) |
| [Starmy](kibo/Starmy.md) | スターミィ | `500118` | Light | 4 | Attack | [arena](arena/Starmy.md) |
| [Starmy of the Perishing Light](kibo/Starmy_of_the_Perishing_Light.md) | 滅びゆく光のスターミィ | `500753` | Dark, Fire Attribute | 4 | Support | [arena](arena/Starmy_of_the_Perishing_Light.md) |
| [Sugarcheep](kibo/Sugarcheep.md) | 糖啾 | `500748` | Fire Attribute | 2 | Attack | [arena](arena/Sugarcheep.md) |
| [Sunya Dragon Soldier](kibo/Sunya_Dragon_Soldier.md) | スーニヤ竜兵 | `500629` | Dark | 0 |  | |
| [Sweega](kibo/Sweega.md) | スウィーガ | `500092` | Wind | 3 | Attack | [arena](arena/Sweega.md) |
| [Tana](kibo/Tana.md) | タナ | `500071` | Ice | 0 | Attack | |
| [Taurick](kibo/Taurick.md) | タウリック | `500246` | Fire Attribute | 5 | Attack | [arena](arena/Taurick.md) |
| [Teaga](kibo/Teaga.md) | ティーガ | `500255` | Ice | 5 | Attack | [arena](arena/Teaga.md) |
| [Tempest](kibo/Tempest.md) | テンペスト | `500128` | Wind | 1 | Support | [arena](arena/Tempest.md) |
| [Thundel](kibo/Thundel.md) | サンデル | `500174` | Lightning | 1 | Attack | [arena](arena/Thundel.md) |
| [Thundy](kibo/Thundy.md) | サンディ | `500173` | Lightning | 1 | Attack | [arena](arena/Thundy.md) |
| [Tidalest](kibo/Tidalest.md) | タイダレスト | `500004` | Water Attribute | 1 | Healing | [arena](arena/Tidalest.md) |
| [Titterbat](kibo/Titterbat.md) | ニャバット | `500180` | Dark | 4 | Support | [arena](arena/Titterbat.md) |
| [Trango](kibo/Trango.md) | トランゴ | `500206` | Light | 3 | Support | [arena](arena/Trango.md) |
| [Trimanda](kibo/Trimanda.md) | トリマンダ | `500041` | Earth | 5 | Attack | [arena](arena/Trimanda.md) |
| [Tsulief](kibo/Tsulief.md) | ツリィフ | `500047` | Wood Attribute | 2 | Healing | [arena](arena/Tsulief.md) |
| [Tsumo](kibo/Tsumo.md) | ツーモ | `500046` | Wood Attribute | 2 | Healing | [arena](arena/Tsumo.md) |
| [Tsurnefi](kibo/Tsurnefi.md) | ツルネフィ | `500048` | Wood Attribute | 2 | Healing | [arena](arena/Tsurnefi.md) |
| [Tushan Xiaoyu](kibo/Tushan_Xiaoyu.md) | 塗山小玉 | `500640` | Wind, Light | 0 | Support | [arena](arena/Tushan_Xiaoyu.md) |
| [Tweech](kibo/Tweech.md) | ツイーチ | `500605` | Wind | 4 | Healing | [arena](arena/Tweech.md) |
| [Udda](kibo/Udda.md) | ウッダ | `500516` | Wood Attribute | 5 | Attack | [arena](arena/Udda.md) |
| [Ur](kibo/Ur.md) | ウル | `500072` | Ice | 4 | Attack | [arena](arena/Ur.md) |
| [Ur](kibo/Ur_501017.md) | ウル | `501017` | Ice | 4 | Attack | [arena](arena/Ur_501017.md) |
| [Velvet](kibo/Velvet.md) | ベルベット | `500755` | Light, Fire Attribute | 9 | Attack | [arena](arena/Velvet.md) |
| [Vespervamp](kibo/Vespervamp.md) | ナイトフォール | `500360` | Dark, Wind | 6 | Attack | [arena](arena/Vespervamp.md) |
| [Vindest](kibo/Vindest.md) | バインデスト | `500149` | Wood Attribute | 1 | Attack | [arena](arena/Vindest.md) |
| [Vivian's Griffon](kibo/Vivians_Griffon.md) | ヴィヴィアンのグリフォン | `500638` | Wind, Light | 0 |  | |
| [Voltest](kibo/Voltest.md) | ヴォルテスト | `500175` | Lightning | 1 | Attack | [arena](arena/Voltest.md) |
| [Waokey](kibo/Waokey.md) | ワオッキー | `500130` | Lightning | 4 | Attack | [arena](arena/Waokey.md) |
| [Waver](kibo/Waver.md) | ウェイバー | `500262` | Water Attribute | 5 | One Hit | [arena](arena/Waver.md) |
| [Whoappo](kibo/Whoappo.md) | ホワッポ | `500358` | Wind, Wood Attribute | 4 | Healing | [arena](arena/Whoappo.md) |
| [Windel](kibo/Windel.md) | ウィンデル | `500127` | Wind | 1 | Support | [arena](arena/Windel.md) |
| [Windy](kibo/Windy.md) | ウィンディ | `500126` | Wind | 1 | Support | [arena](arena/Windy.md) |
| [Wingriff](kibo/Wingriff.md) | ウィングリフ | `500056` | Wind, Light | 6 | Attack | [arena](arena/Wingriff.md) |
| [Woodel](kibo/Woodel.md) | ウッデル | `500148` | Wood Attribute | 1 | Attack | [arena](arena/Woodel.md) |
| [Woody](kibo/Woody.md) | ウッディ | `500147` | Wood Attribute | 1 | Attack | [arena](arena/Woody.md) |
| [Wrathmask](kibo/Wrathmask.md) | 憤怨坊 | `500320` | Dark, Fire Attribute | 5 | Attack | [arena](arena/Wrathmask.md) |
| [Yellow Albi](kibo/Yellow_Albi.md) | イエローアルビ | `500933` | Light | 5 | Support | [arena](arena/Yellow_Albi.md) |
| [Yellowda](kibo/Yellowda.md) | イエローダ | `500932` | Light | 5 | Support | [arena](arena/Yellowda.md) |
| [Ysgar](kibo/Ysgar.md) | イースガル | `500021` | Ice | 4 | Attack | [arena](arena/Ysgar.md) |
