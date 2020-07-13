## デプロイルール

デプロイ作業者は以下のルールを守ってください
* production環境へのデプロイ前にstaging環境で動作確認をする
    * 執筆時点ではstaging環境の構築がされていないので要対応 [#9](/oratta/pritra/issues/9)
* production環境でcomposer-install, migrateオプションを実施するときはサービスメンテナンスを実施する

## スクリプトの使い方

#### DBのバックアップ

Dropboxに本番DBのバックアップを取ります
```
$ php artisan db:backup
```
Dropboxの外部アプリ連携の設定が必要です。
本番環境の .envファイルに以下の設定が必要です。
```
DROPBOX_TOKEN=adfajd;lfkajd;flkajd;flakdjfalkdjfl;adfja;dlkfj;ljkjf
DROPBOX_PATH=/Backup/db/
```

#### [注意]本番DBのリセット

deploy:scriptを使って本番環境でスクリプトを実行できます。  
デプロイ前に本番環境のDBをリフレッシュする場合は以下のように実行します

```
$ php artisan deploy:script production "php artisan migrate:refresh --seed"
```

#### ソースコードのデプロイ

```
$ php artisan deploy production --composer-install
```

### スクリプトが動かない人向け

* 各スクリプトは、開発用配布環境のworkspace上の設定が前提になっているので、ローカル環境で動作しないときは、開発用配布環境を使ってみてください。