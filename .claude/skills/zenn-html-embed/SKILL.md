---
name: zenn-html-embed
description: Zennの記事に、html-embedコードブロック（HTMLとCSS）で図を描いて載せる。記事に図・図解・構成図・フロー図・比較図を入れたいとき、図を作って・図解して・見える化してと頼まれたときに使う
---

Zenn の記事には、Markdown の html-embed コードブロックで図を載せられます。html-embed は、コードブロックに書いた HTML と CSS を図として表示する Zenn の機能（Beta）です。最新の仕様は https://zenn.dev/zenn/articles/markdown-guide の「HTML/CSS の埋め込み」を確認してください。

## 出力
- 必要に応じて、html-embed のコードブロックで作図してください
- 中身は HTML と <style> だけにする（<html>・<head>・<body> は書かない）

## 使えないもの
- JavaScript（<script>、onclick などのイベントハンドラ）。動きは CSS のアニメーションや :hover で表現する
- リンクによるページ移動（<a> は文字として表示されるだけ）
- フォームと入力欄（<form>、<button>、<textarea>、<select>、文字を入力する <input>、contenteditable）。checkbox と radio の <input> は使えるので、タブや開閉は :checked で作る
- 外部のファイル（<link>、@import、Web フォント、<iframe>）

## 画像
- 図は HTML・CSS・インライン SVG で描く
- 画像は、こちらが URL を渡した場合だけ使う。URL を推測して作らない
- 画像には内容が分かる alt を付ける。内容を伝える画像は背景画像にしない

## サイズ
- コードブロック1つあたり 50KB 以内
- 表示する高さは 500px まで（超えた部分は中でスクロール）。PC でもスマホでも 500px 以内に収める

## ライトモードとダークモード
- ダークモードのとき、埋め込みの <html> に data-theme="dark" が付く。[data-theme="dark"] のセレクタで色を切り替え、どちらでも読みやすくする
- 背景色を明示し、文字と背景のコントラストを十分に取る

## PC とスマホ
- 埋め込みの幅は記事の本文の幅（PC で約 700px、スマホで約 340px）
- @media (max-width: 640px) などで、スマホでは縦に並べるなどして、横にはみ出さず読めるようにする

## 読みやすさ
- 余白を取り、文字は 12px 以上にする
- 色だけに頼らず、文字やラベルでも区別できるようにする
- アニメーションは prefers-reduced-motion: reduce のときに止める

## 禁止事項
- Zenn や他のサービスの画面を装う表示、読者を誤解させる表示、激しく点滅する表示
