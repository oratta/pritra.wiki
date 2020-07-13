## デプロイルール

デプロイ作業者は以下のルールを守ってください
* production環境へのデプロイ前にstaging環境で動作確認をする
* production環境でcomposer-install, migrateオプションを実施するときはサービスメンテナンスを実施する

## スクリプトの使い方

```
# composer installを実行する
# migrateを実行する
# staging環境で実施
$ php artisan deploy staging --composer-install --migrate
```