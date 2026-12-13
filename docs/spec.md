# drawnw 0.1 仕様: 意味的制約

drawnw ファイルの形 (項目名・型・必須かどうか) は `schema/drawnw.schema.yaml` で定める。
本書は、JSON Schema では表現できない制約 (意味的制約) を定める。
drawnw ファイルは、スキーマ検証と本書の制約の両方を満たさなければならない。

## 1. 一意性

| ID | 制約 |
|---|---|
| U-1 | `sites[].id` / `devices[].id` / `clouds[].id` / `circuits[].id` / `segments[].id` は、それぞれの種類の中でファイル内で一意 |
| U-2 | `devices[].interfaces[].name` は、同じ機器の中で一意 |

## 2. 参照の整合性

| ID | 参照元 | 参照先 (存在しなければならない) |
|---|---|---|
| R-1 | `devices[].site` | `sites[].id` |
| R-2 | `segments[].sites[]` | `sites[].id` |
| R-3 | `devices[].interfaces[].segments[]` | `segments[].id` |
| R-4 | 端点の `device` | `devices[].id` |
| R-5 | 端点の `cloud` | `clouds[].id` |
| R-6 | `links[].circuit` | `circuits[].id` |

端点の `interface` は `devices[].interfaces[].name` に宣言されていなくてもよい (ADR-0001 §2)。

| ID | 制約 |
|---|---|
| R-7 | IF が属するセグメントの `sites` には、その IF を持つ機器の `site` が含まれていなければならない |

## 3. link の端点

| ID | 制約 |
|---|---|
| L-1 | 2 つの端点は同一であってはならない (同じ機器の同じ IF 同士、同じクラウド同士) |
| L-2 | `cable`: 端点は機器の IF。片側に限り接続先不明 (`{ unknown: true }`) を書ける |
| L-3 | `cable`: 両端が機器の IF の場合、2 つの機器の `site` は同じでなければならない |
| L-4 | `wireless`: 端点は両側とも機器の IF |
| L-5 | `carrier`: 端点は機器の IF またはクラウド。少なくとも片側は機器の IF |
| L-6 | 接続先不明の端点は `cable` でのみ使え、両端点を不明にしてはならない (ADR-0001 §3) |

## 4. link の項目

| ID | 制約 |
|---|---|
| F-1 | `circuit` は `carrier` では必須、他の type では指定してはならない |
| F-2 | `label` / `speed` / `media` は `cable` でのみ指定できる |

## 5. 物理的な使用

| ID | 制約 |
|---|---|
| P-1 | 同じ機器の同じ IF を、複数の `cable` / `carrier` の端点に使ってはならない |
| P-2 | 1 つの回線 (`circuits[].id`) を、複数の link から参照してはならない (1 契約 1 結線) |
