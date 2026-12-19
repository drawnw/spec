# drawnw

[nwdsl](https://github.com/thinas1115/nwdsl) を参考にしている。

ネットワーク構成の **事実** を記録するための DSL (YAML)。

エリア (拠点・フロア等)・機器・インターフェース・ケーブル・回線契約・セグメントを、観測・契約・設定で確認できた範囲で記録する。
図の見せ方、想定経路、論理的な接続、運用状態、計画は記録しない。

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

すべての項目を使った例は [リファレンス](docs/reference.md#例) を参照。

## ドキュメント

| ファイル | 内容 |
|---|---|
| [docs/reference.md](docs/reference.md) | 書ける項目の一覧と例 |
| [docs/spec.md](docs/spec.md) | JSON Schema では表現できない制約 (意味的制約) |
| [schema/drawnw.schema.yaml](schema/drawnw.schema.yaml) | JSON Schema (2020-12、YAML 表記) |

