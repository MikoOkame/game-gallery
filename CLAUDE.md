# 作業の決まり（空巡り / game-gallery）

羽結びの過去作の一覧ページ。https://mikookame.github.io/game-gallery/

## 最初に読む：画面の文（N の指示、2026-12-08）

- **コードを書く・直す作業では、手を付ける前に `gamedev-notes` の `ui/ui_text_without_ai_smell.md`（画面の文から AI くささを抜くメモ）を読む。** 画面に出る文は、このメモの型に当たらないように書く。
- 読み方：このセッションに `gamedev-notes` が入っていれば、そのファイルを読む。無ければ `gh api repos/MikoOkame/gamedev-notes/contents/ui/ui_text_without_ai_smell.md -H "Accept: application/vnd.github.raw"` で読む。どちらでも読めなければ、作業の前に N にそう言う。

## ブランチ
- 直したら `main` に commit・push する（main に入れた時点で GitHub Pages に公開される）。上書きの push はしない。
