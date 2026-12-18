---
title: "Claude Codeの実装計画・実装結果を、スライドで一目でわかるようにする"
emoji: "🖼️"
type: "tech"
topics: ["claudecode", "claude", "ai", "marp"]
published: false
---

## この記事でやること

**Claude Codeが返す「実装計画」と「実装結果」を、スライドに自動変換し、テキストを読まなくても変更内容がわかるようにします。**

```html-embed
<div class="w" role="img" aria-label="Claude Codeが返す長文の実装計画・実装結果を、スキルで6枚のスライドに変換し、1スライド1メッセージで一目でわかるようにする様子">
  <div class="p">
    <div class="h">Before<span>長文のテキストを読む</span></div>
    <div class="txt"><div class="scroll">
      <i style="width:90%"></i><i style="width:70%"></i><i style="width:85%"></i><i style="width:40%"></i><i style="width:95%"></i><i style="width:60%"></i><i style="width:80%"></i><i style="width:50%"></i>
      <i style="width:90%"></i><i style="width:70%"></i><i style="width:85%"></i><i style="width:40%"></i><i style="width:95%"></i><i style="width:60%"></i><i style="width:80%"></i><i style="width:50%"></i>
    </div><div class="msg">長くて見づらい…</div></div>
    <div class="cap">実装計画・実装結果</div>
  </div>
  <div class="mid">
    <div class="a"></div>
    <code>/plan-slides<br>/result-slides</code>
  </div>
  <div class="p">
    <div class="h">After<span>スライドで見る</span></div>
    <div class="deck">
      <div class="s s1"><b>1 / 6</b><strong>タイトル</strong><em>何を・なぜ変えるか</em></div>
      <div class="s s2"><b>2 / 6</b><strong>Before / After</strong><em>変更前 → 変更後</em></div>
      <div class="s s3"><b>3 / 6</b><strong>変更ファイル</strong><em>新規 or 修正・意図</em></div>
      <div class="s s4"><b>4 / 6</b><strong>処理の流れ</strong><em>① → ② → ③</em></div>
      <div class="s s5"><b>5 / 6</b><strong>影響範囲・リスク</strong><em>壊れうる箇所と確認方法</em></div>
      <div class="s s6"><b>6 / 6</b><strong>確認してほしいこと</strong><em>Yes / No で答える</em></div>
    </div>
    <div class="cap">1スライド1メッセージ</div>
  </div>
</div>
<style>
  .w{--bg:#f7f8fa;--fg:#1f2328;--sub:#59636e;--pn:#fff;--bd:#d0d7de;--ln:#c9d1d9;--ac:#2f62c9;--acbg:#eaf1ff;--ar:#8a94a0;
    background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif;font-size:14px;line-height:1.4;
    padding:20px 16px;border-radius:12px;display:grid;grid-template-columns:minmax(0,1fr) 110px minmax(0,1fr);align-items:center;gap:0 4px}
  [data-theme="dark"] .w{--bg:#16191d;--fg:#e6edf3;--sub:#9da7b3;--pn:#22272e;--bd:#444c56;--ln:#4a525c;--ac:#8db1ff;--acbg:#1c2a44;--ar:#7d8794}
  .w *{box-sizing:border-box}
  .p{min-width:0}
  .h{font-weight:700;font-size:14px;margin-bottom:6px}
  .h span{font-weight:400;font-size:12px;color:var(--sub);margin-left:6px}
  .cap{font-size:12px;color:var(--sub);text-align:center;margin-top:6px}
  .txt,.deck{height:150px;border:1px solid var(--bd);border-radius:8px;background:var(--pn);overflow:hidden;position:relative}
  .txt{padding:10px 12px}
  .scroll{animation:up 8s linear infinite}
  .scroll i{display:block;height:7px;border-radius:4px;background:var(--ln);margin-bottom:9px}
  .msg{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);white-space:nowrap;font-size:14px;font-weight:700;color:#b42318;background:#fff1f0;border:2px solid #b42318;border-radius:999px;padding:6px 14px;box-shadow:0 2px 8px rgba(0,0,0,.15);opacity:0;animation:pop 6s infinite}
  [data-theme="dark"] .msg{color:#ffb4ab;background:#3a1d1b;border-color:#ffb4ab}
  .msg::after{content:"";position:absolute;left:50%;bottom:-8px;margin-left:-6px;border-top:8px solid currentColor;border-left:6px solid transparent;border-right:6px solid transparent}
  @keyframes pop{0%,20%{opacity:0;transform:translate(-50%,-50%) scale(.8)}28%{opacity:1;transform:translate(-50%,-50%) scale(1.06)}32%,80%{opacity:1;transform:translate(-50%,-50%) scale(1)}88%,100%{opacity:0;transform:translate(-50%,-50%) scale(.95)}}
  .mid{display:flex;flex-direction:column;align-items:center;gap:8px}
  .mid code{font-family:ui-monospace,Menlo,Consolas,monospace;font-size:12px;color:var(--ac);text-align:center;line-height:1.5}
  .a{width:70px;height:2px;position:relative;background:linear-gradient(90deg,var(--ar) 50%,transparent 0) 0 0/8px 2px repeat-x;animation:flow .8s linear infinite}
  .a::after{content:"";position:absolute;right:-6px;top:-5px;border-left:8px solid var(--ar);border-top:6px solid transparent;border-bottom:6px solid transparent}
  .deck{border:2px solid var(--ac);background:var(--acbg)}
  .s{position:absolute;inset:0;padding:12px 14px;display:flex;flex-direction:column;justify-content:center;gap:6px;opacity:0;animation:show 12s infinite}
  .s b{position:absolute;top:8px;right:10px;font-size:12px;font-weight:400;color:var(--sub)}
  .s strong{font-size:17px;color:var(--ac)}
  .s em{font-style:normal;font-size:13px;padding:6px 8px;border-radius:6px;background:var(--pn);border:1px solid var(--bd)}
  .s2{animation-delay:2s}.s3{animation-delay:4s}.s4{animation-delay:6s}.s5{animation-delay:8s}.s6{animation-delay:10s}
  @keyframes show{0%{opacity:0;transform:translateX(12px)}3%,14%{opacity:1;transform:none}17%,100%{opacity:0;transform:translateX(-12px)}}
  @keyframes up{to{transform:translateY(-50%)}}
  @keyframes flow{to{background-position:8px 0}}
  .w:hover .s,.w:hover .scroll,.w:hover .a,.w:hover .msg{animation-play-state:paused}
  @media (max-width:640px){
    .w{grid-template-columns:minmax(0,1fr);gap:10px 0;padding:16px 12px}
    .txt,.deck{height:120px}
    .mid{flex-direction:row;justify-content:center}
    .a{width:2px;height:28px;background:linear-gradient(180deg,var(--ar) 50%,transparent 0) 0 0/2px 8px repeat-y;animation-name:flowv}
    .a::after{right:-5px;top:auto;bottom:-6px;border-top:8px solid var(--ar);border-left:6px solid transparent;border-right:6px solid transparent;border-bottom:0}
    .mid code br{display:none}
    .s strong{font-size:15px}
  }
  @keyframes flowv{to{background-position:0 8px}}
  @media (prefers-reduced-motion:reduce){
    .s,.scroll,.a,.msg{animation:none}
    .s1,.msg{opacity:1}
  }
</style>
```
### 成果物

