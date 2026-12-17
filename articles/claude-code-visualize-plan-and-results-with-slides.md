---
title: "Claude Codeの実装計画・実装結果を、スライドで一目でわかるようにする"
emoji: "🖼️"
type: "tech"
topics: ["claudecode", "claude", "ai", "marp"]
published: false
---

## この記事でやること

**Claude Codeが返す「実装計画」と「実装結果」を、スライドに自動変換し、テキストを読まなくても変更内容がわかるようにします。**

## 成果物

この記事では、実装計画と実装結果のスライドが作れるようになります。どちらもClaude Codeのスキル（Agent Skills）として用意するので、スラッシュコマンド1つで呼び出せます。

### 実装計画・実装結果のスライド（`/plan-slides`・`/result-slides`）

Claude Codeが出す長いテキストの計画を、1スライド1メッセージのスライドにします。ブラウザで開けるHTMLとして出力されるので、そのままチームやクライアントに共有できます。

| No. | スライド | 中身 |
| --- | --- | --- |
| 1 | タイトル | 何を・なぜ変えるのか（1行） |
| 2 | Before / After | 変更前と変更後の状態を表で比較 |
| 3 | 変更ファイル一覧 | ファイル名・新規 or 修正・変更の意図 |
| 4 | 処理の流れ | 実装ステップを番号付きで最大5つ |
| 5 | 影響範囲・リスク | 壊れうる箇所と確認方法 |
| 6 | 確認してほしいこと | 人間が判断すべき論点（Yes/Noで答えられる形） |

![実装計画スライドの例](/images/claude-code-visual-report/plan-slides.png)

全体の流れはこうです。

```mermaid
flowchart LR
  A[Claude Codeに依頼] --> B[実装計画テキスト]
  B --> C[/plan-slides/]
  C --> D[計画スライドHTML]
  B --> E[実装]
  E --> F[/result-slides/]
  F --> G[結果スライドHTML]
```

:::message
画像のパスは仮置きです。自分で生成したスライドのスクショに差し替えてください。
:::

## 事前準備

必要なのはClaude Codeと、npxで呼べるMarp CLIだけです。

| ツール | 用途 | 準備 |
| --- | --- | --- |
| Claude Code | 実装計画・実装・各コマンドの実行 | インストール済みであること |
| Node.js | npxでツールを実行する | 18以上を推奨 |
| Marp CLI | Markdownのスライドを HTML / PDF に変換 | `npx @marp-team/marp-cli@latest` で都度実行（インストール不要） |

### ディレクトリ構成

プロジェクト直下に、スキルとレポートの置き場所を作ります。`.claude/skills/<スキル名>/SKILL.md` に置いたスキルは、ディレクトリ名がそのままスラッシュコマンド名になります。

```text
my-project/
├── .claude/
│   └── skills/
│       ├── plan-slides/
│       │   └── SKILL.md       # /plan-slides
│       └── result-slides/
│           └── SKILL.md       # /result-slides
└── docs/
    └── ai-reports/            # 生成したスライドの出力先
```

```bash
mkdir -p .claude/skills/plan-slides .claude/skills/result-slides docs/ai-reports
```

`docs/ai-reports/` をコミットしたくない場合は `.gitignore` に追加しておきます。

## スキルの作成と実行

`SKILL.md` を置けば、あとはスラッシュコマンドを打つだけです。プロンプトのポイントは、「分量の上限」と「構成」を固定して毎回同じ形で出させることです。

スキルにしておくと、`/plan-slides` のように明示的に呼べるだけでなく、`description` に書いた状況（「実装計画をスライドにして」など）でClaudeが自動で使ってくれます。

### パターンA-1：実装計画をスライドにする

`.claude/skills/plan-slides/SKILL.md`

