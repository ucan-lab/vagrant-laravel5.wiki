# Laravelインストール例

```
$ cd vagrant-laravel55
$ mkdir ../project_name
```

## Vagrantfile

```
  config.vm.synced_folder '../project_name', '/home/vagrant/project_name'
```

Vagrantfileに追記して設定を反映

```
$ vagrant reload
```

# Laravel install

```
$ vagrant ssh
$ composer create-project --prefer-dist laravel/laravel project_name "5.5.*"
$ cd project_name
```

## MySQLデータベース設定

```
$ sed -i -e 's/DB_DATABASE=homestead/DB_DATABASE=project_name/' .env
$ sed -i -e 's/DB_USERNAME=homestead/DB_USERNAME=vagrant/' .env
$ sed -i -e 's/DB_PASSWORD=secret/DB_PASSWORD=MySQL5.7/' .env
```

## MySQLデータベース作成

```
$ mysql -e "CREATE DATABASE project_name"
```

## ビルトインサーバ起動

```
$ php artisan serve --host 0.0.0.0
```

- http://192.168.99.99:8000

![Laravel](https://i.gyazo.com/048e0a29861b003a33bea354f755b03e.png)
