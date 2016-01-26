新しく環境を作る時の設定(Mac)

0. dotfilesをcloneする
1. zsh周りの設定
2. Homebrew / Caskの設定
3. gitの設定をする


## dotfileをcloneする
~ で以下を実行。

```
$ git clone git@github.com:d-kusk/dotfiles.git
```


## zsh周り

### シェルをzshに変更する

```
$ chsh -s /usr/local/bin/zsh
```

### preztoの導入
preztoが初期設定で持っているzshの設定ファイルを設定するため、現存するファイルは退避しておく。
```
$ git clone --recursive https://github.com/sorin-ionescu/prezto.git "${ZDOTDIR:-$HOME}/.zprezto"
```

### 各設定ファイルのシンボリックリンクを貼る
シェルスクリプトでやっちゃいたい

```
$ ln -s ~/.dotfiles/zsh/.zshrc ~/.zshrc
$ ln -s ~/.dotfiles/zsh/.zshenv ~/.zshenv
$ ln -s ~/.dotfiles/zsh/.zshrc ~/.zshrc

$ ln -s ~/.dotfiles/zprezto/.zprezto ~/.zprezto
```

```
$ source ~/.zshrc // 設定ファイルの読み込み
$ exec $SHELL // シェルの再起動
```

## Homebrew / Cask のインストール

### Homebrewのインストール

```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew doctor
```

### Homebrew Caskのインストール
```
$ brew tap caskroom/cask
```

## gitの設定をする

```
$ git config --global user.name "d-kusk"
$ git config --global user.email "skydai1151@gmil.com"
```