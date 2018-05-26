https://signup.heroku.com/login 会員登録は済ませておく。

## projectrootへ

```
$ vagrant ssh
$ cd project_name
```

## heroku login

```
$ heroku login
heroku: Enter your login credentials
Email: hogehoge@example.com
Password: ****************
Logged in as hogehoge@example.com
```

## アプリ作成

```
$ heroku create app-name
Creating ⬢ ucan-microposts... done
https://app-name.herokuapp.com/ | https://git.heroku.com/app-name.git
```

- アプリ名は例として `app-name` とします
- アプリ名は英字(小文字のみ)、数字(0-9)、ダッシュ(-)が使用可能
- アプリ名は英字から始める必要がある
- 他ユーザーのアプリ含めてユニークなアプリ名にする
- アプリ名を指定しない場合は自動生成される(あとから変更可能)

https://dashboard.heroku.com/apps
Herokuのダッシュボードへアクセスするとアプリが作成されていることを確認できます。
また、gitにheroku用のリモートリポジトリが作成されます。

## リモートリポジトリの確認

```
$ git remote -v
heroku  https://git.heroku.com/app-name.git (fetch)
heroku  https://git.heroku.com/app-name.git (push)
```

## Heroku 用設定ファイルの新規作成

```
$ cat << EOS | tee Procfile
web: vendor/bin/heroku-php-apache2 public/
EOS
```

## Procfileをコミット

```
$ git add Procfile
$ git commit -m 'Procfile'
```

## デプロイ

```
$ git push heroku master
```

この時点ではソースコードがherokuにpushされただけなので、アプリのURL(https://app-name.herokuapp.com
)へアクセスしてもエラーとなります。

## APP_KEY

```
$ heroku config:set APP_KEY=$(php artisan --no-ansi key:generate --show)
Setting APP_KEY and restarting ⬢ ucan-microposts... done, v4
APP_KEY: base64:ntdrEd7V2f9fsNfiJR0m1/uqDgs7OZscf7KE/goO6NI=
```

```
$ heroku config
```

APP_KEY が設定されたことを確認する。

## データベースの設定

Herokuの標準データベースはPostgreSQLです。  
アドオンを追加してPostgreSQLのデータベースを作成します。

```
$ heroku addons:create heroku-postgresql:hobby-dev
```

データベースを作成したら、環境変数 DATABASE_URL が設定されます。

```
$ heroku config
```

また、作成したデータベースは [Heroku Data](https://data.heroku.com) ページから確認できます。

## Laravel データベース設定

$ heroku config:set DB_CONNECTION=pgsql

## Laravel マイグレーション

```
$ heroku run php artisan migrate --force
```

## 動作確認

https://app-name.herokuapp.com
正常に表示されればデプロイ成功です。