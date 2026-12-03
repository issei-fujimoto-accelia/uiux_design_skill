# OUTPUTS：出力の仕様

uiux_design_skill が作る文書、ID、モックの仕様。
このスキル群は、画面に関する文書を作ることだけを責務とし、他のスキルや開発の仕組みを前提にしない。
要件管理や ID 管理の仕組みに取り込む場合は、本書を参照して、取り込む側で登録する。

## 1. 出力するファイル

パスは `docs/design.config.json` の `paths` で変えられる。下表は既定値。

| キー | 既定のパス | 位置づけ | 内容 |
|---|---|---|---|
| `ui_guidelines` | `docs/D2/UI_GUIDELINES.md` | 正 | 品質方針、ペルソナ、コンセプト、全体の規則、共通部品の一覧、トークンの方針 |
| `ux_structure` | `docs/D2/UX_STRUCTURE.md` | 正 | 操作シナリオ、画面一覧、遷移、画面をまたぐ配置の規則 |
| `screens` | `docs/D2/screens/SCR-N.md` | 正 | 画面の詳細設計（領域、状態、操作、文言） |
| `components` | `docs/D2/components/CMP-N.md` | 正 | 部品の詳細設計（構成、受け取る値、状態と変種、大きさ、アクセシビリティ） |
| `tokens` | `docs/D2/design-tokens.json` | 正 | 色、文字、余白、角丸、影、動きの値（W3C Design Tokens の形） |
| `mock` | `docs/D2/mock/` | 正（完成後） | HTML モック |
| `design_work` | `docs/work/design/` | 記録（正ではない） | インタビューの作業状態、確認の記録、修正ラウンド、スクリーンショット、照合の結果 |

## 2. ID

### 定義する ID

| 接頭辞 | 意味 | 定義する文書 | 由来として書くもの |
|---|---|---|---|
| `PSN-N` | ペルソナ | `UI_GUIDELINES.md` | 入力の文書の ID、`外部:`、`追加：` |
| `UI-N` | UI の規則（判断と理由） | `UI_GUIDELINES.md`、`UX_STRUCTURE.md` | `PSN`、入力の文書の ID、`外部:`、`追加：` |
| `CMP-N` | 共通部品・レイアウト部品 | `UI_GUIDELINES.md`（7節） | `UI`、`SCR`、入力の文書の ID |
| `SCR-N` | 画面 | `UX_STRUCTURE.md`（画面一覧） | `FLW`、入力の文書の ID、`外部:`、`追加：` |
| `FLW-N` | 操作シナリオ | `UX_STRUCTURE.md`（操作シナリオ） | `PSN`、入力の文書の ID、`外部:`、`追加：` |

- **入力の文書の ID**：ユーザーが指定した要件・概要の文書に ID があれば、名前を問わずそれを由来に書く（例：`REQ-3`）。
- **`外部:<パス>#<見出し>`**：入力の文書に ID がない場合。
- **`追加：<理由>`**：どの入力にも由来しない場合。

### 書き方

- **定義**：定義する文書の、表の行の先頭セル、見出し、または箇条書きの先頭に ID を置く。由来は同じ行に書く（見出しの場合は直後の行）。
- **参照**：定義以外の場所に ID を書く。範囲表記（`SCR-1〜4`）は使わない。
- **詳細設計のファイル**（`screens/SCR-N.md`、`components/CMP-N.md`）：ID を定義しない。ファイル名と題名で対象を示し、本文では参照だけを行う。
- **変更**：ID を振り直さない。削除は行を消さず `（廃止）` と書いて残す。

### 取り込む側への情報

| 接頭辞 | 下流で参照されるとよい場所の例 |
|---|---|
| `SCR-N` | 画面を実装する作業、テスト |
| `CMP-N` | 部品を実装する作業 |
| `UI-N` | 画面と部品の実装作業（満たすべき規則） |
| `FLW-N` | 操作シナリオを確かめるテスト |
| `PSN-N` | ― |

## 3. 要素の印（data-ui）

