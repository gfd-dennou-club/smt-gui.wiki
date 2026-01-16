注：まだ覚書段階で間違いを含んでいる可能性が高いです．ご注意ください．

# 1. 言葉の説明など

## コード中で使われる変数

コード中には，receiver, args, node などが多々登場するが，それらは以下のような意味である．

引数名 | 意味 | pwm5.duty(30) での実体
-- | -- | --
receiver | レシーバー（誰が） | pwm5 という名前を持つ変数ブロック（オブジェクト）
name | メソッド名（何を） | 文字列の "duty"
args | 引数のリスト | [ 30 ] という数値ノードが入った JavaScript の配列
rubyBlockArgs | ブロック変数 | null （`do
rubyBlock | Ruby のブロック本体 | null （do ... end の中身がある場合に使用）
node | 生の解析データ | pwm5.duty(30) 全体を表す AST ノード（解析木）．Ruby パーサー（解析エンジン）が生成した生のデータ構造

## ブロックを作るのに使うメソッド

メソッド名 | 役割 | 主な利用シーン
-- | -- | --
createBlock | 特定の機能ブロックを新規作成する | 特定の構文（if文やループなど）を解析してブロック化するとき
changeBlock | 既にあるブロックを別の機能ブロックに差し替える | onSend などで、レシーバー（既にブロック化済み）を最終的な機能ブロックに変えたいとき
createRubyExpressionBlock | 生のRuby文字列を持つブロックを新規作成する | 対応するブロックがない場合や、変数名（gpio10 など）をそのまま残したいとき
changeRubyExpressionBlock | 既にある**「生のRuby式」を「機能ブロック」に変換**する | registerOnVasgn などで、右辺の文字列を解析して特定のブロックに昇格させるとき

+ .createBlock(opcode, node)
  + 性質: 真っさらな状態から、指定した opcode（ブロックの種類）のブロックを作成
  + 用途: RubyのAST（解析木）を辿っている途中で、「これは絶対にこのブロックだ」と確信した時に使う

+ .changeBlock(block, opcode, connectionType)
  + 性質: 第一引数に渡した「既存のブロックオブジェクト」を別の opcode のブロックに作り替える
  + 用途: onSend フックなどでよく使われる．例えば pwm5.duty(30) を処理する際，pwm5 自体は既に「変数ブロック」として存在している．この pwm5 ブロックを「デューティー比変更ブロック (pwm5.duty で一括りなブロック)」に変身させるイメージ
    + connectionType: "statement"（横に繋がる形）か "value"（丸みのある値の形）を指定します。

+ .createRubyExpressionBlock(expression, node)
  + 性質: 「Rubyのコードがそのまま書かれたグレーのブロック (ExpressionBlock)」を作る
  + 用途: 画面に表示されるブロックがまだ作られていない状態．
  + 意味: コンバーターに「とりあえずそのままRubyとして置いておけ」と指示する役割

+ .changeRubyExpressionBlock(rh, opcode, connectionType)
  + 性質: createRubyExpressionBlock で作られた「生のRubyが入ったブロック」を、正式な「機能ブロック（opcode）」にアップグレードする
  + 用途: 代入文 registerOnVasgn でよく使う．右辺（rh）が最初は単なる PWM.new(...) という Ruby コード (RubyExpressionBlock) として認識されていたのを，pwm = PWM.new(...) という代入式自体の専用ブロック (microcom_pwm_init という opcode のブロック) に作り替える

## createBlock と changeBlock の使い分け

pwm5.duty(30) のようなブロックは，最初に pwm5 というレシーバーがあって，それを pwm5.duty(30) に作り替えるので，changeBlock を使う．
hoge.ord のようなブロックは，hoge というレシーバーはそのままで，新しいブロックの穴に hoge というレシーバーを埋め込むことになるので，createBlock を使う．

パターン | レシーバーの運命 | 使うメソッド
-- | -- | --
変身 (Morphing) | レシーバー自体が、別の形のブロック（命令など）に変わる | changeBlock
包囲 (Wrapping) | レシーバーはそのままの形で、新しいブロックの「穴」の中に入る | createBlock
誕生 (Creation) | そもそも主語（self）がない、あるいは新しい独立したブロックを作る | createBlock


## レシーバーの中身

レシーバーの中身が何かによって，推奨される変換メソッドが異なる．最終的には console.log( receiver ); を実行して receiver の中身を確認するとよい．

パターン | Rubyの例 | レシーバーの正体（中身） | 名前取得の手段 | 推奨される変換メソッド
-- | -- | -- | -- | --
A. 変数 | pwm5.duty | 変数ブロック(Blocklyが管理する正式なブロック) | receiver.fields.VALUE.value | changeBlock
B. 式/定数 | HTTP.get | RubyExpressionBlock(とりあえず作った「生の文字」ブロック) | _getRubyExpression(receiver) | changeRubyExpressionBlock
C. 無し(self) | puts "..." | なし (null) | (判定不要) | createBlock


## インスタンスを作る場合は，...

インスタンスを作る場合は pwm = PWM.new(...) のような代入式が最初に作成される．これは以下の手順で作成する．

+ Rubyコードを解析し、右辺はとりあえず createRubyExpressionBlock で「生のRubyブロック」にしておく．
+ registerOnSend や registerOnVasgn が呼ばれ，その「生のRubyブロック」の中身が解析される
+ changeRubyExpressionBlock や changeBlock を使って生コードブロック RubyExpressionBlock をカラフルな「画面表示のブロック」に作り替える

## 大文字と小文字問題

大文字 (HTTP) と小文字 (http) に対して同様に rubyExpressionBlock で作成しても，レシーバーの中身が異なることに注意が必要である．
また，大文字 (HTTP) のブロックを作る場合には，プログラム中では ::HTTP というように，前にコロン 2 つ付けて書くことになる．

### 具体例

以下のようなコードを書く

```JavaScript
        // http
        converter.registerOnSend("self", "http", 0, (params) => {
            const { node } = params;

            return converter.createRubyExpressionBlock("::HTTP", node); //http, HTTP のどちらも createRubyExpressionBlock で仮のブロックを作成
        });

        converter.registerOnSend("http", "get", 1, (params) => {        //第3引数の 1 は，http.get('...') のカッコ内の引数の数を意味する．
            const { receiver, args } = params;
            console.log( receiver );                                    //ログ表示
            if (!converter._isStringOrBlock(args[0])) return null;      //引数の型の確認

            const block = converter.changeRubyExpressionBlock(receiver, "peripherals_http_get", "value"); // http.get は changeRubyExpressionBlock で変換可能
            converter._addTextInput(block, "URL", args[0], "test");     //ブロックの引数に与える文字列の指定
            return block;
        });

        // HTTP
        converter.registerOnSend("self", "::HTTP", 0, (params) => {
            const { node } = params;

            return converter.createRubyExpressionBlock("::HTTP", node); //http, HTTP のどちらも createRubyExpressionBlock で仮のブロックを作成
        });

        converter.registerOnSend("::HTTP", "get", 1, (params) => {
            const { receiver, args } = params;
            console.log( receiver );
            if (!converter._isStringOrBlock(args[0])) return null;

            const block = converter.changeRubyExpressionBlock(receiver, "peripherals_http_get", "value"); // http.get は changeRubyExpressionBlock で変換不可！！
            converter._addTextInput(block, "URL", args[0], "test");
            return block;
        });