この記事では、実装計画と実装結果のスライドが作れるようになります。
どちらもClaude Codeのスキル（Agent Skills）として用意するので、スラッシュコマンド1つで呼び出せます。

Claude Codeが出す長いテキストの計画を、1スライド1メッセージのスライドにします。
ブラウザで開けるHTMLとして出力されるので、そのままチームやクライアントに共有できます。

| No. | スライド | 中身 |
| --- | --- | --- |
| 1 | タイトル | 何を・なぜ変えるのか（1行） |
| 2 | Before / After | 変更前と変更後の状態を表で比較 |
| 3 | 変更ファイル一覧 | ファイル名・新規 or 修正・変更の意図 |
| 4 | 処理の流れ | 実装ステップを番号付きで最大5つ |
| 5 | 影響範囲・リスク | 壊れうる箇所と確認方法 |
| 6 | 確認してほしいこと | 人間が判断すべき論点（Yes/Noで答えられる形） |

【実装計画スライド】
@[speakerdeck](5f333a9dde1e45988a4e65f9a9e40074)


【実装結果スライド】
@[speakerdeck](aace02e0f2c044289683132e1caa6f8a)

全体の流れ。

```html-embed
<div class="f" role="img" aria-label="Claude Codeに依頼すると実装計画テキストができる。実装前は /plan-slides で計画スライドHTMLを作り、実装後は /result-slides で結果スライドHTMLを作る流れ">
  <div class="tag">依頼</div>
  <div class="n">Claude Codeに依頼</div><div class="a"></div>
  <div class="n d1">実装計画<small>テキスト</small></div><div></div><div></div>
  <div class="tag">実装前</div>
  <div class="n sk d2">/plan-slides<small>スキル</small></div><div class="a"></div>
  <div class="n out d3">計画スライド<small>HTML</small></div><div></div><div></div>
  <div class="tag">実装後</div>
  <div class="n d4">実装</div><div class="a"></div>
  <div class="n sk d5">/result-slides<small>スキル</small></div><div class="a"></div>
  <div class="n out d6">結果スライド<small>HTML</small></div>
</div>
<style>
  .f{--bg:#f7f8fa;--fg:#1f2328;--sub:#59636e;--nb:#fff;--bd:#c3cad3;--sk:#2f62c9;--skbg:#eaf1ff;--ok:#23864d;--okbg:#eaf7ef;--ar:#8a94a0;--hl:#e08a00;
  background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif;font-size:14px;line-height:1.4;
  padding:20px 16px;border-radius:12px;display:grid;grid-template-columns:64px minmax(0,1fr) 36px minmax(0,1fr) 36px minmax(0,1fr);gap:16px 0;align-items:center}
  [data-theme="dark"] .f{--bg:#16191d;--fg:#e6edf3;--sub:#9da7b3;--nb:#22272e;--bd:#4a525c;--sk:#8db1ff;--skbg:#1c2a44;--ok:#6fd49a;--okbg:#17321f;--ar:#7d8794;--hl:#f5b94a}
  .f *{box-sizing:border-box}
  .tag{grid-column:1;font-size:12px;font-weight:700;color:var(--sub)}
  .n{min-width:0;text-align:center;padding:10px 6px;border:2px solid var(--bd);background:var(--nb);border-radius:8px;font-weight:600;animation:hl 7s infinite}
  .n small{display:block;font-size:12px;font-weight:400;color:var(--sub)}
  .sk{border-color:var(--sk);background:var(--skbg);border-radius:999px;font-family:ui-monospace,Menlo,Consolas,monospace}
  .out{border:4px double var(--ok);background:var(--okbg)}
  .a{height:2px;margin:0 6px 0 4px;position:relative;background:linear-gradient(90deg,var(--ar) 50%,transparent 0) 0 0/8px 2px repeat-x;animation:flow .8s linear infinite}
  .a::after{content:"";position:absolute;right:-6px;top:-5px;border-left:8px solid var(--ar);border-top:6px solid transparent;border-bottom:6px solid transparent}
  .d1{animation-delay:1s}.d2{animation-delay:2s}.d3{animation-delay:3s}.d4{animation-delay:4s}.d5{animation-delay:5s}.d6{animation-delay:6s}
  @keyframes hl{0%,12%{box-shadow:0 0 0 4px var(--hl);transform:translateY(-2px)}16%,100%{box-shadow:none;transform:none}}
  @keyframes flow{to{background-position:8px 0}}
  .f:hover .n,.f:hover .a{animation-play-state:paused}
  @media (max-width:640px){
  .f{grid-template-columns:minmax(0,1fr) 22px minmax(0,1fr) 22px minmax(0,1fr);gap:8px 0;padding:16px 10px;font-size:12px}
  .tag{grid-column:1/-1;margin-top:6px}
  .n{padding:8px 4px}
  .a{margin:0 5px 0 2px}
  }
  @media (prefers-reduced-motion:reduce){.n,.a{animation:none}}
</style>
```