モックの要素には次の属性が付いている。実装でも同じ要素に付けると、モックと実装を機械的に照合できる（design-review の conformance）。

| 属性 | 付く要素 | 例 |
|---|---|---|
| `data-ui="SCR-N"` | 画面のルート要素 | `<body data-ui="SCR-3">` |
| `data-ui="SCR-N/<名前>"` | 画面の領域（`screens/SCR-N.md` の「領域」） | `data-ui="SCR-3/summary"` |
| `data-ui="CMP-N"` | 部品のルート要素 | `<button data-ui="CMP-2">` |
| `data-ui="CMP-N/<部位>"` | 部品の部位（`components/CMP-N.md` の「構成」。任意） | `data-ui="CMP-2/label"` |
| `data-rules="UI-N UI-M"` | 規則の適用箇所（モックだけ） | `data-rules="UI-4"` |

## 4. 実装で守ってほしいこと

モックを正として画面を実装する場合の推奨。プロジェクトの AGENTS.md に追記する雛形は、リポジトリ直下の `AGENTS.snippet.md`。

- 3章の `data-ui` を、モックと同じ要素に付ける（本番ビルドで消してよい）。
- `screens/SCR-N.md` の「状態」の各状態を、固定データで表示できる手段を用意する（クエリ、開発用ルート、Storybook のいずれか）。
- 部品は `components/CMP-N.md` の受け取る値、状態と変種、アクセシビリティを満たす。
- 色、文字、余白、角丸、影、動きは `design-tokens.json` から生成した値だけを使う（design-visual の `tokens.py css` または `css-vars`）。
- モックと意図的に違えるときは、`docs/work/design/waivers.md` に ID、理由、承認者を書く。

## 5. 取り込む側が使える情報

### 上流への反映

`UI_GUIDELINES.md` と `UX_STRUCTURE.md` の末尾に「上流への反映」節がある。入力の文書（要件・概要）への反映の候補で、次の表の形で書く。

| # | ID | 事項 | 入力の文書の該当箇所 | 状態 |
|---|---|---|---|---|

- 由来が `追加：<理由>` の ID も、反映の候補である。
- 由来が `外部:<パス>#<見出し>` の ID は、入力の文書に ID ができたら付け替える候補である。

### 承認と版

人の確認とモックの完成（承認）は `docs/work/design/approvals.md` に、承認した版（コミット）と一緒に記録する。
取り込む側は、照合した対象がどの版かを、この記録で示せる。

### 検査のコマンド

`<skills>` はスキルのインストール先。すべて `--root` にプロジェクトのルートを渡す。

| 用途 | コマンド | 終了コード |
|---|---|---|
| ID、詳細設計、モックの検査 | `python3 <skills>/design-review/scripts/design_check.py all --root .` | ERROR があれば 1 |
| ID だけの検査（モックがまだない段階） | `python3 <skills>/design-review/scripts/design_check.py ids --root .` | ERROR があれば 1 |
| コントラストの検査 | `python3 <skills>/design-visual/scripts/tokens.py contrast --root .` | 基準を満たさない組み合わせがあれば 1 |
| モックと実装の照合 | `python3 <skills>/design-review/scripts/ui_diff.py --root .` | 不足か未設計があれば 1 |

### 文書を直すときのスキル

取り込む側が「この文書を直す必要がある」と判断した場合、修正は design-revise で行う（指摘を「出どころ」付きで渡す）。
方針（ペルソナ、コンセプト）に関わる場合は design-foundation、導線全体を組み直す場合は design-structure を使う。

## 6. 設定ファイル

`docs/design.config.json`。雛形は design-foundation の `assets/design.config.json`。

| キー | 内容 |
|---|---|
| `paths` | 1章のパス |
| `inputs` | 入力の文書（要件・概要）のパスの一覧。design-foundation のインタビューで決める |
| `ids` | 2章の接頭辞ごとの、定義する文書（`owner`）と、由来として認める design の接頭辞（`upstream`） |
| `viewports` | モックのビューポート |
| `conformance` | モックと実装の照合の設定（実装の URL、画面ごとのパス、状態のクエリ名） |
