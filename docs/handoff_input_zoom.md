# 引き継ぎ：iPhone で中のページの入力欄に触ると拡大される（2026-12-19）

## 症状（N が iPhone で確かめた）
- 羽結び（`MikoOkame/hanemusubi-dev` の `dist/HaneMusubi_dev.html`）のセーブ・ロード欄（`#xferIn` の textarea）に触ると、画面が拡大される。
- **Safari で直接開くと起きない。HTML Viewer（https://mikookame.github.io/html-viewer/）を通して開くと起きる。** → HTML Viewer 側を直す。
- 羽結び側は対策済み：欄の文字は 16px、viewport に `maximum-scale=1`（と `user-scalable=no`）。

## やったこと
1. HTML Viewer の `index.html` 5 行目の viewport に `maximum-scale=1` を足した（4f0516c）。
   見立て：iframe の中のページの viewport は使われず、外側の viewport が効く（実機では未確認）。
2. **N から「読み込んだ HTML の中のボタンが全部押せなくなった」**。すぐ外した（72f00a5）。今の viewport は元のまま：
   `width=device-width, initial-scale=1, viewport-fit=cover`

## まだ分からないこと
- ボタンが押せなくなった原因が 1 なのか、同じ日の 13:04 に別セッションが入れた「再読込」ボタン（ec27962。`#reloadBtn` と `loadHtml(src.value, true)`）なのか、切り分けていない。
- パソコンの Chromium（playwright、`devices['iPhone 13']`、タップ）では、どちらの版でも中のボタンは押せた。iPhone 実機でしか再現しない。
- **最初にやること：72f00a5 が Pages に出た状態で、N に iPhone でボタンが押せるか確かめてもらう。** 押せれば `maximum-scale=1` が原因、押せなければ ec27962 を疑う。

## 次の手の候補（N に聞いてから）
- `maximum-scale=1` が原因なら、別のやり方で止める。例：入力欄に触れた時だけ viewport を差し替えて戻す、フォーカスが外れた時に拡大を戻す、など（どれも未検証）。
- 確認は iPhone 実機でしかできない。パソコンで「直った」と言わない。

## 関係するもの
- メモ：`gamedev-notes` の `graphics/iphone_only_rendering_bugs.md` §4「iframe の中で開くとき」（今の状況を書いてある。直ったら書き直す）。
- 決まり：HTML Viewer の `CLAUDE.md`（main に入れた時点で Pages に公開。画面の文は `ui/ui_text_without_ai_smell.md` を読んでから）。
