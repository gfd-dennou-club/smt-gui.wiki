# VM 側の設定 (extensions)

## 図の用意

40x40の正方形に絵を描く。SVG 形式で保存した後に，base64 形式に変換する必要がある．Linux で既存PNG G ファイルから作成する場合は以下のように作成することができる．

```shell
$ convert -geometry 40x40 images.png tmp.png
$ inkscape -z tmp.png -o tmp.svg
$ base64  tmp.svg | tr -d '\n'
```

## 拡張機能の追加

scratch-vm/src/extensions/ 以下に sample ディレクトリを作成し，そこに index.js を作成する．

```shell
$ mkdir scratch-vm/src/extensions/sample
$ emacs -nw src/extensions/sample/index.js      (index.js の作成; エディタは emacs でも vi でも何でも良い)
```

index.js は以下のように作成する．なお，図の部分はこれは，

```JavaScript
const ArgumentType = require('../../extension-support/argument-type');
const BlockType = require('../../extension-support/block-type');
const Cast = require('../../util/cast');
const log = require('../../util/log');
const formatMessage = require('format-message');  //多言語化のために必要

//ブロックに付けるアイコン
const blockIconURI = 'data:image/svg+xml;base64,<base64エンコードした画像>';

//メニューに付けるアイコン
const menuIconURI = 'data:image/svg+xml;base64,<base64エンコードした画像>';

//メニュー定義
const KaniroboMenus = {
    menuMotorID: {
        items: [
            { id: 'kanirobo.menuMotorID.right', default: 'right', value: '1' },
            { id: 'kanirobo.menuMotorID.left', default: 'left', value: '2' }
        ]
    },
    menuMotorDir: {
        items: [
            { id: 'kanirobo.menuMotorDir.forward', default: 'forward', value: '1' },
            { id: 'kanirobo.menuMotorDir.backward', default: 'backward', value: '0' }
        ]
    },
    menuMototPower: {
        items: [
            { text: '0', value: '0' },
            { text: '50', value: '50' },
            { text: '60', value: '60' },
            { text: '70', value: '70' },
            { text: '80', value: '80' },
            { text: '90', value: '90' },
            { text: '100', value: '100' }
        ]
    }
};

function createMenuItems(menuKey) {
    return KaniroboMenus[menuKey].items.map(item => ({
        text: item.text || formatMessage({ id: item.id, default: item.default }),
        value: item.value
    }));
}

//クラス定義
class Kanirobo {
    constructor(runtime) {
        this.runtime = runtime;
    }

    getInfo() {
        return {
            id: 'kanirobo',
            name: formatMessage({ id: 'kanirobo.name', default: 'Kanirobo' }),
            menuIconURI: menuIconURI,
            blockIconURI: blockIconURI,
            blocks: [
                {
                    opcode: 'motor',
                    text: formatMessage({ id: 'kanirobo.motor', default: 'set [ID] DC motor speed [DIR] [PWR]%' }),
                    blockType: BlockType.COMMAND,

                    arguments: {
                        ID:  { type: ArgumentType.STRING, menu: 'menuMotorID'},
                        DIR: { type: ArgumentType.STRING, menu: 'menuMotorDir'},
                        PWR: { type: ArgumentType.NUMBER, menu: 'menuMototPower'}
                    }
                }
            ],
            menus: {
                menuMotorID:    { acceptReporters: false, items: createMenuItems('menuMotorID') },
                menuMotorDir:   { acceptReporters: false, items: createMenuItems('menuMotorDir') },
                menuMototPower: { acceptReporters: false, items: createMenuItems('menuMototPower') },
            }
        };
    }

    //クリックされた時の挙動. 何もしない．
    motor() {}
}
module.exports = Kanirobo;
```

### 解説

blockIconURIには、ブロックの横の画像、menuIconURIには、ブロックカテゴリでの画像が、base64エンコードされたdata urlの形で格納される。実装などはclass Scratch3NewBlocksの中にある。

getInfo ()での引数は以下のとおり:

+ id: [GUI側の設定](https://ja.scratch-wiki.info/wiki/Scratch_3.0%E3%81%AE%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86/GUI%E5%81%B4%E3%81%AE%E8%A8%AD%E5%AE%9A)で指定したextensionId。
+ name: 拡張機能の名前。
+ blocks: ブロックの配列。入れた順に表示される。
  + opcode: 保存時にJSONに書き込まれるオペコード。既存のものとかぶらないように注意が必要。
  + blockType: ブロックの種類。
    + BlockType.BOOLEAN([真偽ブロック](https://ja.scratch-wiki.info/wiki/%E7%9C%9F%E5%81%BD%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF))
    + BlockType.COMMAND([スタックブロック](https://ja.scratch-wiki.info/wiki/%E3%82%B9%E3%82%BF%E3%83%83%E3%82%AF%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF))
    + BlockType.HAT([ハットブロック](https://ja.scratch-wiki.info/wiki/%E3%83%8F%E3%83%83%E3%83%88%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF))
    + BlockType.LOOP([C型ブロック](https://ja.scratch-wiki.info/wiki/C%E5%9E%8B%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF))
    + BlockType.REPORTER([値ブロック](https://ja.scratch-wiki.info/wiki/%E5%80%A4%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF))
  + text: ブロックの名前。[と]の間に英数字を入れると引数になる。
  + arguments: 引数。
    + キー(ここでの例:TEXT)は、[ と ]に入れた文字列。
    + type: 引数の種類。
      + ArgumentType.BOOLEAN(真偽ブロック)
      + ArgumentType.NUMBER(数値入力)
      + ArgumentType.STRING(文字列入力)
    + defaultValue: 初期値。
  + menus: メニュー

## VM 拡張機能の有効化

```shell
$ vi scratch-vm/src/extension-support/extension-manager.js

      以下を修正・追加
      smalrubotS1: () => require('../extensions/scratch3_smalrubot_s1'),    //末尾にカンマ必要
      sample: () => require('../extensions/sample')
```


 