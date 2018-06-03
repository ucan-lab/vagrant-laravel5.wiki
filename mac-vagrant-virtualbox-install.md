Homebrew からインストールする方法と dmg からインストールする方法があります。  
お好きな方法でどうぞ。

# Homebrew からインストールする

## Homebrew インストール

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

```
$ brew -v
Homebrew 1.6.4
Homebrew/homebrew-core (git revision ecf41a; last commit 2018-05-23)
```

## Homebrew cask(バイナリアプリ管理)

```
$ brew tap caskroom/cask
```

```
$ brew cask --version
Homebrew-Cask 1.6.4
caskroom/homebrew-cask (git revision 3a8ce; last commit 2018-05-23)
```

## Vagrant&VirtualBox インストール

```
$ brew cask install vagrant virtualbox

$ vagrant -v
Vagrant 2.1.1

$ VBoxManage -v
5.2.12r122591

$ vagrant plugin install vagrant-vbguest vagrant-cachier
```

## 更新手順

```
$ brew update
$ brew cask reinstall vagrant virtualbox
$ vagrant plugin update
```

# dmg からインストールする

- [https://www.vagrantup.com/downloads.html](https://www.vagrantup.com/downloads.html)
- [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

```
$ vagrant plugin install vagrant-vbguest vagrant-cachier
```

プラグインだけインストール実行ください。