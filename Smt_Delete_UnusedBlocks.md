# ブロックの整理

## 使わない拡張機能を削除

+ scratch-vm/src/extension-support/extension-manager.js
+ smt-gui/src/lib/libraries/extensions/index.jsx
+ smt-gui/src/lib/ruby-generator/index.js

## 使わないカテゴリ・ブロックの削除

+ smt-gui/src/lib/make-toolbox-xml.js
  + motion, looks, sound, event, sensing, color
  + operators の中の random

## 使わない ruby-generator の削除
+ smt-gui/src/lib/ruby-generator/index.js

## 使わない code-generator の削除
+ smt-gui/src/lib/ruby-to-blocks-converter/index.js


## デフォルトのステージ (master, slave)

+ smt-gui/src/lib/default-project/index.js  (図の登録)
+ smt-gui/src/lib/default-project/project-data.js

