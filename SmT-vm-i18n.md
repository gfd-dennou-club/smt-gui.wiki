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

## 日本語用ファイルの編集

新しく作成した拡張機能 Sample の説明を日本語にする場合は，
smt-gui/src/locales/ja.js の末尾に以下のような行を加える．

```
    "gui.extension.sample.name": "サンプル",
    "gui.extension.sample.description": "サンプル",
```

## 日本語 (ひらがな) 用ファイルの編集

新しく作成した拡張機能 Sample の説明を日本語にする場合は，
smt-gui/src/locales/ja-hira.js の末尾に以下のような行を加える．

```
    "gui.extension.sample.name": "サンプル",
    "gui.extension.sample.description": "サンプル",
```
