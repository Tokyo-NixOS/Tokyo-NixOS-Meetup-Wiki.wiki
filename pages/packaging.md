# パッケージ作成

## Nixのパッケージとは

パッケージはNix Expressionで定義されます。  
Nix Expressionはパッケージを作るレシピとも考えられます。  
パッケージをパッケージレポジトリ（nixpkgs）か単独ファイルで管理できます。

## パッケージの例

では早速パッケージを定義するNix Expressionを確認しましょう。

```nix
{ stdenv, fetchurl }:

stdenv.mkDerivation {
  name = "hello-2.10";

  src = fetchurl {
    url = "mirror://gnu/hello/hello-2.10.tar.gz";
    sha256 = "0ssi1wpaf7plaswqqjwigppsg5fyh99vdlb9kzl7c9lng89ndq1i";
  };

  meta = {
    description = "A program that produces a familiar, friendly greeting";
    longDescription = ''
      GNU Hello is a program that prints "Hello, world!" when you run it.
      It is fully customizable.
    '';
    homepage = http://www.gnu.org/software/hello/manual/;
    license = stdenv.lib.licenses.gpl3Plus;
    maintainers = [ stdenv.lib.maintainers.eelco ];
    platforms = stdenv.lib.platforms.all;
  };
}
```

Nix言語に慣れていないとかなりわかりにくいですね。
ここで大事なポイントはパッケージ定義は**関数**であることです。

行ごとを確認しましょう、まずは

```nix
{ stdenv, fetchurl }:
```

Nix言語の関数の書き方です、`{`と`}`に囲まれたのは関数の引数、`:`の後は関数の本体となります。

例えば、`{ a, b }: a + b`は`a`と`b`を足す関数にあります。

この関数の引数は`stdenv`と`fetchurl`であります
。
- `stdenv`はstandard environment(標準環境)の略であります、パッケージをビルドできる一般ツールを含めます。
- `fetchurl`はurlとハッシュで指したファイルをダウンロードできる関数、`fetchurl`以外にはGitHubからファイルをダウンロードする`fetchFromGitHub`などの関数もあります。

では一行目は`stdenv`と`fetchurl`引数をもった関数を定義します。

次の行は

```nix
stdenv.mkDerivation {
```

となります。

引数で渡された`stdenv`を利用します。  
`stdenv`はセットであります（セットは一般のキーバリューデータ構造であります）。  
Nix言語では`s.k`は`s`セットの`k`キーのバリューを返します。  
セットは`{}`で定義できます、例:`{ a = 1; x = "foo"; }`。セットは関数の頭によく似ていますが、別なものとなりますので間違わないように注意しましょう。


`mkDerivation`は`stdenv`で定義された関数です。  
`mkDerivation`の引数は特定なキーをもったセットで、結果はderivation(導出)であります。  
導出は多少わかりづらい概念であるので、今のところは簡単にパッケージレシピとビルドされたパッケージの中間的な物と考えればよいです。  
ちなみに、`mkDerivation`の`mk`はmakeの略であって、`mkDerivation`「導出生成」と意味します。

料理の例えを続けますとこんな感じになります

```
{ キッチン, 買い物かご }:

料理を作る {
  # いろいろ
}
```

まだ二行目ですが、説明はほぼ完了しています。

のこりは`mkDerivation`の引数の形式だけです。

`mkDerivation`の引数セットに多くのオプションがあります。  
すべてをわかる必要はないですが、基本をわかるとパッケージは作りやすい。

必須な項目は2つだけです:

- `name`: パッケージの名前(バージョンを含む)
- `src`: パッケージのソースファイル

一般的なmake系パッケージであれば、この2つを定義するだけで自動的にパッケージがビルドされます！

では例のパッケージでこのキーを確認しましょう:

```
  name = "hello-2.10";
```

※: Nix言語ではセット内の`;`はキーバリューペアの**セパレーター**となります。

作るパッケージの名前は`hello-2.10`であると意味します。  
バージョン番号と名前を分ける書き方もよく使われています、`hello-2.10`の場合はこのようになります。

```
  version = "2.10";
  name = "hello-${version}";
```

