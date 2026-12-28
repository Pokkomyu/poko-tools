# 道具の設定を OBS と普段のブラウザで同期する(設計)

状態: 設計(2026-12-28)。実装は未着手。保存そのものの決まりは [storage.md](../development/storage.md) が正本で、この文書は「別の保存場所へ運ぶ」部分だけを決める。

## 1. 何を解くか

道具の設定は localStorage に入る。OBS の内蔵ブラウザと普段のブラウザは保存も cookie も別なので、普段のブラウザで作った設定は OBS に出ない。今は書き出し/取り込みのファイルで運ぶしかない。

これを「OBSと同期」ボタン 1 つで運べるようにする。対象はぽこに限らず、道具を使う配信者本人。

## 2. 決定(2026-12-28 devuser)

| 項目 | 決定 | 却下した案と理由 |
|---|---|---|
| 経路 | サーバー(pokonya の会員 API)を介す | 貼り付け式は手間が残る |
| 合言葉 | 不要 | 合言葉+中継は「localStorage 間の同期にそこまで要らない」 |
| 無料版(`pokkomyu.github.io`)からの通信 | 受ける(別オリジン許可) | — |
| 容量 | 同期側で分割などはせず、下絵の大きさに上限を置く(storage.md §7) | — |
| OBS の中のログイン | させない | 設定しているのは配信者本人以外ありえない |
| OBS に貼る URL の中身 | 1 回きりの登録コード | 鍵そのものは、URL が映り込みやシーン書き出しで漏れると取り消すまで使われる |
| サーバーに置く時間 | DB に保存し、OBS を開いた時に自動で受け取る | メモリに 10 分だけ置く案は、受け取りを毎回手で押すことになる |
| 規約・プライバシーポリシー | 両方に追記する(文面は実装の段で確認) | — |
| ボタン | 「OBSと同期」1 つ | 「送る」「受け取る」を最初から並べると意味が伝わらない |
| OBS の対応 OS | Windows・macOS。Linux の OBS は確認対象外 | — |

秘密(talk-gacha の部屋の鍵など、storage.md §5 の `:secret`)は同期で運ばない。

## 3. 登場するもの

| 記号 | 場所 | 例 |
|---|---|---|
| G | `https://pokkomyu.github.io` | 無料版 `/poko-tools/tools/<tool>/` |
| H | `https://hoshino-poko.com` | プラス版・talk-gacha・会員 API・経由ページ `/tools/sync/` |
| F | `file://` | BOOTH の zip |
| OBS | OBS の内蔵ブラウザ(G または H を開く) | ブラウザソース・カスタムブラウザドック |

F では同期を出さない。書き出し/取り込みを案内する。

### 「ログイン済みなら本人確認は要らないのでは」への答え

操作としては要らない。追加のログインはさせない。ただし仕組みは要る。H のログイン(cookie `poko_session`、SameSite=Lax)は、別サイトの G からの通信にも、保存領域が別の OBS にも届かないためである。そこで、ログイン済みの H から本人確認を持ち出す手段を 2 つ置く。

- G 向け: 短時間だけ有効な引換券(§4)
- OBS 向け: 1 回きりの登録コードと、交換で得る端末鍵(§5)

## 4. 引換券(G → H の本人確認)

1. 道具(G)が乱数 32 byte の verifier を作り、sessionStorage に置く。`cc = base64url(SHA-256(verifier))`。
2. 道具が H の経由ページ `/tools/sync/?mode=send|recv|pair&tool=<tool>&from=pages&id=<id>&cc=<cc>` へ移る。
3. 経由ページは未ログインなら `/api/members/auth/login?next=/tools/sync/` へ送る。クエリは sessionStorage `poko-sync-relay` に退避し、ログインをまたいで戻す。
4. 経由ページが「<表示名> として <道具名> の設定を送ります/受け取ります」と出し、押されたら `POST ticket` で引換券を得る。
5. `location.replace(<戻り先>#sync_ticket=<券>)` で道具へ戻る。道具は fragment をすぐ消す。
6. 道具は `Authorization: Bearer t.<券>.<verifier>` で slot を読み書きする。

守ること:

- 券は verifier に束縛する。券だけ盗んでも使えない。
- 戻り先 URL は受け取らない。`tool`・`from`・`id` から固定の表で組み立てる(任意の URL へ券を送らせない)。
- 券は 120 秒・1 回・1 道具・1 方向(`dir`)。
- 経由ページは `X-Frame-Options: DENY`。
- 会員の状態が `revoked` の人は使えない。

## 5. OBS の連携(登録コード → 端末鍵)

1. 普段のブラウザで「OBSと同期」を押す。未連携なら手順を出す(§8)。
2. 「URL をコピー」で `POST pair-code` を呼び、`<道具の URL>#sync_pair=<コード>` をクリップボードに入れる。コードは 900 秒・1 回。
3. 配信者が OBS のその道具の URL 欄に貼る。
4. OBS 側の道具が `POST pair` でコードを端末鍵に交換し、localStorage `poko-sync-v1:secret` に保存する。fragment は消す。
5. 以後、OBS は `Authorization: Bearer d.<端末鍵>` で slot を読み書きする。