:::message
画像のパスは仮置きです。自分で生成したスライドのスクショに差し替えてください。
:::

### 今回使う設計資料

この記事では、ECサイトの実装計画書を設計資料として使います。このうち **WBS 1.1「モノレポ、Docker Compose（PostgreSQL、Mailpit）、.env.example」** を実際に実装します。

計画書をClaude Codeに渡し、WBS 1.1の実装計画を立ててもらうところから始めます。

::::details ECサイト 実装計画書
````markdown
# ECサイト 実装計画書

## 1. 概要

洋服・シューズ・バッグを扱う Créer の EC サイトを、Claude での実験用 Web アプリとして作る。クラウドには置かず、開発用 PC の localhost で起動して使う。アプリは Next.js（TypeScript）、データは Docker で動かす PostgreSQL に持ち、決済は実際の請求を行わないデモ決済とする。

**背景**

- PC 向けワイヤーフレーム（購入導線・会員・コンテンツ・サポートの全画面）ができている
- Claude での実験に使うため、誰でも手元ですぐ起動でき、データを何度でも初期化できる環境が必要
- 会員登録はメールアドレスとパスワードで行う。実験中は、開発時だけ有効なテスト用ログインで登録を省いて操作できるようにする

**目的**

- ワイヤーフレームの世界観（グレー基調、写真が主役）を実装し、実際に操作できる EC サイトにする
- コマンド数個で起動し、サンプルデータ入りの状態にすぐ戻せるようにする
- メールアドレスとパスワードで登録・ログインでき、開発時はテスト用ログインですぐに入れるようにする
- 商品・在庫・注文・会員・コンテンツを自作の管理画面で操作できるようにする

**スコープ**

| 区分 | 内容 |
| --- | --- |
| 対象 | PC 版の購入者向け全画面（購入導線、会員、コンテンツ、サポート・法務） |
| 対象 | 管理画面（商品・在庫・注文・顧客・コンテンツ・お問い合わせ） |
| 対象 | メールアドレスとパスワードによる会員登録・ログイン、開発時だけ有効なテスト用ログイン |
| 対象 | デモ決済による購入手続きと注文管理 |
| 対象 | localhost での起動手順、サンプルデータの投入と初期化、自動テスト |
| 対象外 | クラウドへのデプロイ、独自ドメイン、本番運用・監視 |
| 対象外 | 実際のカード決済、実際のメール送信、Google などの外部アカウントによるログイン |
| 対象外 | スマホ版の個別デザイン（レスポンシブ対応のみ）、実店舗との在庫同期、ポイント、多言語 |

## 2. 要求定義

ブランドとして目指すこと（ビジネス要求）と、使う人が求めること（ユーザー要求）を分け、それぞれを第5章の機能に対応づける。

**ビジネス要求**

| ID | 要求 | 達成の目安 | 対応する要件 |
| --- | --- | --- | --- |
| BR-01 | Créer の世界観（グレー基調、写真が主役）を表現し、ブランドの認知を高める | ワイヤーフレームどおりの画面構成とトーンで公開できる | F-01〜F-06、F-21〜F-24 |
| BR-02 | 会員登録のハードルを下げ、リピート購入につなげる | メールアドレスとパスワードだけで、1画面で登録できる | F-13〜F-16 |
| BR-03 | サイズ違いによる返品・問い合わせを減らす | 洋服は実寸表、シューズは cm 表記で選べる | F-07〜F-09 |
| BR-04 | 商品・注文・会員のデータを自社で持ち、画面と機能を自由に作れるようにする | すべてのデータがローカルの PostgreSQL にあり、出力・初期化できる | 第3章、第6章 |
| BR-05 | 1名でも更新・運用できるようにする | 商品・在庫・注文・Lookbook・Journal を管理画面だけで更新できる | F-30〜F-35 |
| BR-06 | 決済方式をあとから差し替えられるようにする | デモ決済を実決済に替えても、注文処理のコードを変えずに済む | F-11、F-12 |

**ユーザー要求**

| ID | 利用者 | 要求 | 対応する要件 |
| --- | --- | --- | --- |
| UR-01 | 購入者 | 洋服・シューズ・バッグを、色・サイズ・素材で絞り込んで探したい | F-03、F-04 |
| UR-02 | 購入者 | 自分のサイズが合うか、購入前に判断したい | F-07〜F-09 |
| UR-03 | 購入者 | 会員登録やログインを、メールアドレスとパスワードですぐに済ませたい | F-13〜F-15 |
| UR-04 | 購入者 | 会員登録せずに購入もしたい | F-11 |
| UR-05 | 会員 | 注文履歴・配送状況・お気に入りを一か所で確認したい | F-17〜F-20 |
| UR-06 | 運営担当 | 新作・特集・Lookbook をエンジニアに頼まずに更新したい | F-30、F-34 |
| UR-07 | 運営担当 | 注文の状態（入金・発送・キャンセル）を管理画面で変えたい | F-32 |

## 3. システム構成

すべてを開発用 PC の中で動かす。ストアフロントと管理画面は2つの Next.js アプリとして起動し、PostgreSQL とメール確認用の Mailpit は Docker Compose で動かす。

*Diagram: 1台の PC の中で、アプリ2つと DB をまとめて動かす (システム構成 · localhost 上のアプリ2つと Docker)*

外部のサービスとはつながらず、起動後はインターネットに接続しなくても動く。メールは実際には送らず Mailpit で受け取り、決済はアプリの中で完結するデモ決済とする。

