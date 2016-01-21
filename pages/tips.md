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