※: `name`を`version`の上に書く場合は`rec`キーワードを使って再帰セットと宣言する必要があります: `rec { name = "hello-${version}"; version = "2.10"; }`

次は`src`キーです。`src`はパッケージのソースファイルを定義します。  
ローカルファイルを定義する事もできますが、大抵の場合はネットからソースを取得します。

```
  src = fetchurl {
    url = "mirror://gnu/hello/hello-2.10.tar.gz";
    sha256 = "0ssi1wpaf7plaswqqjwigppsg5fyh99vdlb9kzl7c9lng89ndq1i";
  };
```

`hello`の場合は`src`の値は`fetchurl`関数とその引数となります。  
`fetchurl`関数はurlとハッシュを利用し、urlに該当するファイルをダウンロードして、ダウンロードしたファイルのハッシュを引数のハッシュと比較します。

ソースがあれば、Nixは標準方法で`configure`と`make`し、パッケージをビルドとインストールします。

例で残りのキーは`meta`となります。  
`meta`はセットであって、パッケージのメタ情報を宣言します。  
メタ情報はビルドに影響をほとんどしないで、主に外部ツールと連携に使われています。  
では`hello`で設定されている`meta`のキーを確認しましょう:

- `description`: パッケージの一行紹介 
- `longDescription`: パッケージの詳細紹介
- `homepage`: パッケージのホームページ
- `license`: パッケージのライセンス
- `maintainers`: パッケージのメンテナ
- `platforms`: パッケージが対応するプラットフォーム

では最後にのう一度`hello`のNix Expressionを確認しましょう

```nix
# stdenvとfetchurl引数の関数を定義
{ stdenv, fetchurl }:

# stdenv.mkDerivation関すを呼び出し、セットを引数で渡します
stdenv.mkDerivation rec {

  # パッケージ名とバージョン
  name = "hello-2.10";

  # ソースファイルをfetchurl関数で取得
  src = fetchurl {
    # rec で再帰セットを使うためにnameキーを参照できます
    url = "mirror://gnu/hello/${name}.tar.gz";
    sha256 = "0ssi1wpaf7plaswqqjwigppsg5fyh99vdlb9kzl7c9lng89ndq1i";
  };

  # パッケージのメタ情報
  meta = {
    description = "A program that produces a familiar, friendly greeting";
    longDescription = ''
      GNU Hello is a program that prints "Hello, world!" when you run it.
      It is fully customizable.
    '';
    homepage = http://www.gnu.org/software/hello/manual/;
    license = stdenv.lib.licenses.gpl3Plus;
    maintainers = [ stdenv.lib.maintainers.eelco ];
    platforms = stdenv.lib.platforms.all;
  };
}
```

## mkDerivation