| 領域 | 採用技術 | 理由・補足 |
| --- | --- | --- |
| アプリ | Next.js（App Router、TypeScript） | 画面と API を1つのコードで作る |
| リポジトリ構成 | モノレポ（pnpm workspaces）：store、admin、共通パッケージ（DB・業務ロジック） | 2つのアプリで型と DB アクセスを共有する |
| DB | PostgreSQL（Docker Compose） | データは Docker のボリュームに保存。注文と在庫の整合性をトランザクションで守る |
| DB アクセス・移行 | Prisma | スキーマから型を生成。サンプルデータの投入と初期化もコマンドで行う |
| 認証 | Better Auth（メールアドレスとパスワード） | パスワードはハッシュ化して保存。確認メールとパスワード再設定のメールは Mailpit に届く。開発時はテスト用ログインを有効にする |
| 画像 | ローカルフォルダ（uploads/） | Git には含めない。サンプル画像だけリポジトリに置く |
| メール | Mailpit | 外には送らず、ブラウザで届いたメールを確認する |
| 検索 | PostgreSQL の全文検索 ＋ pg\_trgm | 日本語の部分一致検索 |
| 起動 | pnpm のスクリプトと .env.example | Docker の起動、DB の作成、サンプルデータ投入、アプリ2つの起動をまとめて行う |
| テスト | Vitest（単体）、Playwright（E2E） | 金額計算・在庫引き当て、購入と登録の流れ |
| 秘密情報 | .env.local | 認証用の秘密鍵など。Git には含めない |

## 4. 画面と実装方式

ワイヤーフレームの購入者向け画面はすべて自社で実装する。購入手続きもワイヤーフレームどおり3ステップ（配送先・支払い・確認）で作れる。管理画面と、メールアドレス登録で増える画面（メール確認・パスワード再設定）はワイヤーフレームがまだないため、WBS 0.2 で作る。

**購入者向け画面（ストアフロント）**

| 画面 | 描画方式 | 対応する機能 |
| --- | --- | --- |
| トップ | サーバー描画＋キャッシュ（管理画面で更新したら作り直す） | F-01、F-02、F-05、F-06 |
| 商品一覧（カテゴリ別）・検索結果 | サーバー描画。絞り込み条件は URL に持つ | F-03、F-04 |
| 商品詳細（シューズ・バッグ / 洋服） | サーバー描画＋キャッシュ。在庫だけは表示のたびに取得 | F-07〜F-09、F-19、F-20 |
| カートドロワー・カート | カートは DB に保存。未ログイン時は Cookie のカート ID で識別 | F-10 |
| 購入手続き（配送先・支払い・確認）・注文完了 | 表示のたびに描画。ゲスト購入可 | F-11、F-12 |
| 会員登録・メール確認・プロフィール入力・登録完了・ログイン・パスワード再設定・テスト用ログイン（開発時のみ） | 表示のたびに描画。メールアドレスとパスワードで登録・ログイン | F-13〜F-15 |
| マイページ・注文履歴・注文詳細・会員情報・アドレス帳・お気に入り・退会 | ログイン必須。表示のたびに描画 | F-16〜F-19 |
| 支払い方法 | 初版では表示しない（実決済と一緒に第2段階） | F-27 |
| Lookbook・About・Journal | サーバー描画＋キャッシュ | F-21〜F-23 |
| FAQ・配送と返品・特定商取引法・規約・プライバシー・404 | サーバー描画＋キャッシュ | F-24 |
| お問い合わせ（入力・確認・完了） | 表示のたびに描画 | F-25 |

**管理画面（新規）**

| 画面 | 内容 | 対応する機能 |
| --- | --- | --- |
| ログイン | メールアドレスとパスワードでログイン。管理者として登録したアカウントだけ通す | F-35 |
| ダッシュボード | 今日の注文数と金額、未発送の注文、在庫が少ない商品 | F-32 |
| 商品一覧・商品編集 | 商品、色・サイズのバリエーション、画像、サイズ表、公開状態 | F-30 |
| 在庫 | SKU ごとの在庫数、入荷・調整の記録 | F-31 |
| 注文一覧・注文詳細 | 状態の変更（発送済み・キャンセル）、配送番号の登録 | F-32 |
| 顧客一覧・顧客詳細 | 注文履歴、ニュースレター同意、退会処理 | F-33 |
| コンテンツ | 告知バー、トップの特集、Lookbook、Journal、FAQ | F-34 |
| お問い合わせ | 一覧、対応状況、メモ | F-36 |
| スタッフ・設定 | 管理者の追加と権限、送料、操作ログ | F-35 |

## 5. 機能要件

初版（MVP）は「必須」をすべて作り、「推奨」は遅れた場合に後回しにする。決済はデモ決済（F-12）とし、実決済・保存カード・ポイントは第2段階とする。

**購入者向け**