守ること:

- 端末鍵は origin ごとに 1 つ(ユーザー × origin)。その origin の全道具で共通。talk-gacha の部屋の鍵や、プラス版の配信権の OBS トークンとは別物で、流用しない。
- サーバーは鍵の SHA-256 だけを持つ。1 人 10 本まで。180 日使われなければ失効。
- コードは OBS の中(`window.obsstudio` がある)でだけ受け付ける。すでに鍵があれば無視する。
- 連携時は「<表示名> の OBS として連携しました」と出す。表示は操作パネル側だけで、配信に映る側には出さない。
- 経由ページ `/tools/sync/` に連携中の OBS の一覧(作成日・最終利用日)と「取り消す」「すべて取り消す」を置く。
- OBS のキャッシュ削除や PC の入れ替えで鍵が消えたら、URL を作り直して貼り直す。

### 漏れた時の影響

| 漏れたもの | 影響 | 対処 |
|---|---|---|
| 登録コード入り URL(使用後) | なし(使用済み) | — |
| 登録コード入り URL(未使用・15 分以内) | 他人の OBS が連携できる | 一覧に見覚えのない OBS が出る → 取り消す |
| 端末鍵 | その人の道具の設定を読み書きできる(秘密は含まない) | 取り消す |
| 引換券 | verifier が無ければ使えない | 120 秒で失効 |

## 6. サーバー(pokonya `/api/members/settings-sync/`)

`SETTINGS_SYNC_ENABLED=1` で有効(既定 0)。既存の nginx `location ^~ /api/members/` に乗る。`client_max_body_size 1m`。

| メソッド | 道 | 認証 | 内容 |
|---|---|---|---|
| POST | `ticket` | cookie + Origin=H | `{"tool","dir","from","cc"}` → 券。1 人 10 回/10 分 |
| POST | `pair-code` | cookie + Origin=H | 登録コード。1 人 5 回/10 分 |
| GET | `devices` | cookie | 連携中の OBS 一覧 |
| DELETE | `devices/{id}`・`devices` | cookie + Origin=H | 取り消し |
| POST | `pair` | 登録コード | 端末鍵を返す。超過は 409 `sync_device_limit`。失敗は IP ごと 10 回/10 分で 429 |
| PUT | `slot?tool=` | Bearer | 封筒を保存し `rev` を返す |
| GET | `slot?tool=` | Bearer | 封筒と `rev`。`If-None-Match` が一致すれば 304 |
| DELETE | `slots` | cookie + Origin=H | その人の保存を全部消す |
| OPTIONS | 上の Bearer 系 | — | 204 |

- 本文は storage.md §6 の封筒。`Content-Length` 必須、786,432 byte を超えたら 413。サーバーは中身を解釈しない(形式名と大きさだけ見る)。
- CORS: 許可する Origin は `https://pokkomyu.github.io` と `MEMBERS_SITE_ORIGIN` の完全一致だけ。`Vary: Origin`、`Access-Control-Allow-Methods: GET, PUT, POST`、`Access-Control-Allow-Headers: Authorization, Content-Type, If-None-Match`、`Access-Control-Expose-Headers: ETag`、`Access-Control-Max-Age: 600`。`Allow-Credentials` は付けない(cookie は別オリジンから受けない)。エラー応答にも付ける。
- 全応答に `Cache-Control: no-store` と `X-Content-Type-Options: nosniff`。
- audit_log に `sync_put`・`sync_get`・`sync_pair`・`sync_revoke` を残す(中身は残さない)。

### 表

| 表 | 列 |
|---|---|
| `sync_devices` | `id`・`uid`・`key_hash`・`origin`・`created_at`・`last_used_at`・`revoked_at` |
| `sync_slots` | `uid`・`tool`・`envelope`(BLOB)・`rev`・`size`・`updated_at`・`source_device`(普段のブラウザは NULL)。主キー `(uid, tool)` |

券と登録コードは短命なのでメモリに置く(再起動で消えてよい)。

pokonya は今 `CREATE TABLE IF NOT EXISTS` だけで、列を後から変える仕組みが無い。表の入れ方は pokonya 側で決まる migration の方針(コラボ部屋の設計で検討中)に従う。

### 保存の上限と消し方

- 1 人 16 道具まで、合計 8 MiB まで。超えたら 413 `sync_quota`。
- 全体が 1 GiB を超えたら新規の保存を 507 で断る。
- 180 日読み書きの無い保存は消す。会員の退会・`revoked` でも消す。
- 本人は `/tools/sync/` の「サーバーの設定を消す」でいつでも消せる。

## 7. 送る・受け取るの動き

