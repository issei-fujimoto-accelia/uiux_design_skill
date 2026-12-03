# uiux_design_skill

画面を持つプロダクト（Web、iOS、Android）のデザインを、理由の付いた文書と HTML モックとして作るスキル群。
このスキル群の責務は、画面に関する文書（画面要件、画面設計、モック）を作ることだけで、他のスキルや開発の仕組みを前提にしない。
出力の仕様（ファイル、ID、`data-ui`）は [OUTPUTS.md](design-foundation/references/OUTPUTS.md) に定める。要件管理や ID 管理の仕組みに取り込む場合は、取り込む側がこれを参照する。

変更履歴は `release-notes/` を参照（最新：[v0.1.0](release-notes/v0.1.0.md)）。

## install

```shell
npx skills add issei-fujimoto-accelia/uiux_design_skill
# Claude Code の場合
npx skills add issei-fujimoto-accelia/uiux_design_skill -a claude-code
```

<!-- リポジトリの公開先が決まったら、上のパスを確認する -->

## スキル

| スキル | 決めること | 出力 | 人の確認 |
|---|---|---|---|
| design-foundation | 品質方針の解釈、ペルソナ（PSN）、利用状況、コンセプト、全体の規則 | `UI_GUIDELINES.md` 0〜5節 | ① コンセプト |
| design-structure | 操作シナリオ（FLW）、画面（SCR）、遷移、ナビゲーション、配置、操作方法、情報の優先度 | `UX_STRUCTURE.md`、`screens/SCR-N.md` | ② 導線とワイヤー |
| design-visual | 色、文字、余白、角丸、影、動き、共通部品（CMP） | `design-tokens.json`、`UI_GUIDELINES.md` 6〜9節、`components/CMP-N.md` | ― |
| design-mock | HTML モックの初版（Tailwind CSS v4、Web Components） | `docs/D2/mock/` | ― |
| design-revise | 開発者の指摘を「層（規則、トークン、導線、部品、画面）× 操作（追加、変更、削除、移動）」で分類して直す1ラウンド。完成まで繰り返す | 文書、モック、`docs/work/design/revisions/` | ③ モック（完成時） |
| design-review | 機械検査（check）、採点による改善（self-check）、モックと実装の照合（conformance） | `docs/work/design/` | ― |

## 利用フロー

```shell
（入力：ユーザーが指定する要件・概要の文書。docs/design.config.json の inputs に記録する）
    ↓
design-foundation   ペルソナとコンセプトを決める           → 人の確認①
    ↓
design-structure    導線、画面、配置、操作を決める         → 人の確認②
    ↓
design-visual       トークンと共通部品を決める
    ↓
design-mock         モックの初版を作る
    ↓
design-revise       指摘を層 × 操作で分類して直す（ラウンドを繰り返す）→ 人の確認③（完成後、モックは正）
    ↓
design-review self-check   採点と独立採点で品質を上げる
    ↓
（実装：モックに合わせて data-ui を付けて実装する）
    ↓
design-review conformance  モックと実装の差を検出する
```

すべての判断には ID を振り、理由を書く。モックでは `?annotate=1` で、各要素の ID と理由を確認できる。

## ディレクトリ構成（プロジェクト側）

```shell
docs/design.config.json     設定（雛形：`design-foundation/assets/design.config.json`）
docs/D2/
  UI_GUIDELINES.md          品質方針、ペルソナ、コンセプト、規則、共通部品（PSN / UI / CMP）
  UX_STRUCTURE.md           操作シナリオ、画面一覧、遷移、画面をまたぐ規則（FLW / SCR / UI）
  screens/SCR-N.md          画面の詳細設計（領域、状態、操作、文言）
  components/CMP-N.md       部品の詳細設計（構成、受け取る値、状態と変種、大きさ、アクセシビリティ）
  design-tokens.json        トークンの元データ（モックと実装が共用）
  mock/                     モック（承認後は正）
docs/work/design/           記録（正ではない）
  planning/                 インタビューの作業状態
  approvals.md              人の確認の記録
  revisions/R-NN.md         モックの修正ラウンドの記録（R-NN/ に前後のスクリーンショット）
  shots/                    スクリーンショット
  rounds/NN/review.md       self-check の記録
  conformance/              モックと実装の照合結果
  waivers.md                モックと実装の意図的な差
```

## 前提

| ツール | 用途 |
|---|---|
| Python 3.10 以上 | 検査と生成のスクリプト（標準ライブラリのみ） |
| Node.js と `tailwindcss@4`、`@tailwindcss/cli@4` | モックの CSS のビルド（`npm i -D tailwindcss@4 @tailwindcss/cli@4`） |
| Python の `playwright` | スクリーンショットと照合（`pip install playwright && python -m playwright install chromium`） |

## コマンド

`<skills>` はスキルのインストール先（例：`.claude/skills`）。

```shell
python3 <skills>/design-mock/scripts/mock_build.py setup --root .     # モックの雛形を配置
python3 <skills>/design-mock/scripts/mock_build.py build --root .     # トークン → CSS、一覧、Tailwind のビルド
python3 <skills>/design-mock/scripts/shoot.py --root .                # 全画面・全状態の撮影と機械チェック
python3 <skills>/design-review/scripts/design_check.py all --root .   # ID、詳細設計、モックの網羅
python3 <skills>/design-visual/scripts/tokens.py contrast --root .    # コントラスト
python3 <skills>/design-review/scripts/ui_diff.py --root .            # モックと実装の照合
python3 <skills>/design-revise/scripts/impact.py --root . --git        # 変更の影響範囲
python3 <skills>/design-mock/scripts/shoot.py --root . --out <後> --compare <前>   # 前後の比較
python3 -m http.server -d docs/D2/mock 8000                           # モックを開く
```

## 他の仕組みとの関係

- 入力の文書（要件・概要）は読むだけで、編集しない。入力の文書に ID があれば、名前を問わず由来として書く。
- 出力した文書と ID を、要件管理や ID 管理の仕組みに取り込む場合は、取り込む側が [OUTPUTS.md](design-foundation/references/OUTPUTS.md) を参照して登録する。このスキル群は取り込む側を知らない。
- 画面を実装するときに守ってほしいこと（`data-ui`、状態の表示、トークンの使用）は、OUTPUTS.md の4章と、プロジェクトの AGENTS.md に追記する雛形（[AGENTS.snippet.md](AGENTS.snippet.md)）にある。

## プロジェクトの AGENTS.md への追記

スキルの使い方（配置、規則、工程、コマンド）は、スキル側の [GUIDE.md](design-foundation/references/GUIDE.md) にあり、各スキルが最初に読む。
ただし、画面の実装のように design のスキルが動いていない作業では、スキル側の文書は読まれない。そうした作業でも守らせたい規則だけを、プロジェクトの AGENTS.md に追記する。

- 雛形：リポジトリ直下の [AGENTS.snippet.md](AGENTS.snippet.md)。スキルとしてはインストールされないので、このリポジトリから人がコピーし、プロジェクトに合わせて追記する。
- スキルは AGENTS.md と CLAUDE.md を書き換えない。design-foundation は、節がなければ GUIDE.md の「画面を実装するときの規則」を示して追記を提案するだけ。
- CLAUDE.md を使う場合は、`@AGENTS.md` で AGENTS.md を取り込む。

## 書き方

文書は [design-foundation/references/writing.md](design-foundation/references/writing.md) に従って短く書く。プロジェクトに書き方の規則と用語集があれば、そちらを優先する。
