# `configuration.nix`

`configuration.nix`でシステムの様々な設定ができます。  
`configuration.nix`を変更した後は`nixos-rebuild switch`コマンドでシステムを再構築する必要があります。

```shell
$ nixos-rebuild switch
```

### カーネルバージョンを変更

Linuxカーネルの4.1を利用する場合は。

```nix
  boot = {
    kernelPackages = pkgs.linuxPackages_4_1;
  };
```

利用できるカーネルは

```bash
$ nix-env -qaP 'linux'
```

### トラックバックの設定

```nix
  services = {
    xserver = {
      synaptics.enable = true;
      synaptics.twoFingerScroll = true;
    };
  };
```

### フォントの設定

システムにインストールするフォントとfontconfigの設定は`configuration.nix`でできます

```nix
  fonts = {
    fonts = with pkgs; [ 
      ipafont
      powerline-fonts
      baekmuk-ttf
      kochi-substitute
      carlito
    ];

    fontconfig = { 
      defaultFonts = {
        monospace = [ 
          "DejaVu Sans Mono for Powerline"
          "IPAGothic"
          "Baekmuk Dotum"
        ];
        serif = [ 
          "DejaVu Serif"
          "IPAPMincho"
          "Baekmuk Batang"
        ];
        sansSerif = [
          "DejaVu Sans"
          "IPAPGothic"
          "Baekmuk Dotum"
        ];
      };
    };
  };
```

### configuration.nixを分散

`configuration.nix`は大きくなるとわかりにくいですが、
ファイルを分散する事で関連項目をまとめれます。


```nix
  imports = [ 
    ./hardware-configuration.nix
    ./fonts.nix
  ];
```

/etc/nixos/fonts.nix


```nix
{ config, lib, pkgs, ... }:

{
  fonts = {
    fonts = with pkgs; [ 
      ipafont
      powerline-fonts
      baekmuk-ttf
      kochi-substitute
      carlito
    ];

    fontconfig = { 
      defaultFonts = {
        monospace = [ 
          "DejaVu Sans Mono for Powerline"
          "IPAGothic"
          "Baekmuk Dotum"
        ];
        serif = [ 
          "DejaVu Serif"
          "IPAPMincho"
          "Baekmuk Batang"
        ];
        sansSerif = [
          "DejaVu Sans"
          "IPAPGothic"
          "Baekmuk Dotum"
        ];
      };
    };
  };
}
```

### プリンターとスキャナー

プリンター(HPプリンターの例、別なプリンターには別なドライバーが必要)

```nix
  services = {
    printing = {
      enable  = true;
      drivers = [ pkgs.hplip ];
    };
  };
```

スキャナー(HPプリンターの例、別なプリンターには別なドライバーが必要)

```nix
  hardware = {
    sane.enable = true;
    sane.extraBackends = [ pkgs.hplipWithPlugin ];
  };
```

### FirefoxやChromiumのFlashプラグインを有効にする


```nix
  nixpkgs.config = {
    allowUnfree = true;
    firefox = {
      enableAdobeFlash       = true;
      enableGoogleTalkPlugin = true;
    };
    chromium = {
      enablePepperFlash = true;
      enablePepperPDF   = true;
    };
  };
```

### 複数nixpkgsバージョンのパッケージを利用する


```nix
{ config, pkgs, ... }:


let

  # 16.09 チャンネル
  pkgs-1609     = import (fetchTarball https://github.com/nixos/nixpkgs-channels/archive/nixos-16.09.tar.gz) {};

  # unstable チャンネル
  pkgs-unstable = import (fetchTarball https://github.com/nixos/nixpkgs-channels/archive/nixos-unstable.tar.gz) {};

  # 特定なコミットのパッケージ
  pkgs-58d44a3  = import (fetchTarball https://github.com/nixos/nixpkgs/archive/58d44a3.tar.gz) {};

in
{

  #...

  environment.systemPackages = [
    pkgs.tree

    # 16.09 pkgs
    pkgs-1609.hello

    # unstable pkgs
    pkgs-unstable.htop

    # 58d44a3 pkgs
    pkgs-58d44a3.wireguard
  ];

}
```
