# drawnw

[nwdsl](https://github.com/thinas1115/nwdsl) を参考にしている。

ネットワーク構成の **事実** を記録するための DSL (YAML)。

エリア (拠点・フロア等)・機器・インターフェース・ケーブル・回線契約・セグメントを、観測・契約・設定で確認できた範囲で記録する。
drawnw ファイルには、図の見せ方、想定経路、論理的な接続、運用状態、計画は記録しない。
図の見せ方は、drawnw ファイルを参照する別の形式 (drawnw-layout) で扱う。

## 特徴

- **事実のみを記録する。** スキーマに定義していない項目はエラーになる
- **省略は「未記録」を意味する。** 既定値で推定を補わない
- **調査途中の状態を残せる。** 接続先が未確認のポートを `{ unknown: true }` で、ケーブルは挿さっているがリンクダウンのポートを `{ none: true }` で記録できる

## 例

```yaml
drawnw: "0.2.1"
network:
  id: sample
  name: サンプル社ネットワーク

areas:
  - id: hq
    name: 本社

devices:
  - id: hq-sw01
    area: hq
    role: l2switch

links:
  - type: cable
    endpoints:
      - { device: hq-sw01, interface: port24 }
      - { unknown: true }
    description: リンクアップ確認済み。接続先は調査中
```

すべての項目を使った例は [リファレンス](drawnw/reference.md#例) を参照。

## 図の見せ方 (drawnw-layout)

drawnw ファイルには図の見せ方を書かない。図を描くときは、drawnw ファイルを参照する別のファイル
(drawnw-layout) に、何を描くかと、各要素を枠の中のどの行・列に置くかを書く。
1 つの drawnw ファイルから、図ごとに drawnw-layout ファイルを作れる。

```yaml
drawnwLayout: "0.2.0"
source: network.drawnw.yaml
kind: diagram
title: 本社 物理構成図
show:
  include: { areas: [hq] }
layout:
  - { device: hq-sw01, row: 0, column: 0 }
```

## 構成

| ディレクトリ | ファイル | 内容 |
|---|---|---|
| [drawnw/](drawnw) | [reference.md](drawnw/reference.md) | drawnw (事実) に書ける項目の一覧と例 |
| | [spec.md](drawnw/spec.md) | JSON Schema では表現できない制約 (意味的制約) |
| | [drawnw.schema.yaml](drawnw/drawnw.schema.yaml) | JSON Schema (2020-12、YAML 表記) |
| [layout/](layout) | [reference.md](layout/reference.md) | drawnw-layout (見せ方) に書ける項目の一覧と例 |
| | [spec.md](layout/spec.md) | 描く要素と置き場所を決める規則 |
| | [drawnw-layout.schema.yaml](layout/drawnw-layout.schema.yaml) | JSON Schema (2020-12、YAML 表記) |
| [adr/](adr) | | 設計判断の記録。番号はリポジトリ全体で通し番号。冒頭の「対象」に、どの形式の判断かを書く |

## 版

drawnw と drawnw-layout は、それぞれ別に版を上げる。版はどちらも `XX.YY.ZZ` の形とし、
ファイルの中の版 (`drawnw: …` / `drawnwLayout: …`)、タグ、リリースで同じ番号を使う。

| 数字 | 上げるとき | それまでの正しいファイル |
|---|---|---|
| XX | 書き方を壊す変更 | 正しくなくなりうる |
| YY | 書ける内容を増やす・緩める変更 | 正しいまま |
| ZZ | 正しいファイルの範囲が変わらない変更 (文書の直し、説明の補足、例の追加) | 正しいまま |

- スキーマは、同じ `XX.YY` の版 (`ZZ` は何でもよい) をすべて受け付ける。ZZ を上げても、ファイルの版を書き換える必要はない
- 1.0 より前 (`0.YY.ZZ`) は、YY を上げるときに書き方を壊す変更も含めてよい
- タグは形式名を前に付ける: `drawnw-v0.2.1`、`layout-v0.1.0`。両方を同時に変えたコミットには、両方のタグを付ける
