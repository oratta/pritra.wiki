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

### スクリプトが動かない人向け

* 各スクリプトは、開発用配布環境のworkspace上の設定が前提になっているので、ローカル環境で動作しないときは、開発用配布環境を使ってみてください。