`hello`はとても単純なパッケージであって、標準ビルドにすべておまかせしてもビルドできますがそう簡単に行かないパッケージも多くあります。  
そのため`mkDerivation`に渡すセットにはたくさんなオプションがあります。([ドキュメンテーション](https://nixos.org/nixpkgs/manual/#chap-stdenv))

すべてのオプションを説明すると逆に混乱するので、まずは基本の仕組みを紹介します。

ビルドは**フェーズ**で別れています。書くフェースはビルドの一つの段階を管理します。

標準フェーズは:

- 解凍フェース(`unpackPhase`): ソースファイルを解凍するフェーズ
- パッチフェーズ(`patchPhase`): ソースファイルをパッチするフェーズ
- 設定フェーズ(`configurePhase`): ソースファイルをビルド準備します、デフォルトでは`./configure`を実行します。
- ビルドフェーズ(`buildPhase`): ソースファイルをコンパイルします、デフォルトでは`make`を実行します。
- チェックフェーズ(`checkPhase`): `doCheck`キーが`true`の場合はビルドをチェックします、デフォルトでは実行されないフェーズ。
- インストールフェーズ(`installPhase`): Nixストアにパッケージをインストールするフェーズ、デフォルトでは`make install`を実行します。
- フィックスフェーズ(`fixupPhase`): パッケージにNix専用の修正をします。
- 配布フェーズ(`distributionPhase`): `doDist`キーが`true`の場合に配布用のファイルを作成するフェースです、デフォルトでは実行されません。

すべてのフェーズはフェーズ熟考前とフェーズ実行後のフックがあります、例えば`unpackPhase`の場合は`preUnpack`と`postUnpack`が利用できます。

各フェーズには専用なキーもあります、その中でよく使うものは

- `patchPhase`:
  - `patches`: 当てるパッチの配列です、ローカルファイルとネットワークからダウロードするファイルを利用できます

        ```
        patches = [ ./my-patch.patch (fetchpatch { name = ...; url = ...; sha256= ...; }) ];
        ```

- `buildPhase`:
  - `makeFlags`: `make`に渡すフラグ

        ```
        makeFlags = [ "-DBUILD_icons=TRUE" "-DBUILD_plasma=TRUE" ];
        ```


### 依存関係

依存関係は`buildInputs`キーで管理します。  
例えばパッケージに`gtk`依存を追加する場合は関数頭と`buildInputs`に`gtk`を追加すればいいです。(`meta`省略)

```nix
{ stdenv, fetchurl, gtk }:

stdenv.mkDerivation rec {
  name = "hello-2.10";

  src = fetchurl {
    url = "mirror://gnu/hello/${name}.tar.gz";
    sha256 = "0ssi1wpaf7plaswqqjwigppsg5fyh99vdlb9kzl7c9lng89ndq1i";
  };

  buildInputs = [ gtk ];

}
```


## Tips

### データファイルを利用する

たまにソース以外にデータファイルを必要とするパッケージがあります。その場合では`let`を利用し、そのデータファイル情報を`mkDerivation`のスコープにもっていき、該当フェーズで利用します。

`fcitx-mozc`パッケージからの例:


```nix
{ clangStdenv, fetchFromGitHub, fetchurl, fetchpatch, fetchsvn, gyp, which, ninja, 
  python, pkgconfig, protobuf, gtk, zinnia, qt4, libxcb, tegaki-zinnia-japanese,
  fcitx, gettext }:
let
  japanese_usage_dictionary = fetchsvn {
    url    = "http://japanese-usage-dictionary.googlecode.com/svn/trunk";
    rev    = "10";
    sha256 = "0pyrpz9c8nxccwpgyr36w314mi8h132cis8ijvlqmmhqxwsi30hm";
  };
  icons = fetchurl {
    url    = "http://download.fcitx-im.org/fcitx-mozc/fcitx-mozc-icon.tar.gz";
    sha256 = "10bdjn481jsh32vll7r756l392anz44h6207vjqwby3rplk31np1";
  };
in clangStdenv.mkDerivation rec {
  name    = "fcitx-mozc-${version}";
  version = "2.17.2313.102";

  src = fetchFromGitHub {
    owner  = "google";
    repo   = "mozc";
    rev    = "3306d3314499a54a4064b8b80bbc1bce3f6cfac4";
    sha256 = "0l7mjlnbm6i1ipni8pg9ym5bjg3rzkaxi9xwmsz2lddv348sqii2";
  };

  nativeBuildInputs = [ gyp which ninja python pkgconfig ];
  buildInputs = [ protobuf gtk zinnia qt4 libxcb fcitx gettext ];

  postUnpack = ''
    rmdir $sourceRoot/src/third_party/japanese_usage_dictionary/
    ln -s ${japanese_usage_dictionary} $sourceRoot/src/third_party/japanese_usage_dictionary
    tar -xzf ${icons} -C $sourceRoot
  '';
```

`japanese_usage_dictionary`と`icons`は`src`と別圧縮ファイルとなりますが、パッケージビルドには必要です。  
`src`を解凍した後に、`postUnpack`で`japanese_usage_dictionary`をビルドフォルダーにリンクし、`アイコン`あっすくファイルをビルドフォルダーに解凍します。


## パッケージ作成の手順

パッケージを作成する前にはパッケージがnixpkgsで存在しないのを確認しましょう。

作成には2つの方法があります

- ローカルnixpkgsクローンを利用: レポジトリの準備の手間がありますが、プールリクエストしやすいです
- 単独パッケージ:  簡単に作れますが、PRをする際にレポジトリのクローンの関すの頭の修正が必要となります

初心者に取って一番な単独パッケージの方法から紹介します。

利点としては

- 関数頭がシンプルで済む
- Nix expressionだけでパッケージをビルドできます


## 単独パッケージ

`hello`パッケージの単独バージョンを見ましょう

```nix
{ pkgs ? import <nixpkgs> {} }: 
with pkgs;

stdenv.mkDerivation rec {
  name = "hello-2.10";

  src = fetchurl {
    url = "mirror://gnu/hello/${name}.tar.gz";
    sha256 = "0ssi1wpaf7plaswqqjwigppsg5fyh99vdlb9kzl7c9lng89ndq1i";
  };
}
```

※ 単独パッケージは外部ツールのの連携はないので、`meta`キーは必要内です。

このNix expressionを`hello.nix`に保存して、`nix-build hello.nix`を実行すれば、パッケージをビルドできます。  
ビルドされた結果は`nix-build`が実行されたフォルダーに`result`と言ったNixストアパッケージへのリンクを作ります。  
実行可能プログラムは`./result/bin/`以下に入っていますので、実行を試しましょう。

`nixpkgs`でのパッケージの書き方と比べて、関数頭しか変わらないです。  
では分析しましょう:

```nix
{ pkgs ? import <nixpkgs> {} }: 
```

多少わかりにくいので、括弧をつけましょう

```nix
{ pkgs ? ((import <nixpkgs>) {}) }: 
```

この短い記述でいろいろをやっています。  
まずは`{ pkgs }:`は`pkgs`を引数を利用する関数頭です（関数頭はセットと異なって`:`がついています）  
関数頭で`{ var ? "value" }:`は`var`引数に`"value"`デフォルト値を設定します、言い方を変えて、`var`が渡されていない場合に`var`を`"value"`にします。  
今回の例では`pkgs`引数のデフォルトバリューを`import <nixpkgs> {}`にします。

`import <nixpkgs> {}`に優先を表す括弧をつけると`((import <nixpkgs>) {})`になります。  
`import`はNixのビルトイン関数であります、`import`でNix Expressionを文字通りにインポートできます。  
`<nixpkgs>`は特別省略であり、`NIX_PATH`環境変数で定義された`nixpkgs`を指します。

`<nixpkgs>`のパスは次のコマンドで確認できます:

```bash
# echo $NIX_PATH
```

で`import`関数はパスをフォルダーを渡された時に`default.nix`を読み込みますので、`NIX_PATH`の`default.nix`をインポートします。

最後のパーツは`((import <nixpkgs>) {})`の`{}`です、インポートされる`default.nix`は関数であるために引数を渡さないと結果が帰ってこないです。  
特別な引数を渡す必要は内ので、空セット`{}`を渡します。

説明が大分長くなりましたが、一言でまとめると`{ pkgs ? import <nixpkgs> {} }:`は`pkgs`引数に`nixpkgs`を読み込ませます。

次の行に出てくる`with pkgs;`は`pkgs`のキーを次のexpressionのスコープに共有します。  
簡単にいいますと`stdenv`と`fetchurl`が`pkgs`に含まれているので、`with`のおかげで`pkgs.stdenv.mkDerivation`や`pkgs.fetchurl`を書く必要がなく、`pkgs`を省略できます。


## 単独パッケージ -> nixpkgs


単独パッケージの作成が終わったら、`nixpkgs`に登録する事はできます。

まずはローカルに`nixpkgs`のクローンを作ります:

```
# git clone https://github.com/NixOS/nixpkgs.git
# cd nixpkgs
```

`nixpkgs`にはNixで利用すべてのパッケージとNixOS関連のソースコードが管理されています。

トップレベルフォルダーは

- `doc`: `nixpkgs`のドキュメンテーション
- `lib`: Nix言語のライブラリ関数
- `maintainers`: メンテナ用のスクリプト等
- `nixos`: NixOS関連コード
- `pkgs`: パッケージ

パッケージは`pkg`フォルダーの下に入ります、`pkg`以下はカテゴリ毎にフォルダーがあります。  
パッケージをどのフォルダーに置くにルールが曖昧で、一番カンタンのは似たパッケージを探し、そのパッケージと同じカテゴリに置けば良いです。

例としては先程の単独パッケージを利用します。  
`hello`はすでに`nixpkgs`に存在しますので、パッケージ名を`my-hello`に変更します。

`my-hello.nix`:

```nix
{ pkgs ? import <nixpkgs> {} }: 
with pkgs;

stdenv.mkDerivation rec {
  name = "my-hello-2.10";

  src = fetchurl {
    url = "mirror://gnu/hello/${name}.tar.gz";
    sha256 = "0ssi1wpaf7plaswqqjwigppsg5fyh99vdlb9kzl7c9lng89ndq1i";
  };
}
```

プールリクエストのためにパッケージ専用ブランチを作りましょう:

```bash
# git checkout -b pkg/my-hello
```

`hello`は`pkgs/applications/misc/`の下にありますので、`my-hello`も同様に`pkgs/applications/misc/`に置きましょう。
まずはフォルダーを作ります。

```bash
# mkdir pkgs/applications/misc/my-hello/
```

`nixpkgs`ではパッケージのNix expression名を`default.nix`にする決まりがあります。

```bash
# cp my-hello.nix pkgs/applications/misc/my-hello/default.nix
```

次のステップは`my-hello`をパッケージリストに登録します、`nixpkgs`のパッケージリストは`pkgs/top-level/all-packages.nix`にあります。

パッケージリストは瀬戸であり、書くパッケージはキーであります。
書き方は:

```
  キー = callPackage パス 引数;
```

`callPackage`は`import`の様にNix expressionをインポートし、他のパッケージを読み込んだNix expressionのスコープに共有します。

`hello`パッケージの記述を確認しましょう

```
  hello = callPackage ../applications/misc/hello { };
```

`my-hello`のパッケージ定義

```
  my-hello = callPackage ../applications/misc/my-hello { };
```

残りは`my-hello`のNix expressionの関数頭の修正と`meta`キーの追加。

単独パッケージの関数頭は

```
{ pkgs ? import <nixpkgs> {} }: 
with pkgs;
```

`callPackage`のおかげで`pkgs`のすべてのキーは関数頭で利用できます。  
そのためNix Expressionに利用するパッケージを関数頭に入れればいいです。  
`my-hello`は`stdenv`と`fetchurl`を利用しますので、次のように関数頭を修正します。

```
{ stdenv, fetchurl }: 
```

※ `with pkgs;`は不要となりますので、行ごとを削除します。

後は`mkDerivation`の`meta`を追加すれば完成します。

`hello`パッケージの`meta`セットを確認しましょう

```
  meta = {
    # パッケージの概要、一行内で「.」をつけないです
    description = "A program that produces a familiar, friendly greeting";
    # パッケージの紹介
    longDescription = ''
      GNU Hello is a program that prints "Hello, world!" when you run it.
      It is fully customizable.
    '';
    # パッケージのホームページ
    homepage = http://www.gnu.org/software/hello/manual/;
    # パッケージのライセンス
    license = stdenv.lib.licenses.gpl3Plus;
    # パッケージのメンテナ
    maintainers = [ stdenv.lib.maintainers.eelco ];
    # パッケージの対応プラットフォーム
    platforms = stdenv.lib.platforms.all;
  };
```

`license`に設定するは`stdenv.lib.licenses`セットのキーとなります、ライセンス一覧は`lib/licenses.nix`で確認できます。

`maintainers`はパッケージメンテナのリストとなります、自分をメンテナに設定する場合は`lib/maintainers.nix`に自分の情報を追加する必要があります。

`platforms`はパッケージが対応するプラットフォームになります、プラットフォーム一覧は`lib/platforms.nix`で確認できます。

パッケージが完成しましたら、`nix-build`コマンドでビルドできます。
`nixpkgs`のルートフォルダーに

```bash
# nix-build -A my-hello
```
