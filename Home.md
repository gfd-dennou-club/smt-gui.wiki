Welcome to the smt-gui and smt-vm wiki!

# SmT とは

SmT は smalruby を元に作成したマイコン向けのビジュアルプログラミングツールです． 
セットアップのためには [[smt-gui|https://github.com/gfd-dennou-club/smt-gui/]] と [[smt-vm|https://github.com/gfd-dennou-club/smt-vm]] の 2 つが必要です．

## SmT で拡張機能を作る

以下では Sample という名の拡張機能を作成する例を示す．

### 拡張機能の基礎

まずは公式の[[Scratch 3.0の拡張機能を作ってみよう|https://ja.scratch-wiki.info/wiki/Scratch_3.0%E3%81%AE%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86]] 
を参照してブロックを作る．

+ [[SmTのインストール|SmT_setup]]
+ [[GUI 側の設定|SmT-gui-extensions]]
+ [[VM 側の設定|SmT-vm-extensions]]

ここまで行った段階で，ターミナル上で smt-gui  npm start コマンドを実行し，http://localhost:8601 に接続し，問題のないことを確認する．

```
$ cd smt-gui
$ npm start
``` 

### 日本語化

ブロックやカテゴリ名の日本語化を行う．

+ [[日本語化|SmT-vm-i18n]]


### ブロックから Ruby への変換

ブロックに対応する mruby/c コードを作成する．

+ [[ruby-generator|SmT-gui-rubygen]]
