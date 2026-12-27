# drawnw 0.3.0 リファレンス

drawnw ファイルに書ける項目の一覧です。

- 項目の形 (型・必須かどうか) の正式な定義: [`drawnw.schema.yaml`](drawnw.schema.yaml)
- JSON Schema では表現できない制約: [`spec.md`](spec.md) (表中の `U-1` などは spec.md の制約 ID)

## 共通のきまり

- スキーマに定義していない項目を書くとエラーになる
- YAML のアンカー (`&`) とエイリアス (`*`) は使わない。同じ内容は、それぞれの場所に書く
- 任意の項目は、省略すると「未記録」を意味する。既定値はない
- 「文字列 / null」と書いた項目は `null` (`~`) も書ける。意味は省略と同じ
- ID はそれぞれの種類の中でファイル内で一意 (U-1)。インターフェース ID は機器の中で一意 (U-2)

## ファイルの構成

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `drawnw` | 文字列 | ○ | スキーマバージョン。`"0.3.<数字>"` (例: `"0.3.0"`) |
| `network` | [network](#network) | ○ | ネットワーク全体のメタ情報 |
| `areas` | [area](#areas) の配列 | | エリア (機器の設置場所) |
| `devices` | [device](#devices) の配列 | | 機器 |
| `clouds` | [cloud](#clouds) の配列 | | クラウド (事業者のネットワーク) |
| `circuits` | [circuit](#circuits) の配列 | | 回線契約 |
| `links` | [link](#links) の配列 | | 接続 |
| `segments` | [segment](#segments) の配列 | | セグメント (VLAN / サブネット) |

## network

ネットワーク全体のメタ情報。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | 文字列 | ○ | ネットワーク ID |
| `name` | 文字列 / null | | ネットワーク名 |
| `description` | 文字列 / null | | 補足 |

## areas

エリア (拠点・建物・フロア・ラックなど、機器の設置場所)。`parent` で入れ子にできる。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | 文字列 | ○ | エリア ID |
| `name` | 文字列 / null | | エリア名 |
| `parent` | 文字列 / null | | 親エリア ID。`areas[].id` を参照 (R-8)。省略すると最上位のエリア。`parent` をたどって自分自身に戻ってはならない (A-1) |
| `location` | 文字列 / null | | 所在地 |
| `description` | 文字列 / null | | 補足 |

親の親…とたどったエリアをすべて、そのエリアの **祖先** と呼ぶ。

## devices

ネットワーク機器・端末。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | 文字列 | ○ | 機器 ID |
| `name` | 文字列 / null | | 機器名 |
| `area` | 文字列 | ○ | 設置エリア ID。`areas[].id` を参照 (R-1) |
| `role` | 列挙 | | 機器の役割 (下表) |
| `platform` | 文字列 / null | | 機種・型番 |
| `redundancy_group` | 文字列 / null | | 冗長構成を組む機器の組の名前。同じ組の機器に同じ名前を書く |
| `description` | 文字列 / null | | 補足 |
| `interfaces` | [interface](#interfaces) の配列 | | インターフェース |

`role` に書ける値:

| 値 | 意味 |
|---|---|
| `router` | ルーター |
| `l3switch` | L3 スイッチ |
| `l2switch` | L2 スイッチ |
| `firewall` | ファイアウォール |
| `loadbalancer` | ロードバランサー |
| `wireless-controller` | 無線コントローラー (無線 AP をまとめて管理する機器) |
| `ap` | 無線 AP |
| `server` | サーバー |
| `client` | クライアント端末 |
| `other` | 上記以外 |

### interfaces

機器のインターフェース (物理・論理)。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | 文字列 | ○ | インターフェース ID。機器内で一意 (U-2) |
| `name` | 文字列 / null | | インターフェース名 |
| `description` | 文字列 / null | | 補足 |
| `ipv4` | 文字列 / null | | IPv4 アドレス |
| `ipv6` | 文字列 / null | | IPv6 アドレス。自動で付くリンクローカルアドレスは書かない |
| `mgmt` | 真偽値 / null | | 機器の管理 (SSH / SNMP 等) に使うインターフェースであれば `true` |
| `lag` | 文字列 / null | | 所属する LAG (複数のポートを束ねたもの) の名前 |
| `segments` | 文字列の配列 | | 所属セグメント ID。`segments[].id` を参照 (R-3)。重複不可。複数の VLAN を流すトランクポートは複数書く。セグメントの `areas` に、機器の `area` またはその祖先が含まれていなければならない (R-7) |

## clouds

クラウド (インターネット、IP-VPN 網など、事業者のネットワーク)。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | 文字列 | ○ | クラウド ID |
| `name` | 文字列 / null | | クラウドの名称 |
| `kind` | 列挙 | | クラウドの種別。`vpn` / `internet` / `other` |
| `description` | 文字列 / null | | 補足 |

## circuits

事業者との回線契約。接続 (link) とは分けて契約情報を持つ。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | 文字列 | ○ | 回線 ID |
| `provider` | 文字列 | ○ | 回線事業者 |
| `service` | 文字列 | ○ | サービス名 (例: IP-VPN、広域イーサネット、インターネット接続) |
| `circuit_id` | 文字列 / null | | 事業者が発行した回線番号 |
| `bandwidth` | 文字列 / null | | 契約帯域 (例: `100M`、`1G`) |
| `status` | 列挙 | | 契約の状態。`active` (契約中) / `decommissioned` (解約済み。履歴として残す) |
| `description` | 文字列 / null | | 補足 |

1 つの回線を複数の link から参照してはならない (P-2)。

## links

機器間・機器とクラウドの間の物理的な接続。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `type` | 列挙 | ○ | 接続の種別 (下表) |
| `endpoints` | [endpoint](#endpoints) の配列 (2 個) | ○ | 両端点 |
| `circuit` | 文字列 / null | | 回線 ID。`circuits[].id` を参照 (R-6)。`carrier` では必須、他の type では指定不可 (F-1) |
| `label` | 文字列 / null | | ケーブルに貼られたラベル。`cable` のみ (F-2) |
| `speed` | 文字列 / null | | リンク速度 (例: `1G`、`10G`)。`cable` のみ (F-2)。接続先なしの端点を含む link では指定不可 (F-3) |
| `media` | 文字列 / null | | ケーブルの種類 (例: `UTP Cat6`、`SMF LR`、`DAC`)。`cable` のみ (F-2) |
| `description` | 文字列 / null | | 補足 |

`type` に書ける値 (誰の線かで区別する):

| 値 | 意味 | 端点 |
|---|---|---|
| `cable` | 自分たちで敷いたケーブル (LAN ケーブル、光ファイバー、DAC 等) | 機器の IF。片側に限り接続先不明または接続先なしを書ける (L-2) |
| `wireless` | 自分たちで設置した無線 (無線ブリッジ等) | 両側とも機器の IF (L-3) |
| `carrier` | 事業者と契約した回線 (光回線、専用線、モバイル回線等) | 機器の IF またはクラウド。少なくとも片側は機器の IF (L-4) |

共通の制約:

- 2 つの端点は同一であってはならない (L-1)
- 同じ機器の同じ IF を、複数の `cable` / `carrier` の端点に使ってはならない (P-1)

### endpoints

link の端点。次のいずれか 1 つの形で書く。

| 形 | 意味 | 使える type |
|---|---|---|
| `{ device: <機器ID>, interface: <インターフェースID> }` | 機器のインターフェース | すべて |
| `{ cloud: <クラウドID> }` | クラウド | `carrier` のみ |
| `{ unknown: true }` | 接続先不明。リンクは確立しているが、相手の機器・IF は未判明 | `cable` の片側のみ (L-5) |
| `{ none: true }` | 接続先なし。ケーブルは挿さっているがリンクが確立しておらず、相手の機器が確認できない | `cable` の片側のみ (L-5) |

- `device` は `devices[].id`、`cloud` は `clouds[].id` を参照する (R-4、R-5)
- `interface` はその機器の `interfaces[].id` を指す。`devices[].interfaces` に宣言されていなくてもよい
- 接続先が判明したら、`{ unknown: true }` / `{ none: true }` を `{ device, interface }` に置き換える
- `{ unknown: true }` と `{ none: true }` を組み合わせて両端点に書くことはできない (L-5)

## segments

セグメント (VLAN / サブネット)。

| 項目 | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | 文字列 | ○ | セグメント ID |
| `areas` | 文字列の配列 (1 個以上) | ○ | 所属エリア ID。`areas[].id` を参照 (R-2)。重複不可。複数エリアに延伸している場合はすべてのエリアを書く。書いたエリアの子孫のエリアにある機器も所属できる (R-7) |
| `name` | 文字列 / null | | セグメント名 |
| `vlan` | 整数 / null | | VLAN ID (1〜4094) |
| `ipv4` | 文字列 / null | | IPv4 ネットワークアドレス (CIDR 形式) |
| `ipv6` | 文字列 / null | | IPv6 ネットワークアドレス (CIDR 形式) |
| `description` | 文字列 / null | | 補足 |

## 例

本社と支社をインターネット回線で結び、本社 1F にコアスイッチ、3F にフロアスイッチがある構成。

```yaml
drawnw: "0.3.0"
network:
  id: sample
  name: サンプル社ネットワーク

areas:
  - id: hq
    name: 本社
  - id: hq-1f
    name: 本社 1F
    parent: hq
  - id: hq-3f
    name: 本社 3F
    parent: hq
  - id: br01
    name: 大阪支社

devices:
  - id: hq-rt01
    name: 本社ルーター
    area: hq-1f
    role: router
    interfaces:
      - id: wan1
        ipv4: 203.0.113.10/30
      - id: lan1
        ipv4: 10.0.10.1/24
        segments: [hq-staff]
  - id: hq-core01
    area: hq-1f
    role: l3switch
    interfaces:
      - id: port1
        segments: [hq-staff]
      - id: port47
        lag: lag1
        segments: [hq-staff, hq-guest]
      - id: port48
        lag: lag1
        segments: [hq-staff, hq-guest]
      - id: vlan10
        ipv4: 10.0.10.2/24
        mgmt: true
        segments: [hq-staff]
  - id: hq-floor01
    area: hq-3f
    role: l2switch
    interfaces:
      - id: port1
        lag: lag1
        segments: [hq-staff, hq-guest]
      - id: port2
        lag: lag1
        segments: [hq-staff, hq-guest]
  - id: br-rt01
    area: br01
    role: router
    interfaces:
      - id: wan1
        ipv4: 198.51.100.20/30

clouds:
  - id: internet
    name: インターネット
    kind: internet

circuits:
  - id: hq-inet
    provider: サンプル通信
    service: インターネット接続
    circuit_id: "0123-4567"
    bandwidth: 1G
    status: active
  - id: br-inet
    provider: サンプル通信
    service: インターネット接続
    bandwidth: 1G
    status: active

links:
  - type: carrier
    endpoints:
      - { device: hq-rt01, interface: wan1 }
      - { cloud: internet }
    circuit: hq-inet
  - type: carrier
    endpoints:
      - { device: br-rt01, interface: wan1 }
      - { cloud: internet }
    circuit: br-inet
  - type: cable
    endpoints:
      - { device: hq-rt01, interface: lan1 }
      - { device: hq-core01, interface: port1 }
    label: HQ-0001
    speed: 1G
    media: UTP Cat6
  - type: cable
    endpoints:
      - { device: hq-core01, interface: port47 }
      - { device: hq-floor01, interface: port1 }
    speed: 10G
    media: SMF LR
  - type: cable
    endpoints:
      - { device: hq-core01, interface: port48 }
      - { device: hq-floor01, interface: port2 }
    speed: 10G
    media: SMF LR
  - type: cable
    endpoints:
      - { device: hq-floor01, interface: port24 }
      - { unknown: true }
    speed: 1G
    description: リンクアップ確認済み。接続先は調査中
  - type: cable
    endpoints:
      - { device: hq-floor01, interface: port23 }
      - { none: true }
    media: UTP Cat6
    description: ケーブルは挿さっているがリンクダウン。先は未配線の可能性

segments:
  - id: hq-staff
    areas: [hq]
    name: 社員用
    vlan: 10
    ipv4: 10.0.10.0/24
  - id: hq-guest
    areas: [hq]
    name: 来客用
    vlan: 20
    ipv4: 10.0.20.0/24
```