| ID | 機能 | 概要 | 優先度 |
| --- | --- | --- | --- |
| F-01 | 共通レイアウト | 告知バー、ヘッダー（NEW IN / CLOTHING / SHOES / BAGS / LOOKBOOK / ABOUT）、フッター、404 | 必須 |
| F-02 | トップページ | ヒーロー、カテゴリ3枠、New In、特集、Lookbook、ブランドストーリー | 必須 |
| F-03 | 商品一覧・絞り込み | カテゴリ別一覧、種類タブ、色・サイズ・素材・価格・在庫での絞り込み、並び替え、もっと見る | 必須 |
| F-04 | 検索 | 検索オーバーレイ、入力中の候補表示、検索結果、0件時の案内 | 必須 |
| F-05 | 特集ブロック | トップの特集とおすすめ商品を管理画面から差し替える | 必須 |
| F-06 | ニュースレター登録 | 初回訪問時のモーダルとフッターから登録し、配信同意と日時を記録 | 必須 |
| F-07 | 商品詳細（シューズ・バッグ） | 画像ギャラリー、色・cm サイズの選択、在庫切れ表示、関連商品 | 必須 |
| F-08 | 商品詳細（洋服） | XS〜XL の選択、モデル着用情報、素材・お手入れ、Styled With | 必須 |
| F-09 | サイズ表 | 商品ごとの実寸表（着丈・身幅・肩幅・袖丈）を表示 | 必須 |
| F-10 | カート | ドロワーとページ、数量変更、クーポン入力、ギフト指定。ログイン時に未ログイン時のカートを統合 | 必須 |
| F-11 | 購入手続き | 配送先・配送日時・支払い・確認の3ステップ、ゲスト購入可。確定時に在庫を引き当て、注文番号を発行 | 必須 |
| F-12 | デモ決済 | 実際の請求をしない決済。テスト用カード番号で成功・失敗を再現し、カード番号は保存しない。決済処理は差し替え可能な部品として作る | 必須 |
| F-13 | メールアドレス登録・ログイン | メールアドレスとパスワードで登録し、確認メールのリンクで有効化する。ログイン、パスワード再設定、ログイン試行の回数制限 | 必須 |
| F-14 | 登録時のプロフィール入力 | 初回ログイン時にフリガナ・電話・生年月日・規約同意を入力 | 必須 |
| F-15 | ログイン導線・セッション | ヘッダーの ACCOUNT、カート、注文完了からログインへ誘導。ログアウト | 必須 |
| F-16 | 退会 | パスワードで本人確認後に退会。個人情報を削除し、注文記録は匿名化して残す | 必須 |
| F-17 | 注文履歴・詳細 | 注文一覧、配送状況、配送番号、再購入 | 必須 |
| F-18 | 会員情報・アドレス帳 | 氏名・電話・お届け先の編集、既定のお届け先 | 必須 |
| F-19 | お気に入り | 商品詳細のハートで登録し、一覧で確認・カート追加 | 必須 |
| F-20 | 最近見た商品 | ブラウザに保存し、商品詳細に表示 | 推奨 |
| F-21 | Lookbook | 一覧・詳細、Shop the look | 必須 |
| F-22 | About | ブランドストーリー（Our Design / Materials / History） | 必須 |
| F-23 | Journal | 記事一覧・詳細、カテゴリ、紹介商品 | 推奨 |
| F-24 | FAQ・法務ページ | FAQ、配送・返品、特定商取引法、規約、プライバシーポリシー | 必須 |
| F-25 | お問い合わせ | 入力・確認・完了の3ステップ、注文番号・画像添付、受付メール | 必須 |
| F-26 | 通知メール | 注文確認・発送・キャンセル・お問い合わせ受付のメールを Mailpit で受け取り、内容を確認できる | 必須 |
| F-27 | 支払い方法の保存 | カードを保存して次回の購入で使う | 第2段階 |
| F-28 | ポイント・会員ランク | 購入額に応じた付与と利用 | 第2段階 |
| F-29 | 実店舗との在庫同期 | スマレジとの在庫同期 | 第2段階（実店舗がある場合） |
| F-37 | テスト用ログイン（開発時のみ） | サンプルの会員・管理者を選ぶだけでログインできる。開発環境でだけ有効で、本番用のビルドでは画面ごと無効にする | 必須 |

**管理画面**

| ID | 機能 | 概要 | 優先度 |
| --- | --- | --- | --- |
| F-30 | 商品管理 | 商品とバリエーション（色×サイズ＝SKU）の登録・編集、画像アップロード、サイズ表、公開・非公開、CSV 一括登録 | 必須 |
| F-31 | 在庫管理 | SKU ごとの在庫数、入荷・調整の記録、在庫が少ない商品の一覧 | 必須 |
| F-32 | 注文管理 | 注文の検索、状態変更（支払い済み→発送済み→完了、キャンセル）、配送番号の登録、ダッシュボード | 必須 |
| F-33 | 顧客管理 | 顧客の検索、注文履歴、ニュースレター同意、退会処理 | 必須 |
| F-34 | コンテンツ管理 | 告知バー、トップの特集、Lookbook、Journal、FAQ の編集と公開予約 | 必須 |
| F-35 | スタッフ・設定 | 管理者の追加と権限（管理者・スタッフ）、送料の金額、操作ログ | 必須 |
| F-36 | お問い合わせ管理 | 一覧、対応状況、社内メモ | 必須 |

## 6. データ要件

すべてのデータを PostgreSQL の1つの DB に持ち、Prisma のスキーマで管理する。商品は「商品（スタイル）」と「バリエーション（色×サイズ＝SKU）」の2層で持ち、在庫と注文は SKU 単位で扱う。

| 領域 | テーブル | 主な項目 |
| --- | --- | --- |
| 商品 | products | 商品名、URL 名、カテゴリ（洋服・シューズ・バッグ）、説明、素材、お手入れ、モデル着用情報、公開状態、公開日時 |
| 商品 | product\_variants | SKU、色、サイズ、価格、元の価格、並び順 |
| 商品 | product\_images ・ size\_charts | 画像のファイルパスと代替テキスト ・ サイズごとの実寸（着丈・身幅・肩幅・袖丈） |
| 商品 | collections ・ collection\_products | New In、特集などの商品のまとまりと並び順 |
| 在庫 | inventory\_levels ・ inventory\_movements | SKU ごとの在庫数 ・ 増減の記録（入荷、調整、注文、キャンセル、操作者） |
| 会員 | users | メール、パスワードのハッシュ、メール確認日時、氏名、フリガナ、電話、生年月日、規約同意日時、退会日時 |
| 会員 | addresses ・ favorites ・ sessions | お届け先 ・ お気に入り ・ ログインセッションと確認・再設定用のトークン（Better Auth） |
| 会員 | newsletter\_subscribers | メール、同意日時、配信停止日時 |
| カート | carts ・ cart\_items | 会員 ID または Cookie のカート ID、有効期限 ・ SKU、数量 |
| 注文 | orders | 注文番号、会員 ID（ゲストは空）、メール、状態、小計・送料・値引き・合計、お届け先、配送希望日時、ギフト指定 |
| 注文 | order\_items | SKU、購入時点の商品名・色・サイズ・価格、数量 |
| 注文 | payments | 決済方式（公開時は demo）、状態、金額、決済側の参照番号 |
| 注文 | shipments ・ coupons | 配送会社、配送番号、発送日時 ・ クーポンコード、値引き方法、期間 |
| コンテンツ | announcements ・ home\_features ・ lookbooks ・ journal\_posts ・ faqs | 告知バー、トップの特集、Lookbook（着用商品との紐づけ）、Journal、FAQ。公開日時を持つ |
| 運用 | admin\_users ・ audit\_logs | 管理者のメール・パスワードのハッシュと権限 ・ 管理画面での変更（誰が、いつ、何を） |
| 運用 | contact\_inquiries ・ settings | お問い合わせと対応状況 ・ 送料などの設定 |

