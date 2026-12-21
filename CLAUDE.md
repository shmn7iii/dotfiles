# CLAUDE.md

shmn7iii の dotfiles (macOS が主、Linux は一部)。このファイルはこのリポジトリで作業するときの指示で、各マシンには配布されない。

## 反映のされ方

`make install` / `make ubuntu-server` / `make macos` がセットアップ (手順は README)。どれも実行したマシンの HOME や OS 設定を書き換えるので、確認のためだけに実行しない。

- `.zshrc` `.zshrc.aliases` `.vimrc`: `script/setup.sh` が HOME にシンボリックリンクする。リポジトリの編集がそのまま反映される
- `config/` → `~/.config`、`ssh/` → `~/.ssh`: **コピー** (`cp -ri`)。編集しても再セットアップするまで反映されず、マシン側の変更もリポジトリに戻らない。パスは BSD cp (macOS) の挙動が前提で、GNU cp では配置先が `~/.config/config` のようにずれることがある
- `Brewfile` (`script/brew.sh`)、`script/defaults.sh`: macOS のみ
- `applications/` `terminal/`: 各アプリの設定の書き出し。スクリプトからは使わないので、反映はアプリ側で手動インポートする

## 注意

- starship の設定は `config/starship.toml` が使われる。直下の `starship.toml` は内容が別で、どのスクリプトからも参照されない
- マシン固有の設定は `~/.zshrc.local`、各 ○○env の初期化は `~/.zshrc.langenv` (`script/langenv.sh` が追記) に置き、コミットしない
