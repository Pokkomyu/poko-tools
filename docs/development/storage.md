# 道具の設定保存の共通ルール

最終更新: 2026-12-28(設計。実装は未着手)

道具が設定をブラウザに保存するときの決まり。OBS とブラウザの間で設定を移す仕組みは [settings-sync.md](../architecture/settings-sync.md) に書く。

## 1. 前提

- 保存先は `localStorage`。OBS の内蔵ブラウザと普段のブラウザは、保存も cookie も別になる。
- `file://` で開いた道具は、すべて同じ保存先を共有する。同じ道具を複数置くときは `?id=` でキーを分ける。
- OBS の中では `confirm` などのダイアログが出ない。確認は画面の中の欄で行う。

## 2. キー名

新しく作るキーは次の形にする。

```text
poko-<tool>-v<n>[:<場面>][:<id>]
```

- `<id>` は `[A-Za-z0-9_-]{1,32}`。
- 予約した末尾: `underlay`(下絵)、`secret`(秘密)、`before-import`(取り込み前の退避)、`broken`(壊れた保存の退避)。
- `<id>` に使えない語: 上の予約語と `sync`。
- 既存のキーは改名しない(§8 の例外表)。

## 3. 版と移行

- 保存する値に `_schema`(整数)を入れる。無い保存は 1 として読む。
- 版を上げるときは `migrate[n]`(n → n+1)を足す。読み込み時に順に当てる。
- 今の道具より新しい `_schema` の保存は、読まず、上書きもしない。画面に「新しい版で保存された設定です。この版では保存しません」と出す。
- 保存形式を変える変更は minor として版を上げる([conventions.md](conventions.md))。

## 4. 検査と失敗の扱い

- 読み込んだ値は、道具ごとの手書きの `validate` で検査する。型と範囲が合わない項目は既定値に戻す。
- JSON として読めない保存は `<key>:broken` へ移し、既定値で始める。
- 保存に失敗したとき(`QuotaExceededError` など)は握りつぶさず、画面に出す。

## 5. 秘密を混ぜない

- 部屋の鍵・トークンなどの秘密は、設定と同じキーに入れない。`<key>:secret` に分ける。
- 書き出しと同期には `:secret` を含めない。
- talk-gacha は `host_key`・`guest_key` を `talk-gacha:v1:secret` へ移す。鍵が入った旧い書き出しを取り込むときは、手元に鍵が無いときだけ入れる。あれば捨てて「部屋の鍵は取り込みませんでした」と出す。

## 6. 書き出し・取り込みの形(封筒)

書き出しファイルと同期は、同じ形を使う。

```json
{
  "format": "poko-tools-settings",
  "format_version": 1,
  "tool": "deco-poko",
  "schema": 1,
  "edition": "free",
  "app_version": "1.7.0",
  "exported_at": "2026-12-28T12:00:00Z",
  "data": {},
  "blobs": { "underlay": "data:image/jpeg;base64,..." }
}
```

- `tool` は `[a-z0-9-]{1,32}`。無料版とプラス版は同じ `tool` にして `edition` で区別する。tracker は保存キーごとに別の `tool` にする。
- 上限: `data` は 102,400 byte、`blobs.underlay` は 600,000 文字、全体は 786,432 byte。
- `blobs.underlay` は `^data:image/(png|jpeg|webp);base64,[A-Za-z0-9+/=]+$` に合うものだけ受ける。
- 取り込みの順: 形式 → `tool` の一致 → `schema`(新しすぎれば断る、古ければ移行)→ `validate` →(ファイルからのときだけ)確認欄 → 今の設定を `<key>:before-import` に 1 世代だけ退避 → 保存 →「元に戻す」を出す。

## 7. 下絵の大きさ

容量は同期の側で工夫せず、下絵の上限で抑える(2026-12-28 決定)。

- 上限は data URL で 600,000 文字。
- 収まるまで順に縮める: 長辺 1600px の PNG → JPEG 0.85(白で下塗り)→ 長辺 1280 → 1024 → 800 → 長辺 800 の JPEG 0.7。
- 画面に出す文:
  - 縮めたとき「下絵を縮めて保存しました(長辺 <n>px・JPEG)」
  - 収まらないとき「この画像は大きすぎて保存できません。この回の表示には使えますが、開き直すと消えます」
  - 保存先が満杯のとき「保存先がいっぱいで下絵を保存できませんでした。ほかの場面の下絵を減らしてください」
  - 同期で全体の上限を超えるとき「下絵が大きいので、下絵を除いて送ります」
- 上限は新しく下絵を設定するときだけ当てる。すでに保存してある下絵は触らない。

## 8. 既存キー(改名しない)

| 道具 | キー | 備考 |
|---|---|---|
| roulette | `poko-tools.roulette.v1` | |
| talk-gacha | `talk-gacha:v1`、`talk-gacha:page-theme` | 鍵を `:secret` へ分ける(§5) |
| dbd-perks | `poko-dbd-perks-v1` | |
| deco-poko | `poko-deco-poko-v1`(`:obs`・`:guest`・`:<id>`、下絵は `:underlay`) | 保存失敗を画面に出す・下絵の上限(§7) |
| deco-poko(秘密) | `poko-deco-seat:*`、`poko-deco-p2p-host:*` | 同期・書き出しの対象外 |
| tracker | `poko-tracker-*-v1` | `save()` に失敗時の扱いを足す |
| cosmic-countdown | `poko-cosmic-countdown-v1` | |
| poko-counter | `obs-counter-v1` | 未公開。改名しない |
| interval-timer | `interval-timer:settings` | 別 repo(Pokkomyu/interval-timer)。`work`・`rest`・`rounds` |

## 9. 共通の JS

- 正本は `shared/storage/poko-store.js`(グローバル `PokoStore`)。各道具の `assets/` へコピーして使う(`file://` で動かすため、module・fetch・CDN は使わない)。
- 使い方の形: `PokoStore.open({tool, key, schema, defaults, validate, migrate, legacyKeys, secretKeys})`。`readOnly`、`exportEnvelope()`、`importEnvelope(obj, {confirm})` を持つ。
- コピーが正本と同じかは `scripts/shared-sync.py --check` で確かめ、qa-gate に入れる。
- wp-poko 側(talk-gacha)へはコピーと `poko-store.vendor.json`(`source_path`・`version`・`source_commit`・`sha256`)を置く。

## 10. 進め方

保存形式は P1・P2 では変えない(読み書きの入口を共通化するだけ)。段の分け方は [settings-sync.md](../architecture/settings-sync.md) §11。