```markdown
---
name: plan-slides
description: 直前の実装計画をMarpスライド（HTML）にする。実装計画を図解・スライド化・見える化してほしいと頼まれたときに使う
argument-hint: [計画のタイトル（任意）]
---
この会話で直前に作成した実装計画を、非エンジニアにも伝わるMarpスライドに変換してください。
まだ実装はしないでください。タイトル: $ARGUMENTS

# 出力
- docs/ai-reports/plan-YYYYMMDD-HHMM.md に保存
- 先頭にMarpのフロントマター（marp: true / theme: default / paginate: true）を付ける
- 保存後に npx @marp-team/marp-cli@latest <保存したファイル> -o <同名の.html> を実行
- 最後にHTMLのパスだけを返す

# 構成（6枚固定）
1. タイトル：何を・なぜ変えるかを1行で
2. Before / After：変更前と変更後の状態を2列の表で
3. 変更ファイル：ファイル名 / 新規or修正 / 意図 の表
4. 処理の流れ：実装ステップを番号付きで最大5つ
5. 影響範囲・リスク：壊れうる箇所と確認方法
6. 確認してほしいこと：人間がYes/Noで答えられる問いの形で

# ルール
- 1スライド1メッセージ。箇条書きは最大5行、1行40文字以内
- コードは載せない。関数名・ファイル名はインラインコードのみ
- Mermaidは使わない（Marpは標準で描画しないため）
- 計画にないことは書かない。不明点は6枚目に回す
```

使い方は次のとおりです。

1. Claude Codeに「まだ実装せず、実装計画だけ出して」と依頼する（プランモードで計画を出した場合は、承認せずに通常モードに戻す）
2. `/plan-slides カート画面の送料表示改善` のように実行する
3. 返ってきたHTMLをブラウザで開き、内容を確認してから実装を指示する

### パターンA-2：実装結果をスライドにする

実装後は、会話の記憶ではなく `git diff` を根拠にまとめさせます。実際の変更と報告がずれにくくなります。

`.claude/skills/result-slides/SKILL.md`

```markdown
---
name: result-slides
description: 実装結果をgit diffからMarpスライド（HTML）にする。実装後に変更内容をまとめて・レポートにしてと頼まれたときに使う
argument-hint: [比較元ブランチ（省略時はmain）]
---
実装結果をレビュー用のMarpスライドにまとめてください。
比較元: $ARGUMENTS（空なら main）

# 手順
1. git diff --stat <比較元> と git diff <比較元> を実行し、実際の変更を把握する
2. 直前の実装計画があれば、計画と実際の差分を洗い出す
3. docs/ai-reports/result-YYYYMMDD-HHMM.md に保存し、marp-cliでHTMLに変換する

# 構成（5枚固定）
1. やったこと：1行サマリーと変更ファイル数・追加/削除行数
2. 計画との差分：計画どおり / 変えた点 / やらなかった点 の表
3. ファイル別の変更：ファイル名 / 何を変えたか（1行）の表
4. 動作確認：実行したテスト・コマンドと結果（実行していないものは「未確認」と明記）
5. 残課題：レビュアーに見てほしい箇所

# ルール
- diffにない変更は書かない
- 箇条書きは最大5行、1行40文字以内、コードは載せない
```

実装が終わったら `/result-slides` を打つだけです。PRの説明欄に結果スライドのリンクやPDF（`--pdf` オプションで出力可能）を添付すると、レビューが楽になります。

## まとめ

Claude Codeの計画や結果は、「読む」より「見る」形にするだけで、確認の手間も認識のずれも減らせます。

- 実装計画は `/plan-slides` で6枚のスライドにして、実装前に方針を合意する
- 実装結果は `/result-slides` で git diff を根拠にまとめ、計画との差分も見せる

### Tips

- 毎回自動で作らせたい場合は、`CLAUDE.md` に「実装計画を出したら plan-slides スキルでスライドも作ること」と書いておく
- 逆に勝手に呼ばれたくない場合は、`SKILL.md` のフロントマターに `disable-model-invocation: true` を足すと、`/plan-slides` と打ったときだけ動くようになる
- スライドが冗長になるときは、枚数と「1行40文字以内」の上限をさらに厳しくする
- スライドはPDFにも書き出せるので（`--pdf`）、エンジニア以外のメンバーへの報告にもそのまま使える