# 日々のお手入れ

## チャンネル

チャンネルはNixOSのアップグレード方法です。
システムのデフォルトチャンネルはインストールした際に利用したNixOSの安定バージョン。
システムチャンネルはrootユーザに登録されています。
一般ユーザはデフォルトでチャンネルを登録していない。


### チャンネルをリスト

```shell
$ nix-channel --list
```

### チャンネルを変更

利用できる公式チャンネルはこの[ページ](http://nixos.org/channels/)で確認できます。

チャンネルの種類は

- 安定チャンネル: 命名規則`nixos-YY-MM`
  安定チャンネルのアップデートは主にバッグフィックスとなります。
- 開発チャンネル: `nixos-unstable`
  開発チャンネル、最新の昨日も含めるがプロダクションシステムには向いてない。
- スモールチャンネル: 命名規則`nixos-[unstable|YY-MM]-small``
  該当チャンネルよりバイナリパッケジが少ない。サーバに向いています。

次のコマンドでチャンネルを変更できます

```shell
$ nix-channel --add https://nixos.org/channels/チェンネル名 nixos
```

したがって、`nixos-unstable`チャンネルを利用する場合は

```shell
$ nix-channel --add https://nixos.org/channels/nixos-unstable nixos
```

### チェンネルのアップデート

```shell
$ nix-channel --update
```

## パッケージ

### パッケージの検索

`nix-env`コマンドでパッケージを検索できます。

```shell
$ nix-env -qaP 'firefox'
```

正規表現も使えます


```shell
$ nix-env -qaP 'fire.*'
```

`nox`というパッケージ検索インストールヘルパーがあります。
`nix-env`よりは使いやすいのでメインで使うのはおすすめです。

```shell
$ nox firefox
```

### パッケージのインストール

Nixではマルチユーザーパッケージインストールが可能のため、パッケージのインストールには2つの方法があります。

NixOSの宣言型設定を活かしたり、シングルユーザーで使用したりする場合はシステムプロフィールへのインストールがおすすめです。

#### ユーザプロフィールに

一般Linuxディストリビューションと同様にコマンドを実行してパッケージをインストールする。

```shell
$ nix-env -i firefox
```

- メリット: 一般ユーザがインストールできる
- デメリット: 宣言型ではない

#### システムプロフィールに(NixOSのみ)

`/etc/nixos/configuration.nix`でシステムレベルでインストールするパッケージを指定できます。
該当設定項目は`environment.systemPackages`となります。

```nix
  environment.systemPackages = with pkgs; [
    firefox
    termite
    wget
  ];
```

パッケージを追加した後は`nixos-rebuild switch`で設定を適用し、パッケージをインストールします。

```shell
$ nixos-rebuild switch
```

- メリット: 宣言型である
- デメリット: root権限が必要

### パッケージのアップデート

NixはNixストアで利用しているチャンネルに合っているnixpkgsをもっていますので、
パッケージアップデートをするは2ステップです。

1. チャンネルをアップデートして、ストア内のnixpkgsをアップデートする
2. パッケージをアップデートする

#### パッケージのアップデート

ユーザパッケージは  

```shell
$ nix-env -u
```

システムパッケージは

```shell
$ nixos-rebuild switch --update
```

で更新できます。

`nixos-rebuild switch`は`configuration.nix`を再評価し、パッケージ以外にサービスやモジュールを同時にアップデートします。

アップデート結果を試す場合は、アップデート後の状態のバーチャルマシンを作りましょう。

```shell
$ nixos-rebuild build-vm
```

`nixos-rebuild`には`-I nixos-config=`任意の設定ファイルと`-I nixpkgs=`で任意のnixpkgsパスを利用できます。

```
$ nixos-rebuild build-vm -I nixpkgs=~/my-project/nixpkgs/ -I nixos-config=~/my-project/configuration.nix
```

コマンドを実行したフォルダーに`result/bin`フォルダーが作成され、その中にバーチャルマシンの起動プログラムがあります。

```shell
$ ./result/bin/run-*-vm
```

※ バーチャルマシンにはホストのデータがアクセスできないので、ユーザ等のデータは利用できません。

### パッケージを試す

`nix-shell`で簡単にパッケージを試す事ができます。

```shell
$ nix-shell -p qutebrowser
$ qutebrowser
```

※ `-p`の後に複数のパッケージを指定できます。

### パッケージの削除

Nixの仕様上、パッケージを直接アンインストールする事はできません。
アンインストールするためにはパッケージをアンリンクしてから、ガーベージコレクションを実行します。

#### パッケージのアンリンク

ユーザプロフィールにインストールしたパッケージなら

```shell
$ nix-env -e firefox
```

グローバルプロフィールにインストールされたパッケージは`configuration.nix`の`environment.systemPackages`から削除してから

```shell
$ nixos-rebuild switch
```

### ガーベージコレクション

NixOSのロールバック機能のために以前のプロフィール世代に利用されているパッケージが必要です。
古いプロフィール世代を削除することで、NixOSは不要なパッケージを判断し、ストアから削除します。

```shell
$ nix-collect-garbage --delete-older-than 14d
```

`--delete-older-than`の`14d`は14日以上の古いプロフィール世代を削除し、不要になったパッケージ（世代にリンクされていないパッケージ）をストアから削除します。

使い方によってNixストアの利用領域は大きくなりやすいので、定期的にガーベージコレクションを行いたいましょう。

# プロフィール世代のリストアップ

ユーザプロフィールは

```shell
$ nix-env --list-generations
```

システムプロフィールは(root権限必要)

```
$ nix-env -p /nix/var/nix/profiles/system --list-generations
```

## ロールバック

プロフィール世代とシステム世代をそれぞれロールバックできます。

### ユーザプロフィールのロールバック

まずは`nix-env`で世代を確認します

```shell
$ nix-env --list-generations
```

18世代目にロールバックしたい場合は

```shell
$ nix-env --switch-generation 18
```

### システムプロフィール

まずは`nix-env`で世代を確認します

```
$ nix-env -p /nix/var/nix/profiles/system --list-generations
```

105世代目にロールバックしたい場合は

```shell
$ nix-env -p /nix/var/nix/profiles/system --switch-generation 105
```

### システムチャンネル

まずは`nix-env`で世代を確認します

```
$ nix-env -p /nix/var/nix/profiles/per-user/root/channels --list-generations
```

22世代目にロールバックしたい場合は

```shell
$ nix-env -p /nix/var/nix/profiles/per-user/root/channels --switch-generation 22
```
