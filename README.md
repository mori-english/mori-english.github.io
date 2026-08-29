# ウェビナー特典マインドマップ

インタラクティブ・マインドマップ（Markmap形式・1ファイル完結）の公開リポジトリ。

## 公開URL

- 配布用（最短）: https://mori-english.github.io/
- 直リンク: https://mori-english.github.io/mindmap.html

## 更新手順

1. `C:\work\mori-english.github.io\mindmap.html` を新しいファイルに差し替える
2. `git add mindmap.html && git commit -m "update mindmap"`
3. `git push`

数十秒〜1分ほどで反映される。**公開URLは変わらない**ため、配布済みのリンクをそのまま使い続けられる。

## ファイル構成

| ファイル | 役割 |
|---|---|
| `mindmap.html` | 本体。外部依存なしの単一HTML |
| `index.html` | `mindmap.html` へのリダイレクト |
| `.nojekyll` | GitHub Pages の Jekyll 処理を無効化 |

## 特典を追加する場合

このリポジトリに `xxx.html` を置けば `https://mori-english.github.io/xxx.html` で公開される。
