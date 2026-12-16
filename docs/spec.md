# drawnw 0.1 仕様: 意味的制約

drawnw ファイルの形 (項目名・型・必須かどうか) は `schema/drawnw.schema.yaml` で定める。
本書は、JSON Schema では表現できない制約 (意味的制約) を定める。
drawnw ファイルは、スキーマ検証と本書の制約の両方を満たさなければならない。

## 1. 一意性

| ID | 制約 |
|---|---|
| U-1 | `areas[].id` / `devices[].id` / `clouds[].id` / `circuits[].id` / `segments[].id` は、それぞれの種類の中でファイル内で一意 |
| U-2 | `devices[].interfaces[].name` は、同じ機器の中で一意 |

## 2. 参照の整合性

| ID | 参照元 | 参照先 (存在しなければならない) |
|---|---|---|
| R-1 | `devices[].area` | `areas[].id` |
| R-2 | `segments[].areas[]` | `areas[].id` |
| R-3 | `devices[].interfaces[].segments[]` | `segments[].id` |
| R-4 | 端点の `device` | `devices[].id` |
| R-5 | 端点の `cloud` | `clouds[].id` |
| R-6 | `links[].circuit` | `circuits[].id` |
| R-8 | `areas[].parent` | `areas[].id` |

端点の `interface` は `devices[].interfaces[].name` に宣言されていなくてもよい (ADR-0001 §2)。

| ID | 制約 |
|---|---|
| R-7 | IF が属するセグメントの `areas` には、その IF を持つ機器の `area` またはその祖先 (§6) のいずれかが含まれていなければならない |

## 3. link の端点

| ID | 制約 |
|---|---|
| L-1 | 2 つの端点は同一であってはならない (同じ機器の同じ IF 同士、同じクラウド同士) |
| L-2 | `cable`: 端点は機器の IF。片側に限り接続先不明 (`{ unknown: true }`) または接続先なし (`{ none: true }`) を書ける |
| L-3 | `wireless`: 端点は両側とも機器の IF |
| L-4 | `carrier`: 端点は機器の IF またはクラウド。少なくとも片側は機器の IF |
| L-5 | 接続先不明・接続先なしの端点は `cable` でのみ使え、両端点をこれらにしてはならない (組み合わせも不可) (ADR-0001 §3、ADR-0002) |

## 4. link の項目

| ID | 制約 |
|---|---|
| F-1 | `circuit` は `carrier` では必須、他の type では指定してはならない |
| F-2 | `label` / `speed` / `media` は `cable` でのみ指定できる |
| F-3 | 接続先なしの端点を含む link には `speed` を指定してはならない (ADR-0002) |

## 5. 物理的な使用

| ID | 制約 |
|---|---|
| P-1 | 同じ機器の同じ IF を、複数の `cable` / `carrier` の端点に使ってはならない |
| P-2 | 1 つの回線 (`circuits[].id`) を、複数の link から参照してはならない (1 契約 1 結線) |

## 6. area の階層

`areas[].parent` を書いた area は、その親 area の中にある。親の親…とたどった area をすべて、その area の **祖先** と呼ぶ。

| ID | 制約 |
|---|---|
| A-1 | `parent` をたどって自分自身に戻ってはならない (自分を親にすること、循環することを含む) |
