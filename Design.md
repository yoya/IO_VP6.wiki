[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | ファイル | 役割 |
|---|---|---|
| `IO_VP6` | `IO/VP6.php` | VP6 フレーム 1 つ。`parse()` がヘッダを読んで表示する |
| `IO_VP6_RangeCoder` | `IO/VP6/RangeCoder.php` | 範囲デコーダー。今は初期値 (`code_word`, 24 ビット) を読むだけ |
| `IO_VP6_EA` | `IO/VP6/EA.php` | EA VP6 コンテナ。`is_ea()`, `parse()`, `dump()`, `getFrames()` |
| `IO_Bit` (別パッケージ) | | バイト・ビット単位の読み込み |

`IO_Bit` はフレームのビットフィールドの読み取りと、範囲デコーダーの初期値やチャンクのサイズなどの読み取りに使います ([IO_Bit Wiki](https://github.com/yoya/IO_Bit/wiki))。

## VP6 フレームの構造

ビットは上位から読みます。複数バイトの数値はビッグエンディアンです。

| 部分 | 中身 |
|---|---|
| 先頭 1 バイト | フレームの種類 `frameType` (1 ビット。0 がキーフレーム)、量子化値 `quantizer` (6)、`separated_coeff` (1) |
| 2 バイト目 (キーフレームのみ) | サブバージョン `sub_version` (5)、`filter_header` (2)、インターレース `interlace` (1) |
| 係数の位置 (キーフレームで、`separated_coeff` が 1 か `filter_header` が 0 のとき) | 2 バイト。表示する `coeff_offset` は値 - 2 |
| 縦横の数 (キーフレームのみ) | マクロブロックの縦 `rows`、横 `cols`、表示の縦 `disp_rows`、横 `disp_cols` (各 1 バイト) |
| 範囲デコーダーの初期値 (キーフレームのみ) | `code_word` (24 ビット) |

キーフレーム以外は、先頭 1 バイトの後を読みません。

## EA VP6 コンテナの構造

チャンクの並びです。チャンクは名前 (4 バイト)、サイズ (4 バイト、リトルエンディアン、この 8 バイトを含む)、中身 が続きます。

| チャンク | 扱い |
|---|---|
| `MVhd`, `AVhd` | ヘッダ。`dump()` が中身を表示する |
| `MV0K`, `MV0F` | 映像のフレーム。`getFrames()` で返す |
| `AVP6` | アルファチャンネルがある印。`dump()` で `has_alpha` を true にする |
| `AV0K`, `AV0F` など、それ以外 | `chunks` に持つだけ |

`MVhd` と `AVhd` の中身 (24 バイト、数値はリトルエンディアン):

| 中身 | 大きさ | 表示 |
|---|---|---|
| コーデック (`vp60`) | 4 | (違えば Exception) |
| 幅、高さ | 2, 2 | `width`, `height` |
| フレーム数 | 4 | `numFrames` |
| 最大チャンクサイズ | 4 | `largest` |
| フレームレートの rate、scale | 4, 4 | `rate=<rate>/<scale>` (フレームレートは rate ÷ scale) |

`is_ea()` は先頭 4 バイトが `MVhd` か `AVP6` かで判定します。

## データの持ち方

`IO_VP6::parse()` は読んだ値を配列に残さず、その場で標準出力に表示します。`dump()` は何もしません。
プロパティには入力のデータ (`_vp6Data`) だけが残ります。

`IO_VP6_EA` は次の形で持ちます。

| プロパティ / 戻り値 | キー |
|---|---|
| `chunks` | 1 つずつ `name` (4 文字), `data` (中身。8 バイトのヘッダを除く) |
| `getFrames()` の戻り値 | 1 つずつ `Data` (`MV0K`, `MV0F` の中身) |

## parse の流れ

`IO_VP6::parse()`:

1. 先頭 1 バイトから `frameType`, `quantizer`, `separated_coeff` を読み、表示する。
2. キーフレームなら `sub_version`, `filter_header`, `interlace` を読む。`sub_version` が 8 より大きい、またはインターレースなら、STDERR にメッセージを出して戻る。
3. 必要なら `coeff_offset` を読み、縦横の数を読む。`rows` か `cols` が 0 なら、STDERR にメッセージを出して戻る。
4. `IO_VP6_RangeCoder::input()` で範囲デコーダーの初期値を読み、表示する。

`IO_VP6_EA::parse()`: 残りが 8 バイト以上ある間、チャンクを 1 つずつ読んで `chunks` に入れます。

## エラー時の挙動

- `IO_VP6::parse()` で、サブバージョンが 8 より大きい、インターレース、縦横の数が 0: STDERR にメッセージを出して読むのをやめます (例外は投げません)。
- `IO_VP6::parse()` で、データが途中で切れている: `IO_Bit_Exception` (`Exception` の子クラス)
- `IO_VP6_EA::parse()` で、チャンクのサイズが残りより大きい: `Error: too long chunk size` と `Error: failed to parse chunk` を標準出力に出し、そこで読むのをやめます。それまでのチャンクは `chunks` に残り、戻り値は true です。
- `IO_VP6_EA::parse()` で、末尾の 8 バイト未満の余りは黙って無視します。
- `IO_VP6_EA::dump()` で、`MVhd`, `AVhd` のコーデックが `vp60` でない: `Exception`

## 既知の制限

- 範囲デコーダーによる復号 (マクロブロック、動きベクトル、DCT 係数) と画像のデコードはありません。build もありません。
- キーフレーム以外は、先頭 1 バイトの値を表示するだけです。
- `IO_VP6::parse()` の結果は表示されるだけで、プロパティや戻り値では取り出せません。
- EA コンテナのアルファチャンネルのフレーム (`AV0K`, `AV0F`) は `getFrames()` で返しません。
- EA コンテナで、サイズが 8 より小さいチャンクは正しく扱えません。
- `IO_VP6_EA` の `has_alpha` は `parse()` では決まらず、`dump()` を呼んだときに設定されます。

## 参考

- https://wiki.multimedia.cx/index.php/On2_VP6
- https://wiki.multimedia.cx/index.php/Electronic_Arts_VP6
