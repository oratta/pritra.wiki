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

### deploy log

#### exec deploy script

```
$ cd $PROJECT_HOME
$ php artisan deploy production --composer-install
^ "exec./vendor/bin/dep deploy production"
>> input Enter
Warning: the ECDSA host key for '[pritra.com]:40022' differs from the key for the IP address '[160.16.95.26]:40022'
Offending key for IP in /xxxxxxxx:13
Are you sure you want to continue connecting (yes/no)?yes
Enter passphrase for key '/xxxxxxxxxx': 
Warning: the ECDSA host key for '[pritra.com]:40022' differs from the key for the IP address '[160.16.95.26]:40022'
Offending key for IP in /xxxxxxxx/.ssh/known_hosts:13
Are you sure you want to continue connecting (yes/no)?
Enter passphrase for key '/xxxxxxxx/.ssh/id_rsa': 
^ "✔ Ok"
^ array:23 [
  0 => "➤ Executing task deploy"
  1 => "productionに反映して問題ありませんか？ [Y/n] ✈︎ Deploying master on pritra"
  2 => "➤ Executing task deploy:prepare"
  3 => "✔ Ok"
  4 => "➤ Executing task deploy:lock"
  5 => "✔ Ok"
  6 => "➤ Executing task deploy:release"
  7 => "✔ Ok"
  8 => "➤ Executing task deploy:update_code"
  9 => "✔ Ok"
  10 => "➤ Executing task deploy:shared"
  11 => "✔ Ok"
  12 => "➤ Executing task overwrite-env"
  13 => "✔ Ok"
  14 => "➤ Executing task deploy:writable"
  15 => "✔ Ok"
  16 => "➤ Executing task deploy:symlink"
  17 => "✔ Ok"
  18 => "➤ Executing task deploy:unlock"
  19 => "✔ Ok"
  20 => "➤ Executing task cleanup"
  21 => "✔ Ok"
  22 => "✔ Ok"
]
^ 0
^ "exec:ssh pritra "cd /home/oratta/pritra/laradock && sudo docker-compose exec --user=laradock workspace bash -c 'cd /var/www/production/current && /usr/local/bin/composer install'""
Warning: the ECDSA host key for '[pritra.com]:40022' differs from the key for the IP address '[160.16.95.26]:40022'
Offending key for IP in /xxxxxxxx/.ssh/known_hosts:13
Are you sure you want to continue connecting (yes/no)? yes
Enter passphrase for key '/xxxxxxxx/.ssh/id_rsa': 
^ "Package manifest generated successfully."
^ array:170 [
  0 => "\e[32mLoading composer repositories with package information\e[39m"
  1 => "\e[32mInstalling dependencies (including require-dev) from lock file\e[39m"
  2 => "\e[32mPackage operations: 92 installs, 0 updates, 0 removals\e[39m"
  3 => "  - Installing \e[32mdoctrine/event-manager\e[39m (\e[33mv1.0.0\e[39m): Loading from cache"
  4 => "  - Installing \e[32mdoctrine/cache\e[39m (\e[33mv1.8.0\e[39m): Loading from cache"
  5 => "  - Installing \e[32mdoctrine/dbal\e[39m (\e[33mv2.9.2\e[39m): Loading from cache"
  6 => "  - Installing \e[32mdoctrine/inflector\e[39m (\e[33mv1.3.0\e[39m): Loading from cache"
  7 => "  - Installing \e[32mdoctrine/lexer\e[39m (\e[33m1.1.0\e[39m): Loading from cache"
  8 => "  - Installing \e[32mdragonmantank/cron-expression\e[39m (\e[33mv2.3.0\e[39m): Loading from cache"
  9 => "  - Installing \e[32merusev/parsedown\e[39m (\e[33m1.7.3\e[39m): Loading from cache"
  10 => "  - Installing \e[32msymfony/polyfill-ctype\e[39m (\e[33mv1.12.0\e[39m): Loading from cache"
  11 => "  - Installing \e[32mphpoption/phpoption\e[39m (\e[33m1.5.0\e[39m): Loading from cache"
  12 => "  - Installing \e[32mvlucas/phpdotenv\e[39m (\e[33mv3.5.0\e[39m): Loading from cache"
  13 => "  - Installing \e[32msymfony/css-selector\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  14 => "  - Installing \e[32mtijsverkoyen/css-to-inline-styles\e[39m (\e[33m2.2.1\e[39m): Loading from cache"
  15 => "  - Installing \e[32msymfony/polyfill-php72\e[39m (\e[33mv1.15.0\e[39m): Loading from cache"
  16 => "  - Installing \e[32msymfony/polyfill-mbstring\e[39m (\e[33mv1.15.0\e[39m): Loading from cache"
  17 => "  - Installing \e[32msymfony/var-dumper\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  18 => "  - Installing \e[32msymfony/routing\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  19 => "  - Installing \e[32msymfony/process\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  20 => "  - Installing \e[32msymfony/polyfill-php73\e[39m (\e[33mv1.12.0\e[39m): Loading from cache"
  21 => "  - Installing \e[32msymfony/polyfill-intl-idn\e[39m (\e[33mv1.15.0\e[39m): Loading from cache"
  22 => "  - Installing \e[32msymfony/mime\e[39m (\e[33mv4.4.7\e[39m): Loading from cache"
  23 => "  - Installing \e[32msymfony/http-foundation\e[39m (\e[33mv4.4.7\e[39m): Loading from cache"
  24 => "  - Installing \e[32msymfony/event-dispatcher-contracts\e[39m (\e[33mv1.1.5\e[39m): Loading from cache"
  25 => "  - Installing \e[32msymfony/event-dispatcher\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  26 => "  - Installing \e[32mpsr/log\e[39m (\e[33m1.1.0\e[39m): Loading from cache"
  27 => "  - Installing \e[32msymfony/debug\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  28 => "  - Installing \e[32msymfony/http-kernel\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  29 => "  - Installing \e[32msymfony/finder\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  30 => "  - Installing \e[32mpsr/container\e[39m (\e[33m1.0.0\e[39m): Loading from cache"
  31 => "  - Installing \e[32msymfony/service-contracts\e[39m (\e[33mv1.1.6\e[39m): Loading from cache"
  32 => "  - Installing \e[32msymfony/console\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  33 => "  - Installing \e[32msymfony/polyfill-iconv\e[39m (\e[33mv1.12.0\e[39m): Loading from cache"
  34 => "  - Installing \e[32megulias/email-validator\e[39m (\e[33m2.1.11\e[39m): Loading from cache"
  35 => "  - Installing \e[32mswiftmailer/swiftmailer\e[39m (\e[33mv6.2.1\e[39m): Loading from cache"
  36 => "  - Installing \e[32mparagonie/random_compat\e[39m (\e[33mv9.99.99\e[39m): Loading from cache"
  37 => "  - Installing \e[32mramsey/uuid\e[39m (\e[33m3.8.0\e[39m): Loading from cache"
  38 => "  - Installing \e[32mpsr/simple-cache\e[39m (\e[33m1.0.1\e[39m): Loading from cache"
  39 => "  - Installing \e[32mopis/closure\e[39m (\e[33m3.4.0\e[39m): Loading from cache"
  40 => "  - Installing \e[32msymfony/translation-contracts\e[39m (\e[33mv1.1.6\e[39m): Loading from cache"
  41 => "  - Installing \e[32msymfony/translation\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  42 => "  - Installing \e[32mnesbot/carbon\e[39m (\e[33m2.24.0\e[39m): Loading from cache"
  43 => "  - Installing \e[32mmonolog/monolog\e[39m (\e[33m1.25.1\e[39m): Loading from cache"
  44 => "  - Installing \e[32mleague/flysystem\e[39m (\e[33m1.0.55\e[39m): Loading from cache"
  45 => "  - Installing \e[32mlaravel/framework\e[39m (\e[33mv5.8.35\e[39m): Loading from cache"
  46 => "  - Installing \e[32mfideloper/proxy\e[39m (\e[33m4.2.1\e[39m): Loading from cache"
  47 => "  - Installing \e[32mjakub-onderka/php-console-color\e[39m (\e[33mv0.2\e[39m): Loading from cache"
  48 => "  - Installing \e[32mnikic/php-parser\e[39m (\e[33mv4.2.4\e[39m): Loading from cache"
  49 => "  - Installing \e[32mjakub-onderka/php-console-highlighter\e[39m (\e[33mv0.4\e[39m): Loading from cache"
  50 => "  - Installing \e[32mdnoegel/php-xdg-base-dir\e[39m (\e[33m0.1\e[39m): Loading from cache"
  51 => "  - Installing \e[32mpsy/psysh\e[39m (\e[33mv0.9.9\e[39m): Loading from cache"
  52 => "  - Installing \e[32mlaravel/tinker\e[39m (\e[33mv1.0.10\e[39m): Loading from cache"
  53 => "  - Installing \e[32mlaravelcollective/html\e[39m (\e[33mv5.8.1\e[39m): Loading from cache"
  54 => "  - Installing \e[32mspatie/temporary-directory\e[39m (\e[33m1.2.1\e[39m): Loading from cache"
  55 => "  - Installing \e[32mspatie/db-dumper\e[39m (\e[33m2.14.3\e[39m): Loading from cache"
  56 => "  - Installing \e[32mspatie/laravel-db-snapshots\e[39m (\e[33m1.3.0\e[39m): Loading from cache"
  57 => "  - Installing \e[32mmaximebf/debugbar\e[39m (\e[33mv1.15.0\e[39m): Loading from cache"
  58 => "  - Installing \e[32mbarryvdh/laravel-debugbar\e[39m (\e[33mv3.2.8\e[39m): Loading from cache"
  59 => "  - Installing \e[32msymfony/yaml\e[39m (\e[33mv4.3.4\e[39m): Loading from cache"
  60 => "  - Installing \e[32mpimple/pimple\e[39m (\e[33mv3.2.3\e[39m): Loading from cache"
  61 => "  - Installing \e[32mdeployer/phar-update\e[39m (\e[33mv2.1.0\e[39m): Loading from cache"
  62 => "  - Installing \e[32mdeployer/deployer\e[39m (\e[33mv6.5.0\e[39m): Loading from cache"
  63 => "  - Installing \e[32mfzaninotto/faker\e[39m (\e[33mv1.8.0\e[39m): Loading from cache"
  64 => "  - Installing \e[32mhamcrest/hamcrest-php\e[39m (\e[33mv2.0.0\e[39m): Loading from cache"
  65 => "  - Installing \e[32mmockery/mockery\e[39m (\e[33m1.2.3\e[39m): Loading from cache"
  66 => "  - Installing \e[32mfilp/whoops\e[39m (\e[33m2.5.0\e[39m): Loading from cache"
  67 => "  - Installing \e[32mnunomaduro/collision\e[39m (\e[33mv2.1.1\e[39m): Loading from cache"
  68 => "  - Installing \e[32mwebmozart/assert\e[39m (\e[33m1.5.0\e[39m): Loading from cache"
  69 => "  - Installing \e[32mphpdocumentor/reflection-common\e[39m (\e[33m1.0.1\e[39m): Loading from cache"
  70 => "  - Installing \e[32mphpdocumentor/type-resolver\e[39m (\e[33m0.4.0\e[39m): Loading from cache"
  71 => "  - Installing \e[32mphpdocumentor/reflection-docblock\e[39m (\e[33m4.3.1\e[39m): Loading from cache"
  72 => "  - Installing \e[32mphpunit/php-token-stream\e[39m (\e[33m3.1.0\e[39m): Loading from cache"
  73 => "  - Installing \e[32msebastian/version\e[39m (\e[33m2.0.1\e[39m): Loading from cache"
  74 => "  - Installing \e[32msebastian/resource-operations\e[39m (\e[33m2.0.1\e[39m): Loading from cache"
  75 => "  - Installing \e[32msebastian/recursion-context\e[39m (\e[33m3.0.0\e[39m): Loading from cache"
  76 => "  - Installing \e[32msebastian/object-reflector\e[39m (\e[33m1.1.1\e[39m): Loading from cache"
  77 => "  - Installing \e[32msebastian/object-enumerator\e[39m (\e[33m3.0.3\e[39m): Loading from cache"
  78 => "  - Installing \e[32msebastian/global-state\e[39m (\e[33m2.0.0\e[39m): Loading from cache"
  79 => "  - Installing \e[32msebastian/exporter\e[39m (\e[33m3.1.1\e[39m): Loading from cache"
  80 => "  - Installing \e[32msebastian/environment\e[39m (\e[33m4.2.2\e[39m): Loading from cache"
  81 => "  - Installing \e[32msebastian/diff\e[39m (\e[33m3.0.2\e[39m): Loading from cache"
  82 => "  - Installing \e[32msebastian/comparator\e[39m (\e[33m3.0.2\e[39m): Loading from cache"
  83 => "  - Installing \e[32mphpunit/php-timer\e[39m (\e[33m2.1.2\e[39m): Loading from cache"
  84 => "  - Installing \e[32mphpunit/php-text-template\e[39m (\e[33m1.2.1\e[39m): Loading from cache"
  85 => "  - Installing \e[32mphpunit/php-file-iterator\e[39m (\e[33m2.0.2\e[39m): Loading from cache"
  86 => "  - Installing \e[32mtheseer/tokenizer\e[39m (\e[33m1.1.3\e[39m): Loading from cache"
  87 => "  - Installing \e[32msebastian/code-unit-reverse-lookup\e[39m (\e[33m1.0.1\e[39m): Loading from cache"
  88 => "  - Installing \e[32mphpunit/php-code-coverage\e[39m (\e[33m6.1.4\e[39m): Loading from cache"
  89 => "  - Installing \e[32mdoctrine/instantiator\e[39m (\e[33m1.2.0\e[39m): Loading from cache"
  90 => "  - Installing \e[32mphpspec/prophecy\e[39m (\e[33m1.8.1\e[39m): Loading from cache"
  91 => "  - Installing \e[32mphar-io/version\e[39m (\e[33m2.0.1\e[39m): Loading from cache"
  92 => "  - Installing \e[32mphar-io/manifest\e[39m (\e[33m1.0.3\e[39m): Loading from cache"
  93 => "  - Installing \e[32mmyclabs/deep-copy\e[39m (\e[33m1.9.3\e[39m): Loading from cache"
  94 => "  - Installing \e[32mphpunit/phpunit\e[39m (\e[33m7.5.15\e[39m): Loading from cache"
  95 => "doctrine/cache suggests installing alcaeus/mongo-php-adapter (Required to use legacy MongoDB driver)"
  96 => "symfony/routing suggests installing doctrine/annotations (For using the annotation loader)"
  97 => "symfony/routing suggests installing symfony/config (For using the all-in-one router or any loader)"
  98 => "symfony/routing suggests installing symfony/expression-language (For using expression matching)"
  99 => "symfony/event-dispatcher-contracts suggests installing psr/event-dispatcher"
  100 => "symfony/event-dispatcher suggests installing symfony/dependency-injection"
  101 => "symfony/http-kernel suggests installing symfony/browser-kit"
  102 => "symfony/http-kernel suggests installing symfony/config"
  103 => "symfony/http-kernel suggests installing symfony/dependency-injection"
  104 => "symfony/service-contracts suggests installing symfony/service-implementation"
  105 => "symfony/console suggests installing symfony/lock"
  106 => "swiftmailer/swiftmailer suggests installing true/punycode (Needed to support internationalized email addresses, if ext-intl is not installed)"
  107 => "paragonie/random_compat suggests installing ext-libsodium (Provides a modern crypto API that can be used to generate random bytes.)"
  108 => "ramsey/uuid suggests installing ext-libsodium (Provides the PECL libsodium extension for use with the SodiumRandomGenerator)"
  109 => "ramsey/uuid suggests installing ext-uuid (Provides the PECL UUID extension for use with the PeclUuidTimeGenerator and PeclUuidRandomGenerator)"
  110 => "ramsey/uuid suggests installing ircmaxell/random-lib (Provides RandomLib for use with the RandomLibAdapter)"
  111 => "ramsey/uuid suggests installing moontoast/math (Provides support for converting UUID to 128-bit integer (in string form).)"
  112 => "ramsey/uuid suggests installing ramsey/uuid-console (A console application for generating UUIDs with ramsey/uuid)"
  113 => "ramsey/uuid suggests installing ramsey/uuid-doctrine (Allows the use of Ramsey\Uuid\Uuid as Doctrine field type.)"
  114 => "symfony/translation suggests installing symfony/config"
  115 => "monolog/monolog suggests installing aws/aws-sdk-php (Allow sending log messages to AWS services like DynamoDB)"
  116 => "monolog/monolog suggests installing doctrine/couchdb (Allow sending log messages to a CouchDB server)"
  117 => "monolog/monolog suggests installing ext-amqp (Allow sending log messages to an AMQP server (1.0+ required))"
  118 => "monolog/monolog suggests installing ext-mongo (Allow sending log messages to a MongoDB server)"
  119 => "monolog/monolog suggests installing graylog2/gelf-php (Allow sending log messages to a GrayLog2 server)"
  120 => "monolog/monolog suggests installing mongodb/mongodb (Allow sending log messages to a MongoDB server via PHP Driver)"
  121 => "monolog/monolog suggests installing php-amqplib/php-amqplib (Allow sending log messages to an AMQP server using php-amqplib)"
  122 => "monolog/monolog suggests installing php-console/php-console (Allow sending log messages to Google Chrome)"
  123 => "monolog/monolog suggests installing rollbar/rollbar (Allow sending log messages to Rollbar)"
  124 => "monolog/monolog suggests installing ruflin/elastica (Allow sending log messages to an Elastic Search server)"
  125 => "monolog/monolog suggests installing sentry/sentry (Allow sending log messages to a Sentry server)"
  126 => "league/flysystem suggests installing league/flysystem-aws-s3-v2 (Allows you to use S3 storage with AWS SDK v2)"
  127 => "league/flysystem suggests installing league/flysystem-aws-s3-v3 (Allows you to use S3 storage with AWS SDK v3)"
  128 => "league/flysystem suggests installing league/flysystem-azure (Allows you to use Windows Azure Blob storage)"
  129 => "league/flysystem suggests installing league/flysystem-cached-adapter (Flysystem adapter decorator for metadata caching)"
  130 => "league/flysystem suggests installing league/flysystem-eventable-filesystem (Allows you to use EventableFilesystem)"
  131 => "league/flysystem suggests installing league/flysystem-rackspace (Allows you to use Rackspace Cloud Files)"
  132 => "league/flysystem suggests installing league/flysystem-sftp (Allows you to use SFTP server storage via phpseclib)"
  133 => "league/flysystem suggests installing league/flysystem-webdav (Allows you to use WebDAV storage)"
  134 => "league/flysystem suggests installing league/flysystem-ziparchive (Allows you to use ZipArchive adapter)"
  135 => "league/flysystem suggests installing spatie/flysystem-dropbox (Allows you to use Dropbox storage)"
  136 => "league/flysystem suggests installing srmklive/flysystem-dropbox-v2 (Allows you to use Dropbox storage for PHP 5 applications)"
  137 => "laravel/framework suggests installing aws/aws-sdk-php (Required to use the SQS queue driver and SES mail driver (^3.0).)"
  138 => "laravel/framework suggests installing guzzlehttp/guzzle (Required to use the Mailgun and Mandrill mail drivers and the ping methods on schedules (^6.0).)"
  139 => "laravel/framework suggests installing league/flysystem-aws-s3-v3 (Required to use the Flysystem S3 driver (^1.0).)"
  140 => "laravel/framework suggests installing league/flysystem-cached-adapter (Required to use the Flysystem cache (^1.0).)"
  141 => "laravel/framework suggests installing league/flysystem-rackspace (Required to use the Flysystem Rackspace driver (^1.0).)"
  142 => "laravel/framework suggests installing league/flysystem-sftp (Required to use the Flysystem SFTP driver (^1.0).)"
  143 => "laravel/framework suggests installing moontoast/math (Required to use ordered UUIDs (^1.1).)"
  144 => "laravel/framework suggests installing nexmo/client (Required to use the Nexmo transport (^1.0).)"
  145 => "laravel/framework suggests installing pda/pheanstalk (Required to use the beanstalk queue driver (^4.0).)"
  146 => "laravel/framework suggests installing predis/predis (Required to use the redis cache and queue drivers (^1.0).)"
  147 => "laravel/framework suggests installing pusher/pusher-php-server (Required to use the Pusher broadcast driver (^3.0).)"
  148 => "laravel/framework suggests installing symfony/dom-crawler (Required to use most of the crawler integration testing tools (^4.2).)"
  149 => "laravel/framework suggests installing symfony/psr-http-message-bridge (Required to use PSR-7 bridging features (^1.1).)"
  150 => "laravel/framework suggests installing wildbit/swiftmailer-postmark (Required to use Postmark mail driver (^3.0).)"
  151 => "psy/psysh suggests installing ext-pdo-sqlite (The doc command requires SQLite to work.)"
  152 => "psy/psysh suggests installing hoa/console (A pure PHP readline implementation. You'll want this if your PHP install doesn't already support readline or libedit.)"
  153 => "maximebf/debugbar suggests installing kriswallsmith/assetic (The best way to manage assets)"
  154 => "maximebf/debugbar suggests installing predis/predis (Redis storage)"
  155 => "filp/whoops suggests installing whoops/soap (Formats errors as SOAP responses)"
  156 => "sebastian/global-state suggests installing ext-uopz (*)"
  157 => "phpunit/phpunit suggests installing ext-soap (*)"
  158 => "phpunit/phpunit suggests installing phpunit/php-invoker (^2.0)"
  159 => "\e[32mGenerating optimized autoload files\e[39m"
  160 => "> Illuminate\Foundation\ComposerScripts::postAutoloadDump"
  161 => "> @php artisan package:discover"
  162 => "Discovered Package: barryvdh/laravel-debugbar"
  163 => "Discovered Package: fideloper/proxy"
  164 => "Discovered Package: laravel/tinker"
  165 => "Discovered Package: laravelcollective/html"
  166 => "Discovered Package: nesbot/carbon"
  167 => "Discovered Package: nunomaduro/collision"
  168 => "Discovered Package: spatie/laravel-db-snapshots"
  169 => "Package manifest generated successfully."
]
^ 0
^ "exec:ssh pritra "cd /home/oratta/pritra/laradock && sudo docker-compose exec --user=laradock workspace bash -c 'cd /var/www/production/current && php artisan view:clear'""
Warning: the ECDSA host key for '[pritra.com]:40022' differs from the key for the IP address '[160.16.95.26]:40022'
Offending key for IP in /xxxxxxxx/.ssh/known_hosts:13
Are you sure you want to continue connecting (yes/no)? yes 
Enter passphrase for key '/xxxxxxxx/.ssh/id_rsa': 
^ "\e[32mCompiled views cleared!\e[39m"
^ array:1 [
  0 => "\e[32mCompiled views cleared!\e[39m"
]
^ 0
^ "exec:ssh pritra "cd /home/oratta/pritra/laradock && sudo docker-compose exec --user=laradock workspace bash -c 'cd /var/www/production/current && php artisan cache:clear'""
Warning: the ECDSA host key for '[pritra.com]:40022' differs from the key for the IP address '[160.16.95.26]:40022'
Offending key for IP in /xxxxxxxx/.ssh/known_hosts:13
Are you sure you want to continue connecting (yes/no)? yes
Enter passphrase for key '/xxxxxxxx/.ssh/id_rsa': 
Application cache cleared!
^ "exec:ssh pritra "cd /home/oratta/pritra/laradock && sudo docker-compose exec --user=laradock workspace bash -c 'cd /var/www/production/current && php artisan config:cache'""
Warning: the ECDSA host key for '[pritra.com]:40022' differs from the key for the IP address '[160.16.95.26]:40022'
Offending key for IP in /xxxxxxxx/.ssh/known_hosts:13
Are you sure you want to continue connecting (yes/no)? yes
Enter passphrase for key '/xxxxxxxx/.ssh/id_rsa': 
Configuration cache cleared!
Configuration cached successfully!
```

#### manual script

```
local:$ ssh server
server:$ cd pritra/laradock
server:$ sudo docker-compose exec workspace bash
laradock:$ cd product/current
laradock:$ npm install
laradock:$ npm run prod

```