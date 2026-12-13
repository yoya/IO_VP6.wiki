[[Home]] > [[機能|API]]

# 機能

プロパティとメソッドの一覧です。データの構造は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_VP6

| メソッド | 内容 |
|---|---|
| `parse($vp6Data, $opts = array())` | VP6 フレーム 1 つのヘッダを読み、標準出力に表示する。戻り値は無い。サブバージョンが 8 より大きい、インターレース、縦横の数が 0 のときは STDERR にメッセージを出して戻る。データが途中で切れているときは `IO_Bit_Exception`。`$opts` は使わない |
| `dump($opts = array())` | `$opts['hexdump']` が真なら、`parse()` が読んだヘッダのバイト列を 16 進ダンプで表示する。それ以外は何もしない |
| `build($opts = array())` | ヘッダのプロパティを `parse()` が読むのと同じ条件で書き、そのあとにフレームの残りを読んだときのまま書いて、バイト列を返す。`parse()` が例外で終わっていたとき、書くのに要る値が null のときは `Exception` |

| プロパティ | 内容 |
|---|---|
| `frameType`, `quantizer`, `separated_coeff` | 先頭 1 バイトの値 |
| `sub_version`, `filter_header`, `interlace`, `coeff_offset`, `rows`, `cols`, `disp_rows`, `disp_cols`, `code_word` | キーフレームのヘッダの値 ([[設計|Design]] の「VP6 フレームの構造」)。読まなかった値は null。`coeff_offset` は表示と同じく値 - 2 |
| `_vp6Data` | `parse()` に渡したデータ |
| `_headerBits` | `parse()` が読んだヘッダのビット数。`parse()` が例外で終わると null |

## IO_VP6_EA

| メソッド | 内容 |
|---|---|
| `IO_VP6_EA::is_ea($eaData)` (static) | 先頭 4 バイトが `MVhd` か `AVP6` なら true |
| `parse($eaData)` | チャンクに分けて `chunks` に入れる。true を返す。サイズが残りより大きいチャンクがあると、標準出力にエラーを出してそこでやめる。サイズが 8 より小さいチャンクがあると、メッセージを出さずにそこでやめる。`AVP6` があれば `has_alpha` を true にする |
| `dump($opts = [])` | チャンクごとに `## name:<名前> len:<長さ>` を表示し、`MVhd`, `AVhd` の中身を表示する。コーデックが `vp60` でなければ `Exception`。`$opts['hexdump']` が真なら、各チャンクのバイト列 (8 バイトのヘッダと中身) も 16 進ダンプで表示する (配列でない引数は無視する) |
| `build($opts = [])` | `chunks` を、サイズを中身から計算し直して書き、最後のチャンクの後ろのバイト列もそのまま書いて、バイト列を返す。`parse()` が長すぎるチャンクで止まったとき、サイズが 8 より小さいチャンクがあったとき、名前が 4 バイトでないときは `Exception` |
| `getFrames($alpha = false)` | 映像のフレーム (`MV0K`, `MV0F`) を、中身を `Data` に入れた配列で返す。`$alpha` が真なら、アルファチャンネルのフレーム (`AV0K`, `AV0F`) を返す |
| `parseChunk($bit)` | `IO_Bit` からチャンクを 1 つ読み、`name` と `data` の配列を返す。サイズが 8 より小さいとき、残りより大きいときは false (`parse()` が使う) |

| プロパティ | 内容 |
|---|---|
| `chunks` | チャンクの配列。1 つずつ `name`, `data` |
| `eaData` | `parse()` に渡したデータ |
| `has_alpha` | アルファチャンネルがあるか。初期値 false で、`parse()` で設定される |
| `_trailing` | 最後のチャンクの後ろの、8 バイト未満のバイト列 |

## IO_VP6_RangeCoder

| メソッド | 内容 |
|---|---|
| `input($bit)` | `IO_Bit` から 24 ビット読み、`code_word` に入れて返す |
| `getBits($n)` | 未実装 (何もせず null を返す) |

| プロパティ | 内容 |
|---|---|
| `code_word` | 範囲デコーダーの初期値 |

## サンプル

| スクリプト | 内容 |
|---|---|
| `sample/vp6dump.php [-h] -f <vp6_file>` | チャンクとフレームのヘッダを表示する。`-h` でバイト列の 16 進ダンプも出す。`-f -` で標準入力から読む |
| `sample/vp6rebuild.php -f <vp6_file>` | 読んで `build()` した結果を標準出力に書く (EA コンテナなら `IO_VP6_EA`、そうでなければ `IO_VP6`)。`-f -` で標準入力から読む。例外のときはメッセージを STDERR に出して終了コード 1 |
