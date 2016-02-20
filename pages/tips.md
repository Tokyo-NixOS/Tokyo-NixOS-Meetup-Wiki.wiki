# Tips

## コマンド

### nix-storeが大きすぎ

rootユーザで下記のコマンドを実行すれば、古い利用されていないパッケージが削除されます。
`14d`は14日と意味し、14日以上の利用されていないパッケージをすべて削除します。（数十ギガを空ける事もあります）

```$
$ nix-collect-garbage --delete-older-than 14d
```

### パッケージを試す

`nix-shell`で簡単にパッケージを試す事ができます。

```shell
$ nix-shell -p qutebrowser
$ qutebrowser
```

※ `-p`の後に複数のパッケージを指定できます。

### 楽にパッケージを検索とインストール

`nox`は`nix-env`より簡単でわかりやすくパッケージをインストールと検索できます。

```
$ nox browser
```

## nixpkgs

### nixpkgsからマニュアルを生成する

nixpkgsのルートフォルダーからマニュアルを生成できます。

```shell
$ nix-build -A manual ./nixos/release.nix
```

このコマンドの結果でパスが表示されます(例`/nix/store/7ifwmq7wpyzsxlf3ciskss1zixqfzdzz-nixos-manual)、マニュアルはこのフォルダーに入っています。

次のコマンドでPDFのマニュアルを生成できます。

```shell
$ nix-build -A manualPDF ./nixos/release.nix
```

### nixpkgsからISOイメージの生成

nixpkgsのルートフォルダーからNixOSのインストールCDのISOイメージを生成できます。

```shell
$ nix-build -A iso_minimal ./nixos/release.nix
```

次のコマンドでグラフィックNixOSのインストールCDのISOイメージを生成できます。

```shell
$ nix-build -A iso_graphical ./nixos/release.nix
```

ISOの生成はNix言語で定義されているため簡単にカスタマイズできます。(`nixos/release.nix`参考)

