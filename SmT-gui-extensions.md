# smt-gui の設定 (extensions)

## 画像の用意

画像の置き場を作成する

```shell
$ cd ~/SmT/smt-gui/src/lib/libraries/extensions/
$ mkdir sample
```

適当な画像をコピーしておく．サイズが 600x372，80x80 であることに注意されたい．

```shell
$ convert -geometry  600x372 kanirobo.png   sample/sample.png
$ convert -geometry  80x80   kanirobo.png   sample/sample-small.png
```

## index.jsx の編集

smt-gui/src/lib/libraries/extensions/index.jsx を以下のように編集する．

```JavaScript
//略
//59行目付近
import sampleIconURL from './sample/sample.png';
import sampleInsetIconURL from './sample/sample-small.png';

//略
//62行目付近
const extensions = [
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
    // 略
```
