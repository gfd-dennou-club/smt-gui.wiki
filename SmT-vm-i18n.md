# 表記の日本語化

プログラム中で FormattedMessage タグで書かれた部分は，多言語化することができる．
id に指定した文字列に対して，他言語での表記を教えていくことになる．

```
            <FormattedMessage
                defaultMessage="Sample"
                description="Name for the 'sample' extension"
                id="gui.extension.sample.name"
            />
```

## GUI 側の設定

拡張機能作成の[[GUI 側の設定|SmT-gui-extensions]]で作成したファイルの name, text の項目を以下のように修正する

### smt-gui/src/lib/libraries/extensions/index.jsx 

以下のように，カテゴリ名と説明が <FormattedMessage /> タグでくくられていることを確認する．

```JavaScript
//略
    {
        name: (
            <FormattedMessage
                defaultMessage="Sample"
                description="Name for the 'sample' extension"
                id="gui.extension.sample.name"
            />
        ),
        extensionId: "sample",
        iconURL: sampleIconURL,
        insetIconURL: sampleInsetIconURL,
        description: (
            <FormattedMessage
                defaultMessage="Sample blocks"
                description="Sample blocks for SmT"
                id="gui.extension.sample.description"
            />
        ),
        featured: true,
    },
//略
```

### 多言語化ファイルの設定

新しく作成した拡張機能 Sample の説明を日本語にする場合は，
smt-gui/src/locales/ja.js と smt-gui/src/locales/ja-Hira.js に以下のような行を加える．
上記で設定した id を使っている．

smt-gui/src/locales/ja.js 
```
    "gui.extension.sample.name": "サンプル",
    "gui.extension.sample.description": "サンプル",
```

smt-gui/src/locales/ja-Hira.js 

```
    "gui.extension.sample.name": "さんぷる",
    "gui.extension.sample.description": "さんぷる",
```

## VM 側の設定

### smt-gui/src/lib/libraries/extensions/index.jsx 

拡張機能作成の[[VM側の設定|SmT-vm-extensions]]で作成したファイルの name, text の項目を以下のように修正する


```JavaScript
//略

    //ブロック定義
    getInfo () {
        return {
            id: 'sample',
            name: formatMessage({
                id: 'sample.name',
                default: 'Sample'
            }),
            menuIconURI: menuIconURI,
            blockIconURI: blockIconURI,
            blocks: [
                {
                    opcode: 'command0',
                    text: formatMessage({
                        id: 'sample.command0',
                        default: 'command0'
                    }),
                    text: 'command',
                    blockType: BlockType.COMMAND,
                },
                {
                    opcode: 'value0',
                    text: formatMessage({
                        id: 'sample.value0',
                        default: 'value0'
                    }),
                    blockType: BlockType.REPORTER
                },
                {
                    opcode: 'flag0',
                    text: formatMessage({
                        id: 'sample.flag0',
                        default: 'flag0'
                    }),
                    blockType: BlockType.BOOLEAN
                },
                {
                    opcode: 'command1',
                    text: formatMessage({
                        id: 'sample.command1',
                        default: 'command [TEXT] [NUM]',
                    }),
                    blockType: BlockType.COMMAND,
                    arguments: {
                        TEXT: {
                            type: ArgumentType.STRING,
                            defaultValue: "hello"
                        },
                        NUM: {
                            type: ArgumentType.NUMBER,
                            defaultValue: 2
                        }
                    }
                },
                {
                    opcode: 'command2',
                    text: formatMessage({
                        id: 'sample.command2',
                        default: 'command [TEXT1]',
                    }),
                    blockType: BlockType.COMMAND,
                    arguments: {
                        TEXT1: {
                            type: ArgumentType.STRING,
                            menu: 'menu1',
                            defaultValue: SampleMenu1.RIGHT
                        }
                    }
                },
                {
                    opcode: 'command3',
                    text: formatMessage({
                        id: 'sample.command3',
                        default: 'command [TEXT1] [NUM1]',
                    }),
                    blockType: BlockType.COMMAND,
                    arguments: {
                        TEXT1: {
                            type: ArgumentType.STRING,
                            menu: 'menu1',
                            defaultValue: SampleMenu1.RIGHT
                        },
                        NUM1: {
                            type: ArgumentType.STRING,
                            menu: 'menu2',
                            defaultValue: SampleMenu2.RIGHT
                        }
                    }
                }
            ],
//略
```

### 多言語化ファイルの設定

新しく作成した拡張機能 Sample の説明を日本語にする場合は，
smt-gui/src/locales/ja.js と smt-gui/src/locales/ja-Hira.js に以下のような行を加える．
上記で設定した id を使っている．

smt-gui/src/locales/ja.js 
```
    "sample.name": "サンプル",
    "sample.command0": "コマンド",
    "sample.command1": "コマンド[TEXT][NUM]",
    "sample.command2": "コマンド[TEXT1]",
    "sample.command3": "コマンド[TEXT1] [NUM1]",
    "sample.flag0": "真偽",
    "sample.value0": "値",
```

smt-gui/src/locales/ja-Hira.js 
```
    "sample.name": "さんぷる",
    "sample.command0": "こまんど",
    "sample.command1": "こまんど[TEXT][NUM]",
    "sample.command2": "こまんど[TEXT1]",
    "sample.command3": "こまんど[TEXT1] [NUM1]",
    "sample.flag0": "しんぎ",
    "sample.value0": "あたい",
```