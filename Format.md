[[Home]] > [[VP6 形式|Format]]

# VP6 形式

VP6 の動画のフレームと、それを入れる EA VP6 コンテナがどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_VP6 で読みたい人は「レベル 3」から読んでください。
IO_VP6 での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | Flash の動画やゲームの動画を見たことがある人 | VP6 とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | EA のチャンク、FLV・SWF の包み方、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | フレームヘッダのフィールド、MVhd のフィールド、識別子・版・プロファイル・符号化モード・DCT トークンの全一覧、範囲符号の中のヘッダ、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 仕様書と実装の違い、資料の誤り、上下の向き、落とし穴、脆弱性、道具、うんちく |

ffmpeg には VP6 の符号化器が無いので、例には [Flapp](https://github.com/yoya/Flapp) のテスト用に作られた VP6 の FLV (`tools/assets/video-vp6.flv`、64x48 で 8 フレーム) を使います。
`sample.vp6` は、その 8 フレームを取り出して EA VP6 コンテナに入れ直した 1295 バイトのファイルです (ffmpeg で 8 フレームとも復号できることを確かめています)。

# レベル 1: 入門

## VP6 とは

VP6 は、On2 Technologies が作った動画の圧縮方式 (コーデック) です。On2 は後に Google に買収され、同じ系統の後の世代の VP8 は WebM の動画になりました。
VP6 は次のような所で使われました。

| 使われている所 | 入れ物 |
|---|---|
| Flash Player 8 以降の動画 (`.flv`) | FLV |
| Flash のムービーに埋め込んだ動画 (`.swf`) | SWF の VideoFrame タグ |
| Electronic Arts のゲームのムービー (`.vp6`) | EA VP6 コンテナ (IO_VP6 が読む) |
| そのほか (`.avi`) | AVI (FourCC `VP60` `VP61` `VP62`) |

Flash 8 では、色の画像とは別にアルファ (透明度) を 2 本目の VP6 で運ぶ、アルファ付きの VP6 も使えるようになりました。

## 全体の形

VP6 の 1 フレームは、短いヘッダと、範囲符号 (BoolCoder) で圧縮した 1 つか 2 つの区画 (パーティション) でできています。
VP6 自体はフレームの区切りや再生時刻を持たないので、FLV や EA VP6 コンテナなどの入れ物に入れて使います。

![EA VP6 コンテナの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_VP6/images/vp6-ea.svg)

EA VP6 コンテナは、「名前 4 バイト、大きさ 4 バイト、中身」のチャンクの並びです。
先頭の `MVhd` に大きさやフレーム数があり、`MV0K` (キーフレーム) と `MV0F` (それ以外のフレーム) の中身が、それぞれ VP6 のフレーム 1 つです。

# レベル 2: 基礎

## フレームの種類

VP6 のフレームは 2 種類だけです。

- キーフレーム (I フレーム) は、ほかのフレームを参照せずに復号できます。途中から再生するときはここから始めます。
- それ以外 (P フレーム) は、直前のフレームか、「ゴールデンフレーム」(既定では最後のキーフレーム) との差分です。

MPEG の B フレームのような、後のフレームを参照するものはありません。

## EA VP6 コンテナのチャンク

チャンクの大きさは、8 バイトのチャンクヘッダを含めた値です。数はリトルエンディアン (下の桁のバイトが先) です。

| 名前 | 内容 | IO_VP6 |
|---|---|---|
| `MVhd` | 映像のヘッダ (レベル 3) | `dump()` が表示する |
| `MV0K` | キーフレーム | `getFrames()` で返す |
| `MV0F` | それ以外のフレーム | `getFrames()` で返す |
| `AVP6` | アルファ付きのファイルの先頭に置く | `parse()` で `has_alpha` を true にする |
| `AVhd` `AV0K` `AV0F` | アルファの面のヘッダとフレーム | `AVhd` は `dump()` が表示する。フレームは `getFrames(true)` で返す |

## FLV と SWF での包み方

![FLV と SWF の中の VP6 フレーム](https://raw.githubusercontent.com/wiki/yoya/IO_VP6/images/vp6-flv.svg)

FLV のビデオタグでは、先頭 1 バイトの下位 4 ビット (CodecID) が 4 なら VP6、5 ならアルファ付き VP6 です。
その後の 1 バイトは切り取り量で、上位 4 ビットを幅から、下位 4 ビットを高さから引いた大きさで表示します。VP6 は 16 画素単位の大きさでしか符号化できないので、半端な大きさの動画はこれで表します。
SWF の VideoFrame タグでは、この切り取り量のバイトがありません。

## 実際のバイト列

`sample.vp6` を `xxd` で見ると、先頭は次のとおりです。

```
00000000: 4d56 6864 2000 0000 7670 3630 4000 3000  MVhd ...vp60@.0.
00000010: 0800 0000 e100 0000 0c00 0000 0100 0000  ................
00000020: 4d56 304b da00 0000 5846 0304 0304 226a  MV0K....XF...."j
00000030: e828 3800 2072 e7f6 eba0 3ccb e41b 1b25  .(8. r....<....%
```

- 0 バイト目から `MVhd` のチャンクで、大きさは `20 00 00 00` (32) です。中身はコーデック `vp60`、幅 `40 00` (64)、高さ `30 00` (48)、フレーム数 8、最大のチャンクの大きさ `e1 00 00 00` (225)、フレームレートの `0c 00 00 00` (12) と `01 00 00 00` (1) です。
- 32 (0x20) バイト目から `MV0K` のチャンクで、大きさは `da 00 00 00` (218)、中身は 210 バイトの VP6 キーフレームです。
- 40 (0x28) バイト目の `58 46 03 04 03 04` が VP6 フレームのヘッダで、`22 6a e8` からが範囲符号で圧縮した部分です。

元の FLV では、同じフレームがビデオタグの中に `14 24` に続いて入っています。

```
00000010: d400 0000 0000 0000 1424 5846 0304 0304  .........$XF....
```

## IO_VP6 で見る

`sample/vp6dump.php` は、EA VP6 コンテナならチャンクを表示し、続けて映像のフレームを 1 つずつ VP6 として読みます ([[利用方|Usage]] の「ダンプする」)。

```
% php sample/vp6dump.php -f sample.vp6
--- EA container
## name:MVhd len:24
MVhd: width:64 height:48 numFrames:8 largest:225 rate=12/1
## name:MV0K len:210
## name:MV0F len:143
(中略)
--- VP6 code
[0]
frameType:0 quantizer:44 separated_coeff:0
sub_version:8 filter_header:3 interlace:0
rows:3 cols:4 disp_rows:3 disp_cols:4
range_decoder (code_word:0x226ae8)
[1]
frameType:1 quantizer:44 separated_coeff:0
(以下略)
```

`len` は 8 バイトのチャンクヘッダを除いた中身の大きさです。`rate=12/1` は 12 fps です (レベル 3 の「MVhd」)。

# レベル 3: 詳細

## フレームヘッダ

![VP6 フレームの先頭のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_VP6/images/vp6-header.svg)

どのフレームも、先頭の 1 バイトは同じ形です。ビットは上位から読みます。

| ビット | 仕様書の名前 | 内容 | IO_VP6 の表示 |
|---|---|---|---|
| 1 | `FrameType` | 0: キーフレーム、1: それ以外 | `frameType` |
| 6 | `DctQMask` | 量子化値 (0〜63。63 がいちばん細かい) | `quantizer` |
| 1 | `MultiStream` | 0: 区画が 1 つ、1: 区画が 2 つ | `separated_coeff` |

キーフレームでは、続けて次のものがあります。

| 大きさ | 仕様書の名前 | 内容 | IO_VP6 の表示 |
|---|---|---|---|
| 5 ビット | `Vp3VersionNo` | 版。6: VP6.0、7: VP6.1、8: VP6.2 | `sub_version` |
| 2 ビット | `VpProfile` | プロファイル。0: Simple、3: Advanced (1, 2 は未定義) | `filter_header` |
| 1 ビット | (予約) | 予約。ffmpeg と IO_VP6 はインターレースのフラグとして扱う | `interlace` |
| 2 バイト | `Buff2Offset` | 2 つ目の区画の位置。`MultiStream` が 1 か、Simple のときだけある | `coeff_offset` (値 − 2) |
| 1 バイト | | 符号化した縦のマクロブロック (16x16 画素) の数 | `rows` |
| 1 バイト | | 横のマクロブロックの数 | `cols` |
| 1 バイト | | 表示する縦のマクロブロックの数 | `disp_rows` |
| 1 バイト | | 表示する横のマクロブロックの数 | `disp_cols` |

この後から範囲符号で符号化した部分が始まります。範囲復号器は最初に 3 バイト (24 ビット) を読むので、IO_VP6 はそれを `code_word` として表示します。
範囲符号の中には、拡大縮小の方法、補間フィルタの選び方、2 つ目の区画を Huffman 符号にするか (`UseHuffman`) などが続きますが、IO_VP6 はここまでしか読みません。

キーフレームでないときは、先頭 1 バイトの後に、`MultiStream` が 1 か Simple のときだけ 2 バイトの `Buff2Offset` があり、すぐ範囲符号の部分になります。IO_VP6 は先頭 1 バイトだけを表示します。

## プロファイルと区画

| | Simple | Advanced |
|---|---|---|
| 2 つ目の区画 | 必ず使う | 使っても使わなくてもよい |
| ループフィルタ、バイキュービック補間 | 使わない | 使える |

1 つ目の区画には、マクロブロックの種類や動きベクトルが、いつも範囲符号で入ります。2 つ目の区画には DCT 係数が入り、範囲符号か Huffman 符号のどちらかを使います。

## MVhd

`MVhd` (と `AVhd`) の中身は 24 バイトで、数はリトルエンディアンです。

| 位置 | 大きさ | 内容 | IO_VP6 の表示 |
|---|---|---|---|
| 0 | 4 | コーデック (`vp60`) | (違えば `Exception`) |
| 4 | 2 | 幅 | `width` |
| 6 | 2 | 高さ | `height` |
| 8 | 4 | フレーム数 | `numFrames` |
| 12 | 4 | 最大のチャンクの大きさ | `largest` |
| 16 | 4 | フレームレートの rate (1 秒あたりの刻みの数) | `rate=` の分子 |
| 20 | 4 | フレームレートの scale | `rate=` の分母 |

フレームレートは rate ÷ scale です。`sample.vp6` は 12 と 1 なので 12 fps で、ffmpeg (`ffprobe`) も 12 fps と読みます。
IO_VP6 は `rate=<16 バイト目>/<20 バイト目>` と表示するので、`sample.vp6` は `rate=12/1` です。
MultimediaWiki は 16 バイト目を「denominator, rate」、20 バイト目を「numerator, scale」と書いています。1 刻みの時間 (scale ÷ rate 秒) の分母・分子という意味で、ffmpeg も 16 バイト目をタイムベースの分母として読みます。

## VP6 を表す識別子の全一覧

入れ物ごとに、VP6 を表す値は次のとおりです。

| 入れ物 | 値 | 意味 | 出典 | IO_VP6 |
|---|---|---|---|---|
| FLV (VideoTagHeader の CodecID、4 ビット) | 2 | Sorenson H.263 | FLV 仕様 10.1 版 | 扱わない |
| | 3 | Screen video | 同 | 扱わない |
| | 4 | On2 VP6 | 同 | 中身のフレームは読める (切り取り量の 1 バイトは除いて渡す) |
| | 5 | On2 VP6 with alpha channel | 同 | 同上 (アルファの位置 3 バイトも除く) |
| | 6 | Screen video version 2 | 同 | 扱わない |
| | 7 | AVC | 同 | 扱わない |
| SWF (DefineVideoStream の CodecID、1 バイト) | 4 | VP6 (SWF 8 以降) | SWF 仕様 19 版 | 同上 |
| | 5 | VP6 video with alpha channel (SWF 8 以降) | 同 | 同上 |
| F4V の media type | `VP6F` `VP6A` `VP60` `VP61` `VP62` | On2 VP6 | FLV 仕様 10.1 版 | 扱わない |
| AVI の FourCC | `VP60` `VP61` `VP62` | VP6 (ffmpeg のコーデック名 `vp6`。上下が逆) | ffmpeg `riff.c` | 扱わない |
| | `VP6F` `FLV4` | VP6 の Flash 版 (`vp6f`) | 同 | 扱わない |
| | `VP6A` | アルファ付き (`vp6a`) | 同 | 扱わない |
| EA のチャンク | `MVhd` `MV0K` `MV0F` | 映像のヘッダ、キーフレーム、それ以外のフレーム | ffmpeg `electronicarts.c`、MultimediaWiki | 読む |
| | `AVhd` `AV0K` `AV0F` | アルファの面のヘッダとフレーム | ffmpeg `electronicarts.c` | 読む (`getFrames(true)`) |
| | `AVP6` | アルファ付きのファイルの先頭 | 同 | `has_alpha` にする |
| `MVhd` の先頭 4 バイト | `vp60` | コーデック | IO_VP6 | これ以外は `Exception` |

EA のファイルには VP6 以外の映像 (`kVGT`、`MADk`、`MPCh`、`MVIh` などで始まるもの) もあり、ffmpeg は同じ demuxer (`electronicarts.c`) で扱います。IO_VP6 が EA VP6 コンテナと見なすのは、先頭が `MVhd` か `AVP6` のものだけです。

## 版とプロファイル

キーフレームの 2 バイト目の値です。

| 欄 | 値 | 仕様書の意味 | ffmpeg | IO_VP6 |
|---|---|---|---|---|
| `Vp3VersionNo` (5 ビット) | 0〜5 | 定義なし | 読む (8 より大きいかだけを見る) | 読む |
| | 6 | VP6.0 | 読む | 読む |
| | 7 | VP6.1 | 読む | 読む |
| | 8 | VP6.2。`PredictionFilterAlpha` などの欄が増える | 読む | 読む |
| | 9〜31 | 定義なし | 不正として捨てる | 読むのをやめる |
| `VpProfile` (2 ビット) | 0 | Simple。2 つ目の区画を必ず使い、ループフィルタとバイキュービック補間を使わない | `filter_header` が 0 | `filter_header:0` |
| | 1, 2 | 定義なし | 0 でない値として Advanced と同じに扱う | そのまま表示 |
| | 3 | Advanced | 0 でない値 (ffmpeg はビットを動かさず `buf[1] & 0x06` で持つので 6) | `filter_header:3` |
| 予約 (1 ビット) | 0 | 仕様書は「いつも 0、意味は無いが読み飛ばす」 | 1 ならインターレース | 1 なら読むのをやめる |

MultimediaWiki の On2 VP6 のページは、この版の値を「6 = VP60/61、7 = VP60 (Electronic Arts)、8 = VP62」と書いていて、仕様書 (6, 7, 8 がそれぞれ VP6.0, VP6.1, VP6.2) と違います。同じページは、先頭バイトの最下位ビット (仕様書の `MultiStream`) を「0 = VP61/62、1 = VP60」の印としています。このページは仕様書の名前に従います。

`tests/data/key_coeff.vp6` は版 6 (VP6.0) で、2 バイト目は `36` です。`key_nofilter.vp6` は版 0 で、IO_VP6 も ffmpeg も拒まずに読み進めます。

![キーフレームの区画の並び](https://raw.githubusercontent.com/wiki/yoya/IO_VP6/images/vp6-partitions.svg)

```
% php sample/vp6dump.php -f tests/data/key_coeff.vp6
--- EA container
--- VP6 code
[0]
frameType:0 quantizer:63 separated_coeff:1
sub_version:6 filter_header:3 interlace:0
coeff_offset:14
rows:1 cols:1 disp_rows:1 disp_cols:1
range_decoder (code_word:0xffffff)
```

## 範囲符号の中のヘッダ

ヘッダの残りは、1 つ目の区画の範囲符号 (BoolCoder) の中にあります。`b(n)` は確率 1/2 で符号化した n ビットです (仕様書の Table 1〜3)。IO_VP6 はここを読みません。

| フレーム | 欄 | 大きさ | 現れる条件 | 内容 |
|---|---|---|---|---|
| キー | `ScalingMode` | b(2) | いつも | 表示の大きさへの拡大縮小の方法。仕様書は MAINTAIN_ASPECT_RATIO、SCALE_TO_FIT、CENTER、OTHER の 4 つを挙げるが、値との対応は書いていない。ffmpeg は読み捨てる |
| それ以外 | `RefreshGoldenFrame` | b(1) | いつも | 1 なら、このフレームを新しいゴールデンフレームにする |
| それ以外 | `UseLoopFilter` | b(1) | Advanced | 1 ならループフィルタを使う |
| それ以外 | `LoopFilterSelector` | b(1) | `UseLoopFilter` が 1 | 0 基本のフィルタ、1 デリンギング付き。仕様書は 1 を定義しておらず、0 にしなければならないとしている |
| 両方 | `AutoSelectPMFlag` | b(1) | Advanced (それ以外のフレームでは、さらに VP6.2 のとき) | 1 なら補間フィルタを自動で選ぶ |
| 両方 | `PredictionFilterVarThresh` | b(5) | `AutoSelectPMFlag` が 1 | 分散のしきい値。0 ならいつもバイキュービック |
| 両方 | `PredictionFilterMvSizeThresh` | b(3) | `AutoSelectPMFlag` が 1 | 動きベクトルの大きさのしきい値。(1 << (値 − 1)) 画素まで |
| 両方 | `BiCubicOrBiLinearFiltFlag` | b(1) | `AutoSelectPMFlag` が 0 | 0 バイリニア、1 バイキュービック |
| 両方 | `PredictionFilterAlpha` | b(4) | VP6.2 | バイキュービックのフィルタ係数の表の番号 |
| 両方 | `UseHuffman` | b(1) | いつも | 2 つ目の区画の符号。0 BoolCoder、1 Huffman |

ffmpeg は、版が 8 未満のとき分散のしきい値を 5 ビット左に動かし、`PredictionFilterAlpha` が無いときは 16 番の係数を使います。

## 符号化モードの全一覧

![マクロブロックの 10 の符号化モード](https://raw.githubusercontent.com/wiki/yoya/IO_VP6/images/vp6-mb-modes.svg)

キーフレームでないフレームでは、マクロブロック (輝度 16x16 と色差 8x8 が 2 つ。YUV 4:2:0) ごとに次の 10 のモードのどれかを送ります。番号は ffmpeg の `VP56mb` の値で、仕様書の Table 4 の並びと同じです。

| 番号 | 仕様書の名前 | 予測に使うフレーム | 動きベクトル |
|---|---|---|---|
| 0 | `CODE_INTER_NO_MV` | 直前のフレーム | (0,0) |
| 1 | `CODE_INTRA` | なし | なし |
| 2 | `CODE_INTER_PLUS_MV` | 直前のフレーム | 新しく送る |
| 3 | `CODE_INTER_NEAREST_MV` | 直前のフレーム | Nearest のブロックと同じ |
| 4 | `CODE_INTER_NEAR_MV` | 直前のフレーム | Near のブロックと同じ |
| 5 | `CODE_USING_GOLDEN` | ゴールデンフレーム | (0,0) |
| 6 | `CODE_GOLDEN_MV` | ゴールデンフレーム | 新しく送る |
| 7 | `CODE_INTER_FOURMV` | 直前のフレーム | 輝度の 4 つの 8x8 ブロックごと |
| 8 | `CODE_GOLD_NEAREST_MV` | ゴールデンフレーム | Nearest のブロックと同じ |
| 9 | `CODE_GOLD_NEAR_MV` | ゴールデンフレーム | Near のブロックと同じ |

キーフレームではどのマクロブロックも `CODE_INTRA` なので、モードは送りません。ゴールデンフレームは、既定では最後に復号したキーフレームで、`RefreshGoldenFrame` が 1 のフレームで入れ替わります。MultimediaWiki は、ゴールデンフレームを「bookmarked frame」と呼んでいます。

## DCT トークンの全一覧

![DCT 係数のトークン](https://raw.githubusercontent.com/wiki/yoya/IO_VP6/images/vp6-tokens.svg)

量子化した DCT 係数 (12 ビットと符号、−2048〜2047) は、次の 12 のトークンで表します (仕様書の Table 18)。Extra Bits は大きさの上位ビットから送り、最後の 1 ビットが符号です。

| 番号 | トークン | 値の絶対値 | Extra Bits (符号を含む) | BoolCoder での Extra Bits の確率 |
|---|---|---|---|---|
| 0 | `ZERO_TOKEN` | 0 | 0 | |
| 1 | `ONE_TOKEN` | 1 | 1 | B(128) |
| 2 | `TWO_TOKEN` | 2 | 1 | B(128) |
| 3 | `THREE_TOKEN` | 3 | 1 | B(128) |
| 4 | `FOUR_TOKEN` | 4 | 1 | B(128) |
| 5 | `DCT_VAL_CATEGORY1` | 5〜6 | 2 | B(159), B(128) |
| 6 | `DCT_VAL_CATEGORY2` | 7〜10 | 3 | B(165), B(145), B(128) |
| 7 | `DCT_VAL_CATEGORY3` | 11〜18 | 4 | B(173), B(148), B(140), B(128) |
| 8 | `DCT_VAL_CATEGORY4` | 19〜34 | 5 | B(176), B(155), B(140), B(135), B(128) |
| 9 | `DCT_VAL_CATEGORY5` | 35〜66 | 6 | B(180), B(157), B(141), B(134), B(130), B(128) |
| 10 | `DCT_VAL_CATEGORY6` | 67〜2114 | 12 | B(254), B(254), B(243), B(230), B(196), B(177), B(153), B(140), B(133), B(129), B(128) |
| 11 | `DCT_EOB_TOKEN` | (値なし) | | |

ffmpeg の `ff_vp56_coeff_bias` (`0, 1, 2, 3, 4, 5, 7, 11, 19, 35, 67`) は、この表の最小値の列と同じです。Huffman で符号化するときは、Extra Bits を確率なしの生のビットで送ります。

ZERO と EOB は、場所と符号によって次のように意味が増えます (仕様書の Table 19)。

| トークン | 場所 | 意味 |
|---|---|---|
| ZERO | DC (BoolCoder) | この係数が 0 |
| ZERO | DC (Huffman) | この係数が 0。Extra Bits で、同じ面 (plane) の続くブロックのうち DC が 0 のものの数 (ラン) も表す |
| ZERO | AC | この係数が 0。Extra Bits で、走査順に続く 0 の係数の数も表す |
| EOB | DC | 使えない |
| EOB | 最初の AC (Huffman) | このブロックの AC がすべて 0。Extra Bits で、同じ面の続くブロックのうち AC がすべて 0 のものの数も表す |
| EOB | それ以外の AC | この係数と、走査順でその後の係数がすべて 0 |

## 特別な値

| 値 | 意味 |
|---|---|
| 先頭ビット 0 | キーフレーム。ffmpeg と IO_VP6 は最上位ビット (`buf[0] & 0x80`) で見分ける |
| `DctQMask` 63 | いちばん細かい量子化。0 がいちばん粗い (64 段) |
| `Vp3VersionNo` 6, 7, 8 | VP6.0、VP6.1、VP6.2。8 より大きい値は ffmpeg と IO_VP6 が拒む |
| `VpProfile` 0 | Simple。このときは `MultiStream` が 0 でも `Buff2Offset` がある |
| `Buff2Offset` | フレームの先頭から 2 つ目の区画までのバイト数。ビッグエンディアン。ffmpeg は読み進めた 2 バイト分を引いた値を持ち、IO_VP6 も 2 を引いた値を `coeff_offset` に入れる |
| 縦横の数 0 | 不正。ffmpeg は `Invalid size` で拒み、IO_VP6 は範囲復号器の初期値を読まずにやめる |
| 範囲復号器の初期値 | ffmpeg は 3 バイト (24 ビット、ビッグエンディアン) を読んでから始める。MultimediaWiki は最初の 2 バイトを読み、範囲を 0xff00 から始める書き方 |
| ノードの確率 0 | 禁止。確率は 1〜255 (255 がほぼ 1) |
| EA のチャンクの大きさ < 8 | 不正。ffmpeg も IO_VP6 もそこで止まる |
| `MVhd` の rate・scale が 0 以下 | ffmpeg は `Timebase is invalid` で拒む。IO_VP6 は表示するだけ |
| アルファの位置 (`OffsetToAlpha`) | 3 バイト、ビッグエンディアン。FLV では切り取り量の後、SWF ではパケットの先頭 |

# レベル 4: 実務

## 仕様どおりの読み方

1. 入れ物からフレームを 1 つ取り出す (FLV なら切り取り量のバイトを除く)。
2. 先頭 1 バイトでキーフレームかどうかを見る。最初のフレームはキーフレームでなければ復号できない。
3. キーフレームなら版・プロファイル・大きさを読み、大きさが変わっていれば復号器を作り直す。
4. 範囲符号の部分を復号する。2 つ目の区画があれば、`Buff2Offset` の位置から別に読む。

IO_VP6 は 1〜3 と、範囲復号器の初期値の読み込みまでを行います。範囲符号の復号と画像の復号はしません ([[設計|Design]] の「既知の制限」)。

## 仕様書と実装の違い

On2 は 2006 年 8 月付けの「VP6 Bitstream & Decoder Specification」(1.02 版) を作っています。MultimediaWiki の On2 VP6 のページから辿れますが、仕様書自身に「COMPANY CONFIDENTIAL」とあり、MultimediaWiki も不完全と書いています。
実際のデータは、ffmpeg の復号器 (`libavcodec/vp6.c`) の読み方に合っています。

- 仕様書の表は、縦横の数を 8x8 ブロック単位の範囲符号 (`b(8)`) としていますが、ffmpeg と実際のデータでは、範囲符号の前に置いた生の 1 バイトずつで、16x16 のマクロブロック単位です。`sample.vp6` の `03 04` は 48x64 画素です。
- 仕様書では予約のビットを、ffmpeg はインターレースのフラグとして使います。IO_VP6 はインターレースのフレームを読みません。
- ffmpeg は `Vp3VersionNo` が 8 より大きいフレームを不正とし、IO_VP6 も同じく読むのをやめます。8 以下なら、定義の無い 0〜5 もどちらも拒みません。
- `Buff2Offset` は、仕様書の表では「`MultiStream` が 1 か Simple のとき」にあるとし、同じ節の説明文では「`MultiStream` が 2 つの区画を示すときだけ」としていて、仕様書の中で食い違っています。ffmpeg と IO_VP6 は表の条件で読みます。
- EA のチャンクの大きさは、ffmpeg ではビッグエンディアンのファイルも読めます (最初のチャンクの大きさをバイト順を入れ替えた値と比べて決める)。IO_VP6 はリトルエンディアンだけを読みます。
- MultimediaWiki は `MVhd` の先頭 4 バイトを「無視される。`VP60` のこともある」としていて、ffmpeg も読み飛ばします。IO_VP6 は `vp60` (小文字) でなければ `Exception` にします (`tests/data/ea_badcodec.vp6` は `vp61`)。

## 資料の誤り

- 仕様書の Table 18 の後の説明は、Extra Bits の確率を「table 1 の最後の列」と書いていますが、その列があるのは Table 18 です。
- 仕様書の Table 19 には「( see figure x)」と、図の番号が埋まっていない箇所が 2 つあります。
- 仕様書の `DCT_VAL_CATEGORY6` は Extra Bits が 12 ビットなのに、確率は 11 個しか並んでいません。
- SWF 仕様 19 版は、VP6 の色を「YUV 4:2:2」で持つと書いていますが、VP6 の仕様書は YUV 4:2:0 とし、ffmpeg も 4:2:0 (`yuv420p`) で出力します。
- SWF 仕様 19 版は、VP6 の節の冒頭で「SWF 6 以降」が VP6 に対応するとし、DefineVideoStream の CodecID の欄では 4 と 5 を「SWF 8 以降だけ」としています。
- SWF 仕様 19 版の `VerticalAdjustment` の説明は、高さから引くのに「rightmost pixels」が切られると書いています (`HorizontalAdjustment` の説明の写し)。

## 上下の向き

ffmpeg は、FLV の中の VP6 (`vp6f`) と、EA や AVI の中の VP6 (`vp6`) とで、画像の上下を逆に並べます。向きはフレームのデータには無く、入れ物で決まります。
同じフレームのデータを FLV と EA VP6 コンテナの両方に入れて ffmpeg で復号すると、上下が逆の画像になります (`sample.vp6` で確かめました)。

## アルファ付き VP6

色の画像と、アルファを Y にした画像を、別々の VP6 で符号化します。FLV と SWF では 1 つのタグに「アルファの位置 (3 バイト)、色のフレーム、アルファのフレーム」の順に入れます。
SWF の仕様書には、色の側のキーフレームの所では、アルファの側もキーフレームにしなければならないとあります。

## よくある落とし穴

- FLV から取り出したデータの先頭 1 バイトは切り取り量で、VP6 のフレームではありません。IO_VP6 に渡すときは除きます。
- ヘッダの縦横は 16 画素単位です。表示する大きさは、FLV の切り取り量や、入れ物の幅・高さで決まります。
- Simple のストリームや `MultiStream` が 1 のストリームでは、キーフレームでないフレームにも `Buff2Offset` があります。前のキーフレームのプロファイルを覚えておく必要があります。
- EA のチャンクの大きさは、チャンクヘッダの 8 バイトを含みます。8 より小さい値は不正です (IO_VP6 はそこで読むのをやめ、それまでのチャンクだけを返します)。
- `MVhd` のフレームレートの 2 つの値は「時間の単位の分母・分子」と呼ばれることがあり、フレームレートの分母・分子と取り違えやすい値です。30 fps のファイルなら 16 バイト目が 30、20 バイト目が 1 です。

## 安全

VP6 のデータを読むプログラムでは、次の点に気を付けます。

- EA のチャンクの大きさ、FLV のアルファの位置、`Buff2Offset` が、残りのデータを超えないかを確かめます。
- 縦横の数の 0 や大きな値をそのまま画像の確保に使わないようにします (ffmpeg も IO_VP6 も 0 を拒みます)。
- 途中から始まるデータでは、キーフレームより前の差分フレームは、参照する画像が無いので捨てます。

## 脆弱性

VP6 の復号器には、細工したデータで範囲外を読み書きする脆弱性が報告されています。

| CVE | 対象 | 内容 |
|---|---|---|
| [CVE-2010-1523](https://nvd.nist.gov/vuln/detail/CVE-2010-1523) | Winamp の VP6 コーデック (`vp6.w5s`)、5.59 Beta build 3033 より前 | ヒープのバッファオーバーフロー。細工した VP6 のファイルやストリームで任意のコードを実行されうる |
| [CVE-2011-4353](https://nvd.nist.gov/vuln/detail/CVE-2011-4353) | FFmpeg 0.8.8 より前などと Libav の `vp5_parse_coeff`、`vp6_parse_coeff` など | 細工した VP5・VP6 のストリームで範囲外を読み、サービス不能になる |

IO_VP6 は範囲符号の中を読まないので、これらの関数に当たる処理はありません。

## 道具

| 道具 | 使い方 |
|---|---|
| `ffprobe -show_streams in.flv` | コーデック (`vp6f` `vp6a` `vp6`)、大きさ、フレームレート |
| `ffprobe -show_packets in.vp6` | フレームごとの大きさとキーフレームかどうか |
| `ffmpeg -i in.vp6 out.y4m` | 復号する (VP6 の符号化はできない) |
| `xxd in.vp6` | バイト列をそのまま見る |
| `php sample/vp6dump.php -f in.vp6` | IO_VP6 でチャンクとフレームのヘッダを出す (`-h` でバイト列も) |

## 係数パーティションの位置欄が現れる二つの条件

キーフレームの先頭 2 バイトを読んだ後、`separated_coeff` が立っているとき、または `filter_header == 0` のときは、次に 16 ビットのビッグエンディアンのオフセット欄 (`Buff2Offset`) が入ります。`key_coeff.vp6` の格納値は `00 10` です。`key_nofilter.vp6` は後者の条件に当たり、格納値は `01 02` です。先頭 2 バイト分を引いた値は、それぞれ 14 と 256 です。

判定を `separated_coeff` の側だけにすると、後者では `01 02` をマクロブロックの行数・列数として読んでしまいます。同じライブラリが扱う EA コンテナのチャンクの大きさはリトルエンディアンですが、この欄はビッグエンディアンです。外側のバイト順を引き継がないようにします。

[テストデータ生成コード](https://github.com/yoya/IO_VP6/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_VP6/blob/master/tests/run.php)

## うんちく

- SWF 仕様は VP6 を「On2 Truemotion VP6」と呼び、再生できるのは Flash Player 8 以降としています。
- 仕様書の版の欄の名前は、VP6 なのに `Vp3VersionNo` です。MultimediaWiki によれば、VP6 の逆 DCT も VP3 と同じか、少し変えたものです。
- アルファ付き VP6 では、2 本目のストリームの Y にアルファを入れ、U と V は 0 にします。復号するときも 2 本目の U と V は使いません (SWF 仕様)。
- MultimediaWiki によれば、初期のオープンソースの実装 libvp62 は、On2 の著作権侵害の主張を受けて表から消えました。
- SWF の DefineVideoStream の `VideoFlagsDeblocking` は、0 パケットの値に従う、1 オフ、2 レベル 1、3〜5 は VP6 だけのレベル 2〜4 (デリンギング付きを含む)、6, 7 予約、の 3 ビットです。

## 仕様

- On2 Technologies「VP6 Bitstream & Decoder Specification」1.02 版、2006 年 8 月 17 日 ([MultimediaWiki のミラー](http://multimedia.cx/mirror/vp6_format.pdf))。Table 1〜4, 18, 19 と 4〜7 章で確かめた
- [On2 VP6](https://wiki.multimedia.cx/index.php/On2_VP6) (MultimediaWiki。On2 の仕様書へのリンクもある)
- [Electronic Arts VP6](https://wiki.multimedia.cx/index.php/Electronic_Arts_VP6) (MultimediaWiki。`MVhd` など)
- SWF File Format Specification 19 版 (Adobe。「On2 Truemotion VP6 bitstream format」の節に FLV・SWF での包み方)
- Video File Format Specification 10 版 (Adobe。FLV の CodecID。このページの CodecID と F4V の sample entry は 10.1 版で確かめた)
- ffmpeg の `libavcodec/vp6.c` と `libavformat/electronicarts.c` (このページで確かめたのは e061d2c の版。ほかに `libavcodec/vp56.c`、`vp56.h`、`vp56data.c`、`vpx_rac.c`、`libavformat/riff.c`、`flvdec.c`)
- [NVD](https://nvd.nist.gov/) (CVE の内容)
