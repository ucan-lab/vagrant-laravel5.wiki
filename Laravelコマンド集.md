### Laravelのバージョン確認

```
$ php artisan --version
Laravel Framework 5.5.28
```

### ビルトインサーバ起動

```
$ php artisan serve
$ php artisan serve --host 192.168.33.1 --port 8000
```

- `--host` アクセス許可するホストIPを指定。デフォルトは `127.0.0.1`
  - `0.0.0.0` と指定するとアクセスを全て許可する。
- `--port` サービスのポートを指定。デフォルトは `8000`

### コマンドリスト

https://github.com/ucan-lab/tips/issues/32

```
$ php artisan list
```

### ルーティング一覧

```
$ php artisan route:list
```

登録されているルーティングを一覧表示する。

### アプリケーションキー生成

```
$ php artisan key:generate
```

`APP_KEY=` を生成する。 `create-project` でインストールした際は自動的に実行されている。

### 認証機能の生成

```
$ php artisan make:auth
```

ログイン画面とユーザ登録画面のビューとルートのひな形を生成してくれる。
ログイン機能を作りたい場合はこのコマンドを実行してから作り込んでいくと良い。

### REPL (Read-Eval-Print Loop)

```
$ php artisan tinker
```

tinkerとはLaravelでプログラムを対話的に扱える、ちょっとした動作確認に使える便利なシステムです。

## makeコマンド系

makeコマンドは各ファイルのひな形を生成してくれる便利コマンドです。<br>
仕様用途が高いと思われるものを抜粋して紹介します。<br>
コマンドを叩かず、直接ファイルを作っても全然okです。

### マイグレーションファイルのひな形生成

```
$ php artisan make:migration create_posts_table --create=posts
$ php artisan make:migration add_user_id_to_posts_table --table=posts
```

- `--create` テーブル作成のマイグレーション
- `--table` テーブル変更のマイグレーション

`database/migrations` へマイグレーションファイルのひな形を生成する。

### モデルファイルのひな形生成

```
$ php artisan make:model Post
```

`app` へモデルファイルのひな形を生成する。

### シーダーファイルのひな形生成

```
$ php artisan make:seeder PostsTableSeeder
```

### ファクトリーファイルのひな形生成

```
$ php artisan make:factory PostFactory
```

### コントローラファイルのひな形生成

```
$ php artisan make:controller PostsController
$ php artisan make:controller PostsController -r
```

- `-r` オプションを付けるとresourceに対応するメソッドの雛形を作ってくれる

### フォームリクエストファイルのひな形生成

```
$ php artisan make:request PostRequest
```

### ビューファイルの生成

```
$ mkdir resources/views/posts
$ touch resources/views/posts/{index,show,create,edit,_form}.blade.php
```

ビューファイルを生成するmakeコマンドはないので自分で作成します。

## migrateコマンド系

マイグレートはテーブル構成の履歴管理機能です。

### マイグレート

```
$ php artisan migrate
```

### ロールバック

```
$ php artisan migrate:rollback
```

### マイグレート状態確認

```
$ php artisan migrate:status
```

### マイグレート初期化

```
$ php artisan migrate:reset
```

### マイグレート初期化＆実施＆シーディング

```
$ php artisan migrate:fresh
```

## シーディング

```
$ php artisan db:seed
```

テストデータを投入する。

## キャッシュ系

### ルートキャッシュクリア

```
$ php artisan route:clear
```

### ビューキャッシュクリア

```
$ php artisan view:clear
```

### 設定キャッシュクリア

```
$ php artisan config:clear
```

### アプリケーションキャッシュクリア

```
$ php artisan cache:clear
```

### コンパイル済みクラスファイルの削除

```
$ php artisan clear-compiled
```

以下2つのファイルを削除する。

- `/bootstrap/cache/services.json`
- `/bootstrap/cache/compiled.php`

## 最適化

### ルートキャッシュ

```
$ artisan route:cache
```

- ルーティング定義をbase64_encodeで以下ファイルに出力
  - `/bootstrap/cache/routes.php`
- 注意点: クロージャ定義のルーティングがあると、最適化されずエラーになる
  - `/bootstrap/cache/routes.php` が作成されず通常のルーティングアクセス
  - アクセスできなくなるわけではない

### 設定ファイルキャッシュ

```
$ php artisan config:cache
```

- `/bootstrap/cache/config.php` config 以下の設定ファイルを「var_export」して以下ファイルに出力

### フレームワークの最適化

フレームワークのコードを結合して一つのファイルに纏める

```
$ php artisan optimize
```

- `/bootstrap/cache/compiled.php`
- `/config/compile.php` の files ブロックににキャッシュ対象のクラスを書けば一緒に結合される

### autoload自動生成

```
$ composer dump-autoload
```

- autoloadを自動で生成してくれる
  - `vendor/composer/autoload_classmap.php`
  - `vendor/composer/autoload_files.php`
  - `vendor/composer/autoload_namespaces.php`
  - `vendor/composer/autoload_psr4.php`
  - `vendor/composer/autoload_real.php`
  - `vendor/composer/autoload_static.php`
- 新たなクラス定義やファイル定義を行うたびに実行する
- composer installでパッケージインストールと同時に実行される