- 送る: 道具が今の設定を封筒にして `PUT slot`。同じ道具の前の保存は上書きする(後から送った方が勝つ)。
- OBS の自動受け取り: 道具を読み込んだ時に 1 回だけ `GET slot`。サーバーの `rev` が、自分が最後に取り込んだ/送った `rev` と違い、送り主が自分でなければ取り込む。取り込み前の設定は `:before-import` に退避し、操作パネルに「元に戻す」を出す。ポーリングはしない(開き直す=OBS の「現在のページを再読込」で反映)。
- 普段のブラウザの受け取り: ボタンを押した時だけ。勝手に上書きしない。
- 取り込みは storage.md §6 の順(形式 → 版 → 検査 → 退避 → 保存)。検査に落ちたら何も変えない。

この節の「DB に保存して自動で受け取る」は、設計レビュー後に devuser が選んだ形である。レビュー時点の案(メモリに 10 分)からの差分は §6 の表 `sync_slots`・上限・消し方と、この節の自動受け取りで、実装前の監査で見直す対象になる。

## 8. 画面

道具の設定欄に「OBSと同期」ボタンを 1 つ置く。押すとその場に小さな欄が開く。

未連携(初回):

```text
はじめに(1 回だけ)
1. [ URL をコピー ]
2. OBS でこの道具のソースを右クリック → プロパティ → 「URL」欄に貼って OK
   (ドックで使っている場合: ドック → カスタムブラウザドック の URL 欄)
3. OBS 側に「連携しました」と出たら完了。URL は元に戻してかまいません
```

連携後は同じ欄に「OBS へ送る」「OBS から受け取る」と、最後に送った日時を出す。OBS の中で開いている時は「ブラウザへ送る」だけを出す(受け取りは自動)。

- F では欄の代わりに「ファイルから開いている時は同期できません。書き出し/取り込みを使ってください」と出す。
- OBS では JS のダイアログが出ないので、確認は自前の欄で行う。

## 9. 道具側の実装

- 共通 JS は `shared/storage/poko-sync.js`(`PokoSync`)。正本は `shared/`、各道具の `assets/` へコピーする(conventions.md)。
- API の接続先は定数 `https://hoshino-poko.com`。
- ログインをまたぐ間の状態は sessionStorage `poko-sync-pending`。
- 同期は https で開いた時だけ出す追加機能で、無くても道具は全部動く。

## 10. 重さ(devuser の問いへの答え)

| 問い | 答え |
|---|---|
| 1 回の同期の通信 | API 4 回+経由ページ 1 回。設定だけなら数 KB〜100 KB、下絵つきで最大 768 KiB |
| OBS の自動受け取り | 読み込みごとに 1 回。変わっていなければ 304(数百 byte) |
| サーバーの保存量 | 連携 1 本 約 200 byte(1 人 10 本まで)。設定は 1 人最大 8 MiB、全体 1 GiB で頭打ち |
| 想定回数 | 全体で 1 日数十回。常時接続もポーリングも無い |
| 引換券だけの実装の大きさ | サーバー約 150 行、経由ページ約 120 行、道具側約 80 行 |
| 同期全体 | pokonya 約 500 行+試験約 400 行+表 2 つ、経由ページ約 300 行、`poko-sync.js` 約 350 行、各道具約 30 行 |

行数は見積もりで、実測ではない。

## 11. 進め方と分担

設計レビュー役と監査は Fable、実装は Opus。push・PR・migration・本番反映は devuser。

| 段 | 中身 | repo |
|---|---|---|
| docs | この文書と storage.md | poko-tools |
| 段 0 | OBS の localStorage が再起動・シーン切替で残るかの実測(確認ページと手順) | devuser・ぽこ |
| P1 | `poko-store.js`・`shared-sync.py`・ルーレット・書き出し/取り込みの画面 | poko-tools |
| P2a | dbd-perks・cosmic-countdown・tracker(保存形式は変えない) | poko-tools |
| P2b | deco-poko(下絵の上限と通知)→ プラス版へ | poko-tools |
| P3 | talk-gacha の秘密の分離・封筒 | wp-poko |
| P4a | `members/settings_sync/`・表・試験・API の docs | pokonya |
| P4b | `/tools/sync/`・nginx 見本・規約/PP の文 | wp-poko |
| P5 | `poko-sync.js`・各道具の欄 | poko-tools・wp-poko |

順序は docs・段 0 → P1 → P2a → P2b → P3 → P4a → P4b → P5。P1〜P3 は同期が無くても意味がある(保存の統一)。P4a・P4b・P5 は commit 前にセキュリティレビューを通す。

## 12. まだ確かめていないこと

- OBS の localStorage が、OBS の再起動・ソースの作り直し・URL の変更をまたいで残るか(段 0)。残らない場合は §5 の「鍵を OBS に保存する」が成り立たず、設計を見直す。
- ブラウザソースとカスタムブラウザドックで保存が共有されるか(段 0)。
- OBS のブラウザから `navigator.clipboard` や別オリジンへの `fetch` が通るか(段 0)。
