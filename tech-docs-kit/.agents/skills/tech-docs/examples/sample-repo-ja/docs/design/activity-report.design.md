# Activity Report ワークフロー — 現行詳細設計書 (As-Is)

ソース: [activity-report.yml](../../../sample-repo/.github/workflows/activity-report.yml), [build-report.sh](../../../sample-repo/scripts/build-report.sh)
根拠: 上記のサンプルファイル。`build-report.sh` はテスト用 CSV でローカル実行した。ワークフローは GitHub 上で実行していない。

## 概要

手動で起動する GitHub Actions ワークフロー。`data/records.csv` から有効なレコードの ID 一覧を作成し、アーティファクト `activity-report` として公開したうえで、2 つ目のジョブでレポートが空でないことを確認する。

**空のレポートは、作成した時点では検出されない。** `active` の行が 1 つもない場合、`build` ジョブは成功して 0 バイトのファイルをアップロードし、`validate` ジョブだけが失敗する。

### 図1　レポートの生成と検証

```mermaid
flowchart TD
    A["手動起動"] --> B["build：取得・抽出"]
    B -->|成功| C["レポートを公開"]
    B -->|失敗| D["後続処理をスキップ"]
    C -->|失敗| D
    C -->|成功| E["validate：ダウンロード"]
    E -->|成功| F{"ファイルは 1 バイト以上か"}
    E -->|失敗| G["validate 失敗"]
    F -->|いいえ| G
    F -->|はい| H["正常終了"]
```

公開条件はファイルの存在、検証条件はサイズ。空ファイルが公開された後の動きは[図2](#公開後の検証)に示す。

## インターフェース

| 名前 | 種別 | 必須 / 既定値 | 意味 | 利用側 |
| --- | --- | --- | --- | --- |
| `workflow_dispatch` | トリガー | — | 唯一のトリガー。入力なし | GitHub Actions |
| `$1` | スクリプト引数 | 必須 | 入力 CSV のパス。ワークフローは `data/records.csv` を渡す | `build-report.sh` |
| `REPORT_DIR` | 環境変数 | 必須 | 出力ディレクトリ。ワークフローは `${{ runner.temp }}/report` を設定する | `build-report.sh` |
| 入力 CSV | ファイル | — | ヘッダー行の後に `id,status`。`,` で分割し、引用符は処理しない | `awk` |
| `report.txt` | ファイル | — | 1 行に 1 つの ID。実行のたびに上書き | `Publish report` ステップ |
| exit `1` | 終了コード | — | `$1` または `REPORT_DIR` が未指定。何も作成しない | `Build report` ステップが失敗 |
| exit `2` | 終了コード | — | 入力ファイルを読めない。何も作成しない | `Build report` ステップが失敗 |
| `activity-report` | アーティファクト | — | `report.txt` を含む | `validate` |
| `contents: read` | トークン権限 | — | `build` に設定。`validate` は未設定のためリポジトリの既定値になる | — |

## 動作

| 条件 | 動作 | ソース |
| --- | --- | --- |
| 2 列目が `active` と完全一致する行がない | `awk` が空の `report.txt` を書き、スクリプトは 0 で終了し、`Publish report` が空のファイルをアップロードする | [build-report.sh](../../../sample-repo/scripts/build-report.sh) の `awk`、[ワークフロー](../../../sample-repo/.github/workflows/activity-report.yml)の `Publish report` |
| `build` が成功 | `validate` がアーティファクトをダウンロードし、`report.txt` が空なら実行を失敗させる | ワークフローの `Require nonempty report` |
| `build` のいずれかのステップが失敗 | `build` の残りのステップと `validate` ジョブ全体がスキップされる | ワークフローの `needs: build`（`if` なし） |

ホストランナーの破棄時に `runner.temp` のファイルは消える。アップロード済みのアーティファクトは `validate` が失敗しても保存期間中は残る。手動で再度起動すると別の実行になる。

### 公開後の検証

**図2　抽出結果が 0 件の場合の受け渡し（転送成功時）**

```mermaid
sequenceDiagram
    participant B as build
    participant S as 成果物ストア
    participant V as validate
    B->>B: 空の report.txt を作成
    B->>S: activity-report を公開
    S-->>B: 公開完了
    Note over B,V: build 成功後に validate を開始
    V->>S: activity-report を取得
    S-->>V: 空の report.txt
    V->>V: test -s が失敗
```

検証失敗時に公開済みの成果物を削除するステップはない。

## 検証

[入力例](../../../sample-repo/data/records.csv)と一時ファイルでスクリプト単体の結果を確認した。ジョブの動きはワークフロー定義から読み取った。

| 入力条件 | スクリプトの結果 | ジョブへの影響（転送成功時） |
| --- | --- | --- |
| 入力例の 3 件 | 終了値 0、出力順は A100、A102 | 両ジョブ成功 |
| ヘッダーのみ、出力先に前回の内容あり | 終了値 0、既存ファイルは 0 バイトになる | 図2 の経路 |
| ID が空で 2 列目が `active` | 終了値 0、改行 1 バイト | サイズ検証は通過 |
| 入力ファイルなし、出力先に前回の内容あり | 終了値 2、既存ファイルは変化なし | 公開と検証をスキップ |

## 未解決事項

- 空のレポートは正しい結果か。現状、`build` は正常として扱い、`validate` はエラーとして扱う。
- CSV はすべての `,` で分割され、引用符は処理されない。これは合意済みの入力形式か。
