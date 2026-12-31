# drawnw-layout 0.4.0 リファレンス

drawnw-layout ファイル (図の見せ方) に書ける項目の一覧です。

- 項目の形 (型・必須かどうか) の正式な定義: [`drawnw-layout.schema.yaml`](drawnw-layout.schema.yaml)
- 何を描くか・どこに置くかの規則: [`spec.md`](spec.md) (表中の `S-1` などは spec.md の規則 ID)

## 共通のきまり

- 1 ファイルが 1 つの図を表す。1 つの drawnw ファイルから、図ごとに drawnw-layout ファイルを作れる
- drawnw-layout ファイルは drawnw ファイルを参照する (`source`)。drawnw ファイルは drawnw-layout ファイルを参照しない
- 形式はトップレベルの `drawnwLayout` で判別する。ファイル名 (拡張子) では判別しない
- スキーマに定義していない項目を書くとエラーになる
- YAML のアンカー (`&`) とエイリアス (`*`) は使わない。同じ内容は、それぞれの場所に書く
- 座標・大きさ・間隔は書かない。図を描くツールが決める

## ファイルの構成

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `drawnwLayout` | 文字列 | ○ | スキーマバージョン。`"0.4.<数字>"` (例: `"0.4.0"`) |
| `source` | 文字列 | ○ | 元になる drawnw ファイル。このファイルから見た相対パス (ファイル名だけなら同じフォルダ) |
| `kind` | 文字列 | ○ | 図の種類。`diagram` (構成図) / `bus` (BUS図) (spec.md §4) |
| `title` | 文字列 | ○ | 図の名前 |
| `show` | [show](#show) | | 何を描くか (spec.md §2) |
| `layout` | [cell](#cell) の配列 | | 要素の行と列 (spec.md §3) |

## show

何を描くか。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `include` | [filter](#filter) | | これに当てはまる要素だけを描く。省略するとすべて (S-1) |
| `exclude` | [filter](#filter) | | これに当てはまる要素を描かない。`include` の後に適用する (S-2) |
| `segments` | 文字列の配列 | | セグメントの ID。`diagram` では色の領域を描くセグメント (S-5)、`bus` ではバスとして描くセグメント (B-1)。省略するとどれも描かない |
| `links` | 文字列の配列 | | 描く link の type (`cable` / `wireless` / `carrier`)。省略するとすべて (S-4)。`bus` では使わない (B-3) |

## filter

要素の絞り込み。いずれかの条件に当てはまる要素が対象になる。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `roles` | 文字列の配列 | | 機器の役割 (`devices[].role`) |
| `areas` | 文字列の配列 | | エリアの ID。そのエリアの子孫のエリアと、それらのエリアの機器も対象になる |
| `devices` | 文字列の配列 | | 機器の ID |
| `clouds` | 文字列の配列 | | クラウドの ID |

## cell

1 つの要素の、枠の中での行と列。要素は次のどれか 1 つの項目で指す。

| 項目 | 型 | 説明 |
|---|---|---|
| `area` | 文字列 | エリアの ID |
| `device` | 文字列 | 機器の ID |
| `cloud` | 文字列 | クラウドの ID |
| `segment` | 文字列 | セグメントの ID (`bus` のバス) |
| `unknown` | `{ device, interface }` | 接続先不明の端点。その link のもう一方の端点 (機器の IF) で指す |
| `none` | `{ device, interface }` | 接続先なしの端点。その link のもう一方の端点 (機器の IF) で指す |

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `row` | 0 以上の整数 | ○ | 行の番号。0 が一番上 |
| `column` | 0 以上の整数 | ○ | 列の番号。0 が一番左。同じ列の要素は左端がそろう |

- どの枠に入るかは書かない。drawnw ファイル (事実) と図の種類で決まる (spec.md §4)
- `unknown` / `none` の端点には ID がないため、drawnw の端点と同じ形で、もう一方の端点を書く。
  drawnw の意味的制約 (L-2、L-5) により、これらの link のもう一方の端点は常に機器の IF である
- cell のない要素や、同じマスを指す要素の置き場所は、spec.md §3 の規則で決まる

## 例

[drawnw リファレンスの例](../drawnw/reference.md#例) から、本社だけの図を描く。

```yaml
drawnwLayout: "0.4.0"
source: network.drawnw.yaml
kind: diagram
title: 本社 物理構成図
show:
  include: { areas: [hq] }
  exclude: { roles: [client] }
  segments: [hq-staff]
  links: [cable, carrier]
layout:
  # 最上位
  - { area: hq, row: 0, column: 0 }
  # 本社の中: 1F の下に 3F
  - { area: hq-1f, row: 0, column: 0 }
  - { area: hq-3f, row: 1, column: 0 }
  # 本社 1F の中
  - { device: hq-rt01, row: 0, column: 0 }
  - { device: hq-core01, row: 1, column: 0 }
  # 本社 3F の中: フロアスイッチの下に ? と ×
  - { device: hq-floor01, row: 0, column: 0 }
  - { unknown: { device: hq-floor01, interface: port24 }, row: 1, column: 0 }
  - { none: { device: hq-floor01, interface: port23 }, row: 1, column: 1 }
```

`include` で本社に絞っているので、クラウド `internet` と、本社以外につながる回線は描かない (S-1、S-4)。

### BUS図

同じ drawnw ファイルから、本社のセグメントの BUS図を描く。

```yaml
drawnwLayout: "0.4.0"
source: network.drawnw.yaml
kind: bus
title: 本社 BUS図
show:
  segments: [hq-staff, hq-guest]
layout:
  - { device: hq-rt01, row: 0, column: 0 }
  - { segment: hq-staff, row: 1, column: 0 }
  - { device: hq-core01, row: 2, column: 0 }
  - { segment: hq-guest, row: 3, column: 0 }
```

- `hq-rt01` の `lan1` から社員のバスへの接続線には、`lan1` と `.1` を表示する (H-1)。社員のバスには `社員用 VLAN 10 10.0.10.0/24` を表示する
- `hq-core01` は、社員のセグメントの範囲内のアドレスを持つ `vlan10` からだけ、社員のバスへ接続線を引く (`.2`)。
  アドレスのない `port1`・`port47`・`port48` は、どのセグメントにも属さないので引かない (B-4、drawnw の spec.md §7)
- アドレスを持たない `hq-floor01` と、どのバスにもつながらない `br-rt01`、クラウド・link は描かない (B-2、B-3)。
  来客用のバスは、範囲内のアドレスを持つ IF がないので、接続線のないバスとして描く (B-1)
- 機器には、`本社 1F` のように、直接属するエリアの名前を添える
