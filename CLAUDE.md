# MyTraining — 作業メモ

- ユーザーへの返答・UI文言はすべて日本語。
- 修正依頼は基本 `C:\Users\kota_\Desktop\claude\仕事\修正指示_YYYYMMDD_HHMM.md` に書かれる（軽微なものはチャット）。
- ビルド不要の静的PWA（`index.html` / `styles.css` / `app.js` / `sw.js`）。GitHub Pages（`main` ブランチ直下）で公開：https://mkpower-nanayon.github.io/mytraining/
- ローカル確認：`node server.js` → http://localhost:8080（`.claude/launch.json` の `mytraining`）。

## アップデートを公開するとき（必須）
iPhoneのホーム画面アプリは `version.json` と `APP_VERSION` の差を見て自動更新する。**次の3か所を同じ新しい値にそろえてから push する。**

1. `app.js` の `APP_VERSION`
2. `version.json` の `v`
3. `sw.js` の `CACHE`（`mytraining-<同じ値>`）

値の形式は `YYYY.MM.DD.N`（同じ日に複数回出すときは N を増やす）。

## データ
- 端末内：`localStorage`（`mytraining.data.v1`）。同期設定は `mytraining.sync.v1`（トークンはここだけに保存し、書き出しやコミットに含めない）。
- クラウド同期：非公開リポジトリ `mkpower-nanayon/mytraining-data` の `mytraining.json`。項目ごとの更新時刻 `u` と削除記録 `deleted` でマージする。データ形式を変えるときは `merge()` と `normalize()` も合わせて直す。
- アイコン（`icons/`）を変えても、iPhoneのホーム画面アイコンは追加し直さないと変わらない。
