# Laravel5.5をインストールする例

## 予めmac側にプロジェクト用のディレクトリを作成しておくこと

```
$ mkdir ../project_name
```

作業ディレクトリは Vagrantfile が置いてあるところとします。

## Vagrantfile へ共有フォルダ設定を追記

```
$ vim Vagrantfile

  config.vm.synced_folder '../project_name', '/home/vagrant/project_name'
```

Vagrantfileにディレクトリ共有設定を書いておくとmac側からもファイルへアクセスできるようになります。  

```
$ vagrant reload
```

Vagrantfileを変更した場合は再起動して設定を反映させます。

```
$ vagrant ssh
$ cd /home/vagrant/project_name
```

共有ディレクトリへcdできればokです。

## Laravel install

```
$ vagrant ssh
$ cd /home/vagrant/project_name
$ composer create-project --prefer-dist laravel/laravel . "5.5.*"
```

## MySQLデータベース設定

```
$ sed -i -e 's/DB_DATABASE=homestead/DB_DATABASE=project_name/' .env
$ sed -i -e 's/DB_USERNAME=homestead/DB_USERNAME=vagrant/' .env
$ sed -i -e 's/DB_PASSWORD=secret/DB_PASSWORD=P@ssw0rd/' .env
```

## MySQLデータベース作成

```
$ mysql -e "CREATE DATABASE project_name"
```

## tinkerでデータベースの接続確認

```
$ php artisan tinker
>>> DB::connection()
```

- `Illuminate\Database\MySqlConnection {#123}` => OK
- `PDOException with message 'SQLSTATE[HY000] [2002] Connection refused'` => NG

## マイグレート実行

```
$ php artisan migrate
```

## Laravelビルトインサーバ起動

```
$ php artisan serve --host 0.0.0.0
```

Vagrant環境からLaravelサーバを起動しているので外部アクセスを許可してあげる必要があります。

- http://192.168.33.99:8000

![Laravel](https://i.gyazo.com/048e0a29861b003a33bea354f755b03e.png)
