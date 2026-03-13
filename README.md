# Recipe Diary2-v2

CodeJump入門課題「Recipe Diary」のレシピページを再現実装しました。
Flexboxによる2カラムレイアウトと、レスポンシブ対応の理解を目的としています。

---

## 使用技術
- HTML5
- CSS3（Flexbox）
- レスポンシブ対応（max-width: 834px）
- ress.css（リセットCSS）

---

## 実装内容
- 画像とレシピ説明の2カラムレイアウト（Flexbox）
- 材料リストをdl要素＋flex-wrapで2列表示
- object-fitを用いた画像トリミング
- ボタンの中央配置（inline-block + text-align）
- 834px以下で縦並びに切り替え

---

## 公開URL
https://satoru-tanaka-1977.github.io/codejump-Recipe-Diary2-v2/

---

## 感想
高さ固定とheight: autoの違いなど、仕組みを意識しながら実装しました。
Flexboxの理解がより深まりました。