- 金額は円の整数で持ち、税込価格とする
- 注文明細には購入時点の商品名・価格をコピーして持ち、あとで商品を変えても注文は変わらない
- 在庫の引き当ては注文確定と同じトランザクションで行い、行ロックで売り越しを防ぐ
- カード番号はデモ決済でも保存しない。実決済でも決済代行の画面で入力させ、自社の DB には通さない
- 退会時は個人情報を削除し、注文記録は会計上必要な範囲で匿名化して残す

## 7. 非機能要件

実験用なので、本番の可用性よりも「すぐに起動できること」と「同じ状態に戻せること」を優先する。

| 区分 | 要件 | 実現方法 |
| --- | --- | --- |
| 再現性 | 新しい PC でも README どおりに30分以内で起動できる | Docker Compose、.env.example、起動スクリプト、Node.js のバージョン固定 |
| 再現性 | コマンド1つでサンプルデータ入りの初期状態に戻せる | DB の作り直しとシード投入をまとめたスクリプト |
| 実験のしやすさ | 画面をブラウザ操作で確実に辿れる | ボタンや入力欄に説明的なラベルとテスト用 ID を付ける。デモ決済のテスト用カード番号を README に載せる |
| 性能 | 画面の表示がもたつかない | サーバー描画、画像の自動リサイズ、DB の索引 |
| セキュリティ | 秘密情報を Git に入れない | .env.local を .gitignore に入れる |
| セキュリティ | 管理画面を守る | 管理者アカウントのみ、権限ごとの操作制限、操作ログ。テスト用ログインは開発環境でだけ有効 |
| セキュリティ | 基本的な攻撃への対策 | パスワードのハッシュ化（Argon2）、ログイン試行の回数制限、CSRF 対策、入力の検証、アップロード画像の形式とサイズの制限 |
| データ | 実在の個人情報を入れない | サンプルの商品・会員・注文などは各10件の架空データにする |
| 品質 | 壊れたことにすぐ気づける | 型チェック、単体テスト（金額計算・在庫引き当て）、E2E テスト（購入・登録）を GitHub Actions で実行 |
| アクセシビリティ | キーボードと読み上げで操作できる | 画像の代替テキスト、コントラスト比、フォーカス表示 |

## 8. 運用コスト

クラウドを使わないため、月額費用は原則かからない。使うツールはいずれも無料で使えるものを選んでいる。

| 項目 | 費用 | 補足 |
| --- | --- | --- |
| Next.js、PostgreSQL、Prisma、Mailpit、Playwright | 無料 | オープンソース |
| Docker Desktop | 利用条件を確認 | 会社の規模によっては有料プランの契約が必要になるため、WBS 0.1 で確認する |
| GitHub Actions | 無料枠の範囲内を想定 | プライベートリポジトリでは実行時間に上限がある |

保守は、実験を始める前に依存ライブラリを更新してテストが通ることを確認する程度（月 1 回、1〜2 時間）を見込む。

## 9. 前提条件・制約・リスク

最大のリスクは作業量である。クラウドの構築と本番運用がなくなった分、開発は約 16 週で終わる見込み。

**前提条件**

- 開発は1名で行い、スマレジ在庫同期の移行（2027/1/31 完了予定）の後に着手する
- 開発用 PC に Node.js、pnpm、Docker が入れられる
- 開発用 PC で Docker Desktop を使える（必要なら有料プランを契約できる）
- 商品写真・商品情報はサンプル（仮画像・架空の商品）でよい

**制約**

- localhost でしか動かないため、他の人が自分の PC から使うにはリポジトリを取得して起動する必要がある
- テスト用ログインは開発環境でだけ有効にし、本番用のビルドでは画面ごと無効にする
- ログインと登録はメールアドレスとパスワードのみとし、Google などの外部アカウントには対応しない

**リスクと対策**

| リスク | 影響 | 対策 |
| --- | --- | --- |
| 作業量が見積もりを超える | 完成が遅れる | 推奨機能（F-20、F-23）と CSV 一括登録を後回しにする。管理画面は既製の UI 部品で作る |
| 在庫の売り越し | 同時注文で在庫がマイナスになる | 注文確定のトランザクション内で行ロック。同時購入のテストを書く |
| 環境差で起動できない | 実験を始められない | バージョン固定、起動前のチェックスクリプト、別の PC での起動確認 |
| 実験でデータが壊れる | 次の実験に影響する | 初期化コマンドでいつでも同じ状態に戻せるようにする |
| パスワードの漏えい・総当たり | 不正ログイン | パスワードをハッシュ化して保存し、ログイン試行に回数制限を設ける |

## 10. スケジュール・WBS・未決事項

2027年2月1日に着手し、16週後の5月23日に完成させる。管理画面を先に作り、そこで登録した商品データで購入者向け画面を作る順番にする。

- 期限は各 Step の最終日（日曜）の 24:00 とする
- 各 Step の終わりには、その時点までの機能が localhost で動き、サンプルデータもそろっている状態にする
- 遅れた場合は F-20（最近見た商品）、F-23（Journal）、CSV 一括登録を後回しにする

*Chart: 16週で作り、5月23日に完成する (実装スケジュール · 16週（2027/2/1〜5/23）)*

**WBS**

