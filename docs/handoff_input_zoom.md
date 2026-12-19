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

3. **切り分け（N、iPhone 実機）**：72f00a5（`maximum-scale=1` なし、再読込ボタンあり）では、中のボタンも欄も押せる。欄に触ると拡大される。
   → ボタンが押せなくなった原因は `maximum-scale=1`。再読込ボタン（ec27962）ではない。なぜ `maximum-scale=1` で押せなくなるのかは分かっていない（パソコンの Chromium では再現しない）。
4. **欄に触れた間だけ `maximum-scale=1` を入れる**（N の了承、12/19）。`index.html` の `withZoomGuard`・`zoomLock`。
   - iPhone・iPad のときだけ、読み込んだ HTML の doctype の直後に短いスクリプトを入れる。中で入力欄（`input`・`textarea`・`select`・contenteditable・それを包む `label`）に指が触れたら（touchstart）、外側に postMessage で知らせる。スクリプトは動き出してすぐ自分の `<script>` 要素を消す。
   - 外側はその知らせで viewport に `maximum-scale=1` を足す。中で欄にフォーカスが移ったら 0.5 秒後に外す。フォーカスが来なければ 1.5 秒で外す。
   - 書き出しは `src.value` を使うので、このスクリプトは入らない。
   - パソコンの Chromium（`devices['iPhone 13']`、タップ）で確かめたのは仕組みだけ：触れると viewport が変わって 0.5 秒で戻る、中は standards モードのまま、中のボタンは押せる。**拡大が止まるか、ボタンが押せるままかは iPhone 実機でしか分からない。**

## 次にやること
- N に iPhone で確かめてもらう：羽結びのセーブ・ロード欄に触れて拡大されないか。欄に触れた直後に読み込みボタンなどが押せるか。
- 止まらなかったとき（知らせがフォーカスに間に合わない）：欄からフォーカスが外れた時に `maximum-scale=1` を一瞬入れて、拡大を戻す。打っている間は拡大されるが、拡大されたまま残らなくなる。ただしその一瞬にボタンを押すと押せない恐れがある。
- 確認は iPhone 実機でしかできない。パソコンで「直った」と言わない。

## 関係するもの
- メモ：`gamedev-notes` の `graphics/iphone_only_rendering_bugs.md` §4「iframe の中で開くとき」（今の状況を書いてある。直ったら書き直す）。
- 決まり：HTML Viewer の `CLAUDE.md`（main に入れた時点で Pages に公開。画面の文は `ui/ui_text_without_ai_smell.md` を読んでから）。
