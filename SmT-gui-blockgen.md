## 作成中.... 

以下のテキストは最新の Scratch に対応しているか十分チェックできていない．注意．

[B__SmT- (1).pdf](https://github.com/gfd-dennou-club/smt-gui/files/13313945/B__SmT-.1.pdf)


## 例

### puts (文字列) の相互変換

```
            blocks: [
                {
                    opcode: 'getTranslate',
                    text: formatMessage({
                        id: 'translate.translateBlock',
                        default: 'translate [WORDS] ',
                        description: 'translate some text to a different language'
                    }),
                    blockType: BlockType.COMMAND,
                    arguments: {
                        WORDS: {
                            type: ArgumentType.STRING,
                            defaultValue: formatMessage({
                                id: 'translate.defaultTextToTranslate',
                                default: 'hello',
                                description: 'hello: the default text to translate'
                            })
                        }
                    }
                },
```

```
    Generator.translate_getTranslate = function (block) {
        const words = Generator.valueToCode(block, 'WORDS', Generator.ORDER_NONE) || null;
        return `translate(${words})\n`;
    };
```
```
        converter.registerOnSend('self', 'translate', 1, params => {
            const {args} = params;
            if (!converter._isNumberOrStringOrBlock(args[0])) return null;

            const block = converter._createBlock('translate_getTranslate', 'value');
            converter._addTextInput(block, 'WORDS', args[0]);
            return block;
        });
```




### puts ( 文字列 ) の相互変換

```
                {  
                    opcode: 'displayText', 
                    text: formatMessage({ 
                        id: 'microbit.displayText',   
                        default: 'display text [TEXT]', 
                        description: 'display text on the micro:bit display'       
                    }), 
                    blockType: BlockType.COMMAND,   
                    arguments: { 
                        TEXT: {                
                            type: ArgumentType.STRING,   
                            defaultValue: formatMessage({   
                                id: 'microbit.defaultTextToDisplay',    
                                default: 'Hello!',     
                                description: `default text to display`     
                            })   
                        }    
                    }
                }         
```

```
    Generator.microbit_displayText = function (block) {
        const text = Generator.valueToCode(block, 'TEXT', Generator.ORDER_NONE) || null;
        return `microbit.puts(${text})\n`;
    };
```

```
        converter.registerOnSend('microbit', 'puts', 1, params => {
            const {receiver, args} = params;
            if (!converter.isStringOrBlock(args[0])) return null;
            const block = converter.changeRubyExpressionBlock(receiver, 'microbit_displayText', 'statement');
            converter.addTextInput(block, 'TEXT', args[0], 'Hello?');
            return block;
        });
```


## TIPS

現在の SmT のコードでは，
```
i2c = I2C.new( scl_pin:22, sda_pin:21 )
i2c.write( 0x3E, 0x00, 0x38 )
```
や
```
i2c = I2C.new( scl_pin:22, sda_pin:21 )
dps310 = DPS310.new( i2c )
```
というように，i2c = ... という命令と一緒であれば，i2c.xxx や ...( i2c ) は変換できる．
しかしながら，単独で i2c.write( 0x3E, 0x00, 0x38 ) や dps310 = DPS310.new( i2c ) を書くと変換できないことがある．
それは，i2c 単独の逆変換の命令として何が指定されているかに依存する．
```
        converter.registerOnSend("self", "i2c", 0, (params) => {
            const { node } = params;
//            return converter._createBlock('microcom_i2c', 'value'); // dps310 = DPS310.new( i2c ) は変換可
            return converter.createRubyExpressionBlock("i2c", node);  // i2c.write( 0x3E, 0x00, 0x38 ) は変換可
        });
```

i2c = という命令と一緒に変換をする場合は，i2c がローカル変数というように自動的に判断されるため，上記のように i2c.xxx や ...( i2c ) が converter.registerOnSend("self", "i2c", 0, (params) の記述に係わらず変換できる．

以下，Microsoft copilot の指摘を転記する．

```
いい気づきです！結論から言うと、

同じスコープ内で先に i2c = ... の代入が現れると、後続の i2c は Ruby の名前解決によって「ローカル変数参照（lvar）」
としてパースされます。逆に、代入が無い場合の単独 i2c は「self.i2c というメソッド呼び出し（send）」として扱われます。

この言語仕様に基づく AST の違いが、Ruby→ブロック変換時に発火するハンドラの違いを生み、結果として

代入あり（i2c = I2C.new(...) が同じスコープに存在）：i2c は lvar 扱い → registerOnSend("self","i2c",...) は呼ばれない
代入なし：i2c は send（self.i2c 呼び出し）扱い → registerOnSend("self","i2c",...) が呼ばれる

という現象になります。

もう少し踏み込んだ仕組み（変換器側の流れ）
SmT の Ruby→Block 逆変換はざっくり次の順序・粒度でハンドラが走ります：

式（send）レベルのハンドラ registerOnSend(...)

これは「メソッド呼び出しノード」に対してのみ発火します。


代入（vasgn）レベルのハンドラ registerOnVasgn(...)

右辺の式を検査して、必要なら ステートメントブロックへ差し替えます。


**ローカル変数参照（lvar）**の扱い（プロジェクトの実装により専用ハンドラや汎用の式変換がある）


つまり、i2c が send か lvar かで、どのハンドラが発火するかが根本的に変わるわけです。
SmT の逆変換の実装ガイドでは、インスタンスメソッドの逆変換は register* による send ハンドラを使う前提になっており、
ローカル変数は別扱いになります。 [freelance....erse.co.jp], [mext.go.jp]


なぜ「I2C の初期化と一緒に」だとうまくいくのか
今回の構成：
Rubyi2c = I2C.new( scl_pin:22, sda_pin:21 )i2c.write(0x00, 0x01)i2c = I2C.new( scl_pin:22, sda_pin:21 )dps310 = DPS310.new( i2c )その他の行を表示する

1 行目の代入により、このスコープで i2c はローカル変数として確定します。
その後の i2c.write(...) と DPS310.new(i2c) の レシーバ／引数の i2c はすべて lvar になります。
したがって、registerOnSend("self","i2c",...)（メソッド呼び出し用）は発火しません（コンソールにログが出ない理由）。
一方で、write の呼び出し（send）や、DPS310.new(...) 右辺（vasgn）はそれぞれ専用ハンドラで正常に処理され、期待通りの
ブロックに変換されます。


Ruby の言語仕様として、**「ローカル変数が先に代入されていれば、その識別子は変数として解釈される」**のが要点です。
これが AST に反映され、変換器でもそのまま影響します（SmT の逆変換のハンドラ設計は AST の種類に依存）。 

どう設計すると安定するか（おすすめ）

i2c の単独参照をレポータにしたいときは、send ハンドラではなく、ローカル変数参照（lvar）に対応するハンドラで扱う方が安全です。

例：converter.registerOnLvar?.('i2c', params => converter._createBlock('microcom_i2c','value'))
これなら「代入がある・ない」に関わらず、lvar のときにレポータ化できます（実装に応じた API 名に合わせてください）。


i2c.write(...) は「上位の send」ハンドラでレシーバが i2c（lvar またはレポータ）かどうかを許容的に判定してブロック化する。

すでにご提示した「受け側が lvar でも microcom_i2c でも OK」な判定なら、親ノード不要で両立可能。


dps310 = DPS310.new(i2c) は vasgn の右辺を検査してステートメント化（今の実装方針で合っています）。

引数が i2c（lvar／レポータ）いずれも通るよう緩めに判定。




SmT の逆変換ガイドは「どの粒度のノード（send/vasgn/…）にハンドラを当てるか」を前提にしています。ローカル変数は send ではないので、単独 i2c を send ハンドラで取ろうとすると、今回のように 代入の有無で挙動が変わることになります。 [[freelance....erse.co.jp]](https://freelance.indieverse.co.jp/media/programming/ruby/ruby-regular-expression)


まとめ

理由：i2c = ... の 代入が同スコープに存在すると、後続の i2c は lvar としてパースされ、registerOnSend("self","i2c",...) は
発火しません。そのため初期化とセットで変換すると「i2c の send ハンドラが呼ばれない」挙動になります。
解決指針：i2c の単独参照は lvar 用のハンドラで、i2c.write(...) は **上位の send**でレシーバを lvar/レポータ両方許容して処理、dps310 = DPS310.new(i2c) は vasgn で処理、という分業にすると 常に安定します。

この現象そのものは Ruby の名前解決と AST 生成の自然な結果で、SmT の逆変換ガイド（registerCallMethod/createBlock など、
ノード種別に応じたハンドラ設計）とも整合しています。

必要なら、registerOnLvar（あるいは変数参照用 API）に合わせた最小パッチ例をお作りします。いま使っている converter の 
ローカル変数参照ハンドラの API 名（存在すれば）を教えていただけますか？それに合わせて i2c レポータの実装を移して、
write/DPS310.new と完全両立させます。
```