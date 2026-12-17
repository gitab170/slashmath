# スラッシュ暗算（APKビルド用ファイル）

GitHub Actions で Android の APK（デバッグ版）をビルドするための一式です。

## 手順

1. GitHub で新しいリポジトリを作る（README などのチェックは入れない）。
2. 「Add file → Upload files」で、このZIPを解凍したファイルのうち **build.yml 以外**をまとめてアップロードして Commit。
3. 「Add file → Create new file」でファイル名欄に `.github/workflows/build.yml` と入力し、`build.yml` の中身を貼り付けて Commit。
4. 「Actions」タブでビルドが緑のチェックになるのを待つ（5〜10分）。赤い×ならログを確認。
5. 実行ページ一番下の「Artifacts」から `app-loadstring` をダウンロードして解凍し、`app-debug.apk` をスマホにインストール。

手動で実行したいときは、Actions →「Build Android APK」→「Run workflow」。
