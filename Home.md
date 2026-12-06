# 紹介

IO_VP6 は、VP6 (On2 VP6。FLV や SWF の動画、EA のゲームの動画で使われるコーデック) のフレームと、EA VP6 コンテナを読む PHP ライブラリです。
VP6 フレームはキーフレームのヘッダから範囲デコーダーの初期値までを読んで表示します。その先の範囲デコーダーによる復号と画像のデコードは未実装です。
読んだヘッダの値から組み立て直す書き出し (build) があります (ヘッダ以外のバイト列はそのまま書きます)。作りかけの試作です。
バイト・ビット単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。IO_Bit の使い方は [IO_Bit Wiki](https://github.com/yoya/IO_Bit/wiki) にあります。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.6 以降と IO_Bit (`^4.0`) が必要です。

```
% composer require yoya/io_vp6
```

composer を使わない場合は、IO_VP6 と IO_Bit の `IO` を PHP の include_path に置きます (各ライブラリを置いたディレクトリを include_path に含めても構いません)。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_VP6.git
% cp -r IO_Bit/IO IO_VP6/IO <PHP_INCLUDE_DIR>/.
```

`IO/VP6.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` と `IO/VP6/RangeCoder.php` を読みます。
`IO/VP6/EA.php` は自分では IO_Bit を読みません。オートロードを使うか、先に `IO/VP6.php` を読んで下さい。

## できること

- VP6 フレームの先頭 1 バイト (フレームの種類、量子化値、`separated_coeff`) を読む
- キーフレームのヘッダ (サブバージョン、`filter_header`、インターレース、係数の位置、マクロブロックの縦横の数、表示の縦横の数) と範囲デコーダーの初期値 (24 ビット) を読む
- 読んだ値は、その場で標準出力に表示し、同じ名前のプロパティにも残す
- ヘッダの値を書き換えてフレームを書き出す (`build()`)。EA コンテナはチャンクのサイズを計算し直して書き出す (`sample/vp6rebuild.php`)
- EA VP6 コンテナ (先頭が `MVhd` か `AVP6`) をチャンクに分け、ヘッダ (幅、高さ、フレーム数、フレームレートなど) を表示し、映像のフレームを取り出す
- `sample/vp6dump.php -h` で、EA のチャンクとフレームのヘッダのバイト列を 16 進ダンプで出す

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_VP6/wiki/Design) | クラスの構成、データの構造、parse と build の流れ、エラー時の挙動、既知の制限 |
| [利用方](https://github.com/yoya/IO_VP6/wiki/Usage) | ヘッダを読む・EA コンテナから取り出す・エラーを扱う・書き換えて書き出すコード例と、`sample/vp6dump.php` (`-h` を含む)、`sample/vp6rebuild.php` の使い方 |
| [機能](https://github.com/yoya/IO_VP6/wiki/API) | プロパティとメソッドの一覧 |
| [VP6 形式](https://github.com/yoya/IO_VP6/wiki/Format) | VP6 の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_FLV](https://github.com/yoya/IO_FLV/wiki) | VP6 の映像を収める形式 |
| [IO_SWF](https://github.com/yoya/IO_SWF/wiki) | SWF の動画にも VP6 が使われる |

ほかの動画の形式: [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki), [IO_F4V](https://github.com/yoya/IO_F4V/wiki), [IO_HEVC](https://github.com/yoya/IO_HEVC/wiki), [IO_AV1](https://github.com/yoya/IO_AV1/wiki), [IO_Matroska](https://github.com/yoya/IO_Matroska/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