| WBS | 作業 | 成果物・完了条件 | 期限 |
| --- | --- | --- | --- |
| **0** | **要件確定・設計** | **未決事項がすべて決まっている** | **2027/2/7** |
| 0.1 | 実装計画書のレビューと決定事項の反映（下表） | 確定した計画書 |  |
| 0.2 | 管理画面と、メール登録関連画面のワイヤーフレーム | 管理画面の全画面 |  |
| **1** | **開発環境・DB** | **起動コマンドでアプリ2つと DB が立ち上がる** | **2027/2/14** |
| 1.1 | モノレポ、Docker Compose（PostgreSQL、Mailpit）、.env.example | リポジトリ |  |
| 1.2 | Prisma スキーマ、サンプルデータ（商品・会員・注文・Lookbook・Journal・FAQ・お問い合わせ 各10件）の投入と初期化のコマンド | スキーマ、シード |  |
| 1.3 | GitHub Actions（型チェック、テスト）、金額計算・在庫引き当ての共通処理 | パイプライン、テスト |  |
| **2** | **デザイン基盤** | **全ページでヘッダー・フッターが共通表示される** | **2027/2/21** |
| 2.1 | 配色（グレー）・フォント・余白の定義、ボタン・入力欄などの部品 | 部品一式 |  |
| 2.2 | 告知バー、ヘッダー、フッター、404（F-01） | 共通レイアウト |  |
| **3** | **管理画面：商品・在庫** | **管理画面から商品を登録し、在庫を設定できる** | **2027/3/7** |
| 3.1 | 管理者ログインと権限、操作ログ（F-35） | ログイン、権限 |  |
| 3.2 | 商品・バリエーション・画像・サイズ表の編集（F-30） | 商品編集画面 |  |
| 3.3 | 在庫と入荷・調整の記録（F-31） | 在庫画面 |  |
| **4** | **トップ・一覧・検索** | **トップから商品を探して絞り込める** | **2027/3/14** |
| 4.1 | トップの各セクション（F-02、F-05） | トップページ |  |
| 4.2 | 商品一覧・絞り込み、検索（F-03、F-04） | 一覧・検索ページ |  |
| **5** | **商品詳細・カート** | **商品をカートに入れて数量を変えられる** | **2027/3/21** |
| 5.1 | 商品詳細（2種）とサイズ表（F-07〜F-09） | 商品詳細ページ |  |
| 5.2 | カートドロワー・カート、ニュースレター登録（F-10、F-06） | カート、モーダル |  |
| **6** | **会員登録・ログイン** | **メールアドレスで登録・ログインし、マイページを使える** | **2027/4/4** |
| 6.1 | Better Auth による登録・ログイン・メール確認・パスワード再設定（F-13、F-15） | ログイン・ログアウト |  |
| 6.2 | プロフィール入力、登録完了、退会、開発時のテスト用ログイン（F-14、F-16、F-37） | 各画面 |  |
| 6.3 | マイページ、会員情報、アドレス帳、カートの統合（F-18） | 各画面 |  |
| **7** | **購入手続き・デモ決済** | **デモ決済で注文が確定し、在庫が減る** | **2027/4/18** |
| 7.1 | 配送先・配送日時・支払い・確認、ゲスト購入（F-11） | 購入手続き画面 |  |
| 7.2 | 決済の差し替え口とデモ決済（F-12） | 決済部品、テスト用カード番号 |  |
| 7.3 | 注文確定・在庫引き当て、注文完了、注文履歴（F-17） | 同時購入のテストが通る |  |
| **8** | **管理画面：注文・顧客・コンテンツ** | **発送までを管理画面で処理できる** | **2027/5/2** |
| 8.1 | 注文管理とダッシュボード（F-32） | 注文画面 |  |
| 8.2 | 顧客管理、お問い合わせ管理（F-33、F-36） | 顧客・問い合わせ画面 |  |
| 8.3 | コンテンツ管理（F-34） | コンテンツ画面 |  |
| **9** | **コンテンツ・法務・問い合わせ** | **全コンテンツページが表示できる** | **2027/5/9** |
| 9.1 | Lookbook、About、Journal（F-21〜F-23） | 各ページ |  |
| 9.2 | FAQ・法務ページ、お問い合わせ（F-24、F-25） | 各ページ、フォーム |  |
| **10** | **メール・お気に入り** | **注文から発送までのメールが Mailpit に届く** | **2027/5/16** |
| 10.1 | メール送信とテンプレート（F-26） | 通知メール |  |
| 10.2 | お気に入り、最近見た商品（F-19、F-20） | 各機能 |  |
| **11** | **総合テスト・仕上げ** | **別の PC で README どおりに起動でき、テストがすべて通る** | **2027/5/23** |
| 11.1 | E2E テスト（検索から購入、メールアドレス登録、ゲスト購入、発送処理） | テスト結果 |  |
| 11.2 | サンプルデータの見直し（各10件がそろっているか）、表示とアクセシビリティの確認 | シード、確認結果 |  |
| 11.3 | README（起動・初期化・テスト用カード番号・画面一覧） | README |  |

**決定事項**

| 項目 | 決定内容 | 決定日 |
| --- | --- | --- |
| ログイン方式 | Google ログインは使わず、メールアドレスとパスワードで登録・ログインする | 2026/12/18 |
| 開発用のテストログイン | 開発時だけ有効なテスト用ログインを用意する（F-37） | 2026/12/18 |
| Docker の実行環境 | Docker Desktop を使う | 2026/12/18 |
| サンプルデータの量 | 商品・会員・注文・Lookbook・Journal・FAQ・お問い合わせをそれぞれ10件ずつ用意する | 2026/12/18 |
| 配送日時の選択肢 | お届け日は注文日の3日後〜14日後から選ぶ（指定なしも可）。時間帯は指定なし・午前中・14〜16時・16〜18時・18〜20時・19〜21時 | 2026/12/18 |
| 送料 | 全国一律で、金額は管理画面で設定する（初期値 800 円）。送料無料の条件は設けず、告知バーとカートの「あと○円で送料無料」は表示しない | 2026/12/18 |


