# The Princess's Cake Cabinet

ヴィクトリアン調のデザインで、ケーキのデコレーションを3Dで試せるブラウザアプリです。
スマホ(縦画面)での操作を中心に作っています。

A browser-based 3D cake decoration planner with a Victorian look, designed mainly for phones. Includes Christmas and Halloween themed decorations, and a Japanese / English language switch (top-right button).

## できること / Features

- ケーキの種類・2段ケーキ・ロールケーキ(ブッシュ・ド・ノエル。チョコ/ホワイトチョコ)
- 生クリームの絞り(口金・ボーダー・側面)、フルーツ、飾りのトッピング
- 側面のリボン・レース、ドリップ(チョコ・ホワイト・ストロベリー・キャラメル・濃い紫・カボチャ色)、ティアラ(金・銀)など
- テーマ別のデコレーション(絞り込み表示)
  - クリスマス: サンタ、スノーマン、ツリー、お菓子の家、柊、ベル、チョコの雪の結晶など
  - ハロウィン: ジャックランタン、骸骨、黒猫、お化け、コウモリ、目玉、三日月とお化け屋敷のチョコプレート、クモの巣(上面・側面)、「Happy Halloween」のメッセージ、ハロウィン色のロウソク
- 置いたものの移動・回転・削除、元に戻す
- ケーキを切り替えても、ロール型と丸型それぞれのデコレーションを覚えていて、戻すと復活
- 作業中のデザインの自動保存(同じ端末・ブラウザ内)
- デザインの保存と比較、カードにしてPNG保存(「Happy Halloween!」などの文言)
- 日本語 / English の切り替え(右上のボタン。初回はブラウザの言語で自動判定、選んだ言語は記憶)
- BGM(アプリ内で合成)

## メモ / Notes

- 保存データはブラウザ(localStorage)に残ります。サイトデータを消すと一緒に消えるので、大切な作品はPNGカードで保存してください。

## 使い方 / Usage

`index.html` をブラウザで開くだけで動きます。
GitHub Pages で公開する場合は、リポジトリの Settings → Pages で `main` ブランチのルートを選んでください。

Three.js (r128) と Google Fonts は CDN から読み込むため、インターネット接続が必要です。

## Credits

© 2026 FILWEN
Planning & Creative Direction: FILWEN
Developed with Claude (Anthropic)
