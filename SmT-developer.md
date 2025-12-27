# SmT とは

SmT は smalruby を元に作成したマイコン向けのビジュアルプログラミングツールです． 
セットアップのためには [[smt-gui|https://github.com/gfd-dennou-club/smt-gui/]] と [[smt-vm|https://github.com/gfd-dennou-club/smt-vm]] の 2 つが必要です．

node.js のインストール (Debian, Ubuntu の場合)．
```shell
$ sudo -s 
# curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
# apt install -y nodejs
```

作業ディレクトリの作成
```
$ mkdir SmT
$ cd SmT
```

ソースの取得. ただし，smt-vm は scratch-vm にリネームする必要がある．
```
$ git clone https://github.com/gfd-dennou-club/smt-gui.git
$ git clone https://github.com/gfd-dennou-club/smt-vm.git scratch-vm
```
コンパイルと scratch-vm の置き換え
```
$ cd ~/SmT/scratch-vm
$ npm install
$ npm link    (エラーが出た場合は  $ sudo npm link する)

$ cd ~/SmT/smt-gui
$ npm install
$ npm link scratch-vm
```

SmT の実行．環境変数をしていないと SSL 回りのエラーが発生することがある．
```
$ export NODE_OPTIONS=--openssl-legacy-provider
$ npm start
``` 
ローカルで実行している場合は，ブラウザで http://localhost:8601 にアクセスする．

## SmT で拡張機能を作る

以下では Sample という名の拡張機能を作成する例を示す．

### 拡張機能の基礎

まずは公式の[[Scratch 3.0の拡張機能を作ってみよう|https://ja.scratch-wiki.info/wiki/Scratch_3.0%E3%81%AE%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86]] 
を参照してブロックを作る．

+ [[GUI 側の設定|SmT-gui-extensions]]
+ [[VM 側の設定|SmT-vm-extensions]]


### 日本語化

ブロックやカテゴリ名の日本語化を行う．

+ [[日本語化|SmT-i18n]]


### ブロックから Ruby への変換

ブロックに対応する mruby/c コードを作成する．

+ [[block > Ruby|SmT-gui-rubygen]]


### Ruby からブロックからへの変換

mruby/c コードからブロックを作成する．

+ [[Ruby > block |SmT-gui-blockgen]]

## その他
+ [[メニューの調整|Smt_Menu]]
+ [[使わない拡張機能の削除|Smt_Delete_UnusedBlocks]]
+ [[デフォルトのステージ|Smt_Stage]]
+ [[補完機能|Smt_snippets]]
+ [[エディタの文字サイズ|Smt_ruby_font]]
+ [[汎用ブロックでのサンプル|Smt_Microcom_sample]]