````
::::

## 事前準備

必要なのはClaude Codeと、npxで呼べるMarp CLIだけです。VS Codeでスライドを確認したい場合は、Marp for VS Codeも入れておきます。

| ツール | 用途 | 準備 |
| --- | --- | --- |
| Claude Code | 実装計画・実装・各コマンドの実行 | インストール済みであること |
| Node.js | npxでツールを実行する | 18以上を推奨 |
| Marp CLI | Markdownのスライドを HTML / PDF に変換 | `npx @marp-team/marp-cli@latest` で都度実行（インストール不要） |
| Marp for VS Code | 保存したスライドのmdを VS Code でプレビュー | VS Codeの拡張機能から「Marp for VS Code」をインストール（任意） |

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

### 1：実装計画をスライドにする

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

1. Claude Codeに「ECサイト 実装計画書のWBS 1.1について、まだ実装せず実装計画だけ出して」と依頼する（プランモードで計画を出した場合は、承認せずに通常モードに戻す）

![実装計画](/images/claude-code-visualize-plan-and-results-with-slides/image2.png)

![実装計画](/images/claude-code-visualize-plan-and-results-with-slides/image3.png)

1. `/plan-slides WBS 1.1 VPSの初期設定` のように実行する
2. `/docs/ai-reports/`に保存されたmdをmarpで開き、内容を確認してから実装を指示する

【実装計画スライド】
@[speakerdeck](5f333a9dde1e45988a4e65f9a9e40074)

#### Marpでの開き方

開き方は2通りあります。普段VS Codeを使っているなら、拡張機能が手軽です。

**VS Codeで開く（Marp for VS Code）**

1. VS Codeの拡張機能で「Marp for VS Code」をインストールする
2. `docs/ai-reports/` に保存された `plan-YYYYMMDD-HHMM.md` を開く
3. エディタ右上の「プレビューを横に表示」アイコンを押す（または `Cmd + K` → `V`、Windowsは `Ctrl + K` → `V`）

フロントマターに `marp: true` が入っているので、プレビューがそのままスライドとして表示されます。

![実装結果](/images/claude-code-visualize-plan-and-results-with-slides/image4.png)

**ブラウザで開く（Marp CLI）**

拡張機能を入れずに見たい場合は、Marp CLIのサーバーモードを使います。

```bash
npx @marp-team/marp-cli@latest -s docs/ai-reports
```

`http://localhost:8080/` を開くとファイルの一覧が出るので、見たいmdを選びます。mdを保存し直すと表示も更新されます。

### 2：実装結果をスライドにする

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

【実装結果】

![実装結果](/images/claude-code-visualize-plan-and-results-with-slides/image5.png)

![実装結果](/images/claude-code-visualize-plan-and-results-with-slides/image6.png)

実装が終わったら `/result-slides` を打つだけです。PRの説明欄に結果スライドのリンクやPDF（`--pdf` オプションで出力可能）を添付すると、レビューが楽になります。

【実装結果スライド】
@[speakerdeck](aace02e0f2c044289683132e1caa6f8a)

## まとめ

Claude Codeの計画や結果は、「読む」より「見る」形にするだけで、確認の手間も認識のずれも減らせます。

- 実装計画は `/plan-slides` で6枚のスライドにして、実装前に方針を合意する
- 実装結果は `/result-slides` で git diff を根拠にまとめ、計画との差分も見せる

## 他の使い道

### 1. バグ調査の報告（`/bug-slides`）

不具合の原因を調べてもらったあと、調査結果をスライドにします。原因と直し方を一目で伝えられるので、修正するかどうかをすぐ決められます。

| No. | スライド | 中身 |
| --- | --- | --- |
| 1 | 現象 | 何が起きているか・再現手順 |
| 2 | 原因 | 原因の箇所と、なぜ起きるのか |
| 3 | 修正案 | 修正方法の候補と、それぞれの影響範囲 |
| 4 | 再発防止 | 追加するテストやチェック |

### 2. コードベースの紹介資料（`/codebase-slides`）

新しく入ったメンバーや引き継ぎ相手に、プロジェクトの全体像を説明するスライドを作ります。コードを読ませてから作るので、古くなったドキュメントより実態に近い内容になります。

| No. | スライド | 中身 |
| --- | --- | --- |
| 1 | 概要 | 何をするシステムか（1行）と主な機能 |
| 2 | 技術スタック | 言語・フレームワーク・DB・外部サービスの表 |
| 3 | ディレクトリ構成 | 主要なディレクトリと役割 |
| 4 | 主な処理の流れ | 代表的な1機能のリクエストから応答まで |
| 5 | 最初に読むファイル | 理解の起点になるファイル3〜5個 |

### 3. 週次の作業報告（`/weekly-slides`）

`git log` を根拠に、1週間分の変更を報告用スライドにまとめます。結果スライドと同じく、実際のコミットをもとにするので、書き漏れや盛りすぎを防げます。

| No. | スライド | 中身 |
| --- | --- | --- |
| 1 | 今週のサマリー | 主な成果を3行で |
| 2 | 完了したこと | 機能・修正ごとの表（PR番号付き） |
| 3 | 進行中・持ち越し | 終わっていない作業と理由 |
| 4 | 来週の予定 | 次にやることと相談したいこと |

`/weekly-slides` では、手順に `git log --since="1 week ago" --oneline` の実行を入れておくと、期間を決めてまとめさせやすくなります。

### Tips

- 毎回自動で作らせたい場合は、`CLAUDE.md` に「実装計画を出したら plan-slides スキルでスライドも作ること」と書いておく
- 逆に勝手に呼ばれたくない場合は、`SKILL.md` のフロントマターに `disable-model-invocation: true` を足すと、`/plan-slides` と打ったときだけ動くようになる
- スライドが冗長になるときは、枚数と「1行40文字以内」の上限をさらに厳しくする
- スライドはPDFにも書き出せるので（`--pdf`）、エンジニア以外のメンバーへの報告にもそのまま使える