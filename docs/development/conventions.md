# 実装規約

## 1. file:// で動くこと

購入者は zip を解凍して `index.html` を直接開く、または OBS のブラウザソースで「ローカルファイル」として読み込む。
(GitHub Pages の https URL からも読み込まれる。`docs/release/github-pages.md`。file:// で動けば https でも動くので、基準は file:// のまま)
このとき origin が `null` になるため、以下は **動かない**。

| NG | 代わり |
|---|---|
| `<script type="module">` / `import` | 通常の `<script src="app.js">` |
| `fetch('data.json')` | JS 内に定数で持つ |
| CDN・Google Fonts | 同梱する(ライセンス確認必須)かシステムフォント。同梱するフォントは `shared/fonts/<id>/` を正本にし、使うツールの `assets/fonts/<id>/` にコピーして `assets/fonts/<id>/…` で読む(`scripts/fonts.py`。`../../shared/` は zip で壊れる) |
| BroadcastChannel で別ページと同期 | 1ページ内で完結させる |

設定の同期(OBS とブラウザの間)は、https で開いたときだけ出す追加機能。file:// では出さない。保存の決まりは [storage.md](storage.md)、同期の設計は [settings-sync.md](../architecture/settings-sync.md)。

## 2. OBS 前提のレイアウト

- 画面は **1920x1080 固定のステージ** を作り、ウィンドウサイズに合わせて拡大縮小する
- OBS 内(`window.obsstudio` が存在)では背景透過。通常ブラウザではプレビュー用の背景を出す
  - プレビュー用の背景は市松模様(`repeating-conic-gradient(#8a8a8a 0 25%, #a8a8a8 0 50%) 0 0 / 24px 24px`)で、透明な部分だと分かるようにする(tracker / deco-poko / dbd-perks。roulette だけはピンクのまま)
- 操作パネルは同じページの右側に置き、OBS の **クロップ** で配信画面から隠す
  - OBS の「対話」ウィンドウにはクロップ前のページ全体が表示されるので、そこで操作できる
  - 別ページ+同期方式は file:// で通信手段がないため採用しない

## 3. 効果音

- 音声ファイルを同梱すると素材ライセンス問題が出るため、まずは Web Audio API で合成する
- OBS で音を拾うにはブラウザソースの「OBSを介して音声を制御する」をオン

## 4. バージョン

- `tool.json` の `version` を正本とし、画面の隅にも表示する(問い合わせ時の特定用)
- 版の上げ方(2026-10-26 ぶらんち決定。全ツール共通):
  - minor(1.6.0 → 1.7.0): 新しい道具や仕組みを足したとき(例: 新しいペン、消しゴムの種類、スポイト、保存の形式が変わる)
  - patch(1.6.0 → 1.6.1): 小さな使い勝手・見た目の調整・不具合の修正(例: 太さを道具ごとに覚える、ツヤの出し方を戻す、重なり方の修正、軽くする)
  - major(1.x → 2.0.0): 今の使い方や保存した絵が引き継げなくなる大きな作り直しのとき
  - 迷ったら patch。有償版(edition ブランチ)は無料版の版を取り込んだときに同じ版にそろえる(`editions.md`)