```

これに対して，

```ruby
http.get('url')
HTTP.get('url')
```

の変換を実行すると，1 行目は変換できるが，2 行目は変換できない．
これは，::HTTP に対して作成したブロックは RubyExpressionBlock として解釈されていないためである．
console.log( receiver ) のログを見ると，2 行目は Primitive になっていることが分かる． 

<img width="830" height="422" alt="image" src="https://github.com/user-attachments/assets/38526fa9-e306-4a36-aacb-59f510792aba" />

対処としては，HTTP.get('url') をブロックに変換するためには，以下のように createBlock を使うしかない．

```JavaScript
        // HTTP.get
        converter.registerOnSend("::HTTP", "get", 1, (params) => {
            const { args } = params;
            if (!converter._isStringOrBlock(args[0])) return null;

          const block = converter.createBlock("peripherals_http_get", "value");
          converter._addTextInput(block, "URL", args[0], "test");
          return block;
      });
```

## registerOnSend と onSend: の使い分け

onSend: は汎用的で，基本的には何でもマッチさせることができる．一方で，registerOnSend はチェックが厳しく発火しないことがある．
具体的には，

```ruby
pwm5 = PWM.new( 5 )
``` 

のようにインスタンスを作る (代入文を実行) して作成したレポーター (pwm5) は registerOnSend では発火しない．
そのため，onSend: で書く必要がある．

上記のように代入文で作成したレポーターは，reciever の中身を見ると以下のようになっていて，opcode が ruby_expression (rubyExpression) ではなく
argument_reporter_string_number (rubyArgyment) になっている．このように opcode が argument_reporter_string_number になっていることが
registerOnSend で発火しない理由と思われるが，なぜ rubyArgyment が除外されているかについては良くわからない．

<img width="881" height="250" alt="image" src="https://github.com/user-attachments/assets/30a98201-fcd8-46fc-9dda-888cf6e5a3b5" />


## rubyExpression と rubyArgument 

**RubyExpressionは「コードの文字列そのもの」**であり，
**RubyArgumentは「コンバーターが扱いやすく加工したオブジェクト」**である．

特徴 | RubyExpression | RubyArgument
-- | -- | --
形式 | String (文字列) | Object (Primitive, ArrayNode等)
例 | "10 + 20" | 値が 30 であることを知っているオブジェクト
得意なこと | 正規表現でのパターンマッチ | 型の判定 (isNumber等) や要素の抽出
主なメソッド | match(), === | .value, .children, .get()

+  RubyExpression (式の文字列)
  + RubyExpressionは，その名の通り，Rubyの「式（Expression）」を単なる**テキスト（String）**として扱う状態
  + 正体: "::HTTP", "pwm5", "100 + 20" といった，Rubyのソースコードの断片
  + 用途: 文字列比較や正規表現でチェックする際に使用

+ RubyArgument (引数オブジェクト)
  + RubyArgumentは、Rubyのコードを解析した結果，**「コンバーターが操作できる形になったもの」**である．単純な文字列ではなく，型情報や値，あるいは子要素を持った構造体（クラスのインスタンス）
  + 正体: 数値、文字列、配列、あるいは別のブロックの「元」となるオブジェクト
  + 用途: 主に**「値の取り出し」や「ブロックへの埋め込み」**に使用

rubyExpression か rubyArgument かを判断するには，以下のような場合分けをする必要がある．
この例では，レシーバーからレシーバーの名前を取り出す操作をしている．

```JavaScript
            if (this._isRubyExpression(receiver)) {
                return this._getRubyExpression(receiver);
            } else if (this._isRubyArgument(receiver)) {
                return receiver.fields.VALUE.value;
```



# 2. プログラムの例


## インスタンスを作らない場合 (1)

以下のようにインスタンスを作らないで利用するクラスについては，クラス名 HTTP が self.::HTTP というメソッド呼び出し (AST の send ノード) と解釈される．

```ruby
HTTP.get( "https://hogehoge.org")
```

そのため，self.::HTTP と ::HTTP.get の 2 つを登録する必要がある．クラス (というか大文字で始まる文字列) は先頭に :: を付ける必要がある．先に述べたように，registerOnSend 内では，レシーバーが Primitive なので，changeRubyExpressionBlock ではなく createBlock を使っている．

```JavaScript
/**
 * Microcom converter
 */
const SmT_Network_Converter = {
    register: function (converter) {

        // HTTP
        converter.registerOnSend("self", "::HTTP", 0, (params) => {
            const { node } = params;

            return converter.createRubyExpressionBlock("::HTTP", node);
        });

        // HTTP.get
        converter.registerOnSend("::HTTP", "get", 1, (params) => {
            const { args } = params;
            if (!converter._isStringOrBlock(args[0])) return null;

            const block = converter.createBlock("peripherals_http_get", "value");
            converter._addTextInput(block, "URL", args[0], "test");
            return block;
        });
    },
};

export default SmT_Network_Converter;
```

## インスタンスを作らない場合 (2)

クラス名を付けない以下のような場合，puts メソッドは self.puts というメソッド呼び出し (AST の send ノード) と解釈される．

```ruby
puts( "hogehoge" )
```

そのため，self.puts を登録する必要がある．

```JavaScript
/**
 * converter for Utils
 */
const SmT_Utils_Converter = {
    register: function (converter) {

	// puts
        converter.registerOnSend("self", "puts", 1, (params) => {     //第3引数が，puts( ) 内の引数の数を示す
            const { args } = params;
            if (!converter._isNumberOrStringOrBlock(args[0])) return null;

            const block = converter.createBlock("microcom_puts", "statement");
            converter._addTextInput(block, "TEXT", args[0], "test");
            return block;
        });
    },
};

export default SmT_Utils_Converter;
```

## メソッドの登録

<img width="224" height="53" alt="image" src="https://github.com/user-attachments/assets/bc9e6eda-42ad-4b97-99c3-15d369f65a30" />
<img width="227" height="47" alt="image" src="https://github.com/user-attachments/assets/655a55ec-f1bd-464b-a721-3c74a5f7264e" />

.ord のようなメソッドを登録する場合は以下のように書く．
この場合は，.ord の前につく変数の型を指定する必要がある．
以下の例では，文字列・ブロック・変数を取ることができるようにしている．

メソッドについては，レポーターを作り替えるのではなく，レポーターを穴に入れる新たなブロックを作るイメージとなる．
そのため，changeBlock ではなく createBlock を使う．

```JavaScript
/**
 * converter for Utils
 */
const SmT_Utils_Converter = {
    register: function (converter) {
	// .ord
        converter.registerOnSend(['string', 'block', 'variable'], 'ord', 0, params => {
	    const {receiver} = params;

            const block = converter._createBlock('microcom_tools', 'value');
            converter._addTextInput(block, 'STR', receiver, 'A');
            converter.addField(block, "TOOL", 'ord');
            return block;
        });
    },
};
```

## インスタンスを作る場合

以下のようにインスタンスを作る場合には，作り方がちょっと面倒になる．

```ruby
wlan = WLAN.new()
wlan.connect("ssid", "passwd")
if wlan.connected?
  puts(".....")
end
```

1 節で述べたように，上記のように代入文で作成したレポーターは，reciever の中身を見ると opcode が ruby_expression (rubyExpression) ではなく
argument_reporter_string_number (rubyArgument) になっている．そのため，onSend: という汎用フックの中で switch 文を書くことになる．
rubyExpression ではないので，当然のことながら，ブロックの作り直しには changeRubyExpressionBlock ではなく changeBlock を使う．

```JavaScript
/**
 * Microcom converter
 */
const SmT_Network_Converter = {
    register: function (converter) {

        // WLAN.new
        converter.registerOnSend("::WLAN", "new", 0, (params) => {
            const { args, node } = params;

            const expression = `WLAN.new( )`;
            return converter.createRubyExpressionBlock(expression, node);
        });

        // wlan = WLAN.new
        converter.registerOnVasgn((scope, variable, rh) => {
	    const expression = converter.getRubyExpression(rh);
            if (!expression) return null;

            const match = expression.match(
                /^WLAN\.new\(\s*\)/
            );

            if (!match) return null;
            if (variable.name != "wlan") return null;

            const block = converter.changeRubyExpressionBlock(
                rh, "peripherals_wifi_init", "statement"
            );
            return block;
        });

/* ----------- この部分は wlan = WLAN.new で作成した wlan にはマッチしない -----------------
        // wlan
        converter.registerOnSend("self", "wlan", 0, (params) => {
            const { node } = params;
            return converter.createRubyExpressionBlock("wlan", node);
        });

        // wlan.connect
        converter.registerOnSend("wlan", "connect", 2, (params) => {
	    console.log("--- wlan.connect ---");
            const { args, receiver } = params;
            if (!converter._isStringOrBlock(args[0])) return null;
            if (!converter._isStringOrBlock(args[1])) return null;

            const block = converter._changeRubyExpressionBlock(
                receiver, "peripherals_wifi_connect", "statement"
            );	   
	    converter._addTextInput(block, "SSID", args[0], "test");
	    converter._addTextInput(block, "PASS", args[1], "test");
            return block;
        });
	
        // wlan.connected?
        converter.registerOnSend("wlan", "connected?", 0, (params) => {
            const { receiver } = params;

            const block = converter._changeRubyExpressionBlock(
                receiver, "peripherals_wifi_connected", "value_boolean"
            );
            return block;
       });
    },
--------------------------------------------------------------------------------*/

    onSend: function (receiver, name, args, rubyBlockArgs, rubyBlock, node) {

        const receiverName = receiver.fields.VALUE.value; // RubyArgument (argument_reporter_string_number) か否か
        if (!receiverName) return null;

        const match = receiverName.match(/^wlan$/);  //レシーバー名の正当性チェク
        if (!match) return null;

        switch (name) {
	    
            // wlan.connect
            case "connect": {
                if (args.length != 2) return null;                  //引数のチェック
                if (!this._isStringOrBlock(args[0])) return null;   //引数の型のチェック
                if (!this._isStringOrBlock(args[1])) return null;  //引数の型のチェック
		
                const block = this._changeBlock(
                      receiver, "peripherals_wifi_connect", "statement"    //ブロックの作成
                );
                this._addTextInput(block, "SSID", args[0], "test"); //ブロックの穴に埋める値を指定
                this._addTextInput(block, "PASS", args[1], "test"); //ブロックの穴に埋める値を指定
                return block;
                break;
            }

            // wlan.connected
            case "connected?": {
                if (args.length != 0) return null; 

                const block = this._changeBlock(
                     receiver, "peripherals_wifi_connected", "value_boolean"
                );
                return block;
                break;
	    }
	}
	return null;
    },
};

export default SmT_Network_Converter;
```

## 参考：onSend: で RubyExpression と RubyArgument (argument_reporter_string_number) の両方を扱う場合

SmT では行わないことにしたが，onSend: の中で場合分けすることもできる

```JavaScript

    onSend: function (receiver, name, args, rubyBlockArgs, rubyBlock, node) {
        const receiverName = (() => {
            if (this._isRubyExpression(receiver)) {
                return this._getRubyExpression(receiver);
            } else if (this._isRubyArgument(receiver)) {
                return receiver.fields.VALUE.value;
            } else {
                return null;
            }
        })();

        if (!receiverName) return null;

        switch (name) {
            // gpio.write i2c.write
            case "write": {
                const match = receiverName.match(/^(.+?)(\d*)$/);

                if (match[1] == "gpio" && args.length == 1) {
                    // gpio.write
                    const pin = Number(match[2]);

                    if (!this._isNumber(args[0])) return null;
                    if (args[0].value !== 0 && args[0].value !== 1) return null;

                    const block = (() => {
                        if (this._isRubyExpression(receiver)) {
                            return this._changeRubyExpressionBlock(
                                receiver,
                                "microcom_gpio_write",
                                "statement"
                            );
                        } else {
                            return this._changeBlock(
                                receiver,
                                "microcom_gpio_write",
                                "statement"
                            );
                        }
                    })();

                    this._addNumberInput(
                        block,
                        "VALUE",
                        "math_integer",
                        args[0],
                        0
                    );
                    this._addNumberInput(block, "PIN", "math_integer", pin, 10);

                    return block;

          ///---------以下略 -----------------
```


