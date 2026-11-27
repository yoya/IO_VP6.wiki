[[Home]] > [[機能|API]]

# 機能

プロパティとメソッドの一覧です。データの構造は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_VP6

| メソッド | 内容 |
|---|---|
| `parse($vp6Data, $opts = array())` | VP6 フレーム 1 つのヘッダを読み、標準出力に表示する。戻り値は無い。サブバージョンが 8 より大きい、インターレース、縦横の数が 0 のときは STDERR にメッセージを出して戻る。データが途中で切れているときは `IO_Bit_Exception`。`$opts` は使わない |
| `dump($opts = array())` | 何もしない |
| `build($opts = array())` | 未実装。STDERR に `build: not implemented yet.` を出す |

| プロパティ | 内容 |
|---|---|
| `_vp6Data` | `parse()` に渡したデータ |

## IO_VP6_EA

| メソッド | 内容 |
|---|---|
| `IO_VP6_EA::is_ea($eaData)` (static) | 先頭 4 バイトが `MVhd` か `AVP6` なら true |
| `parse($eaData)` | チャンクに分けて `chunks` に入れる。true を返す。サイズが残りより大きいチャンクがあると、標準出力にエラーを出してそこでやめる |
| `dump()` | チャンクごとに `## name:<名前> len:<長さ>` を表示し、`MVhd`, `AVhd` の中身を表示する。コーデックが `vp60` でなければ `Exception`。`AVP6` があれば `has_alpha` を true にする |
| `getFrames()` | 映像のフレーム (`MV0K`, `MV0F`) を、中身を `Data` に入れた配列で返す |
| `parseChunk($bit)` | `IO_Bit` からチャンクを 1 つ読み、`name` と `data` の配列を返す。サイズが残りより大きいときは false (`parse()` が使う) |

| プロパティ | 内容 |
|---|---|
| `chunks` | チャンクの配列。1 つずつ `name`, `data` |
| `eaData` | `parse()` に渡したデータ |
| `has_alpha` | アルファチャンネルがあるか。初期値 false で、`dump()` で設定される |

## IO_VP6_RangeCoder

| メソッド | 内容 |
|---|---|
| `input($bit)` | `IO_Bit` から 24 ビット読み、`code_word` に入れて返す |
| `getBits($n)` | 未実装 (何もせず null を返す) |

| プロパティ | 内容 |
|---|---|
| `code_word` | 範囲デコーダーの初期値 |
