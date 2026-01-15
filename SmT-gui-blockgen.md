注：まだ覚書段階で間違いを含んでいる可能性が高いです．ご注意ください．

# 定義など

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



## インスタンスを作る場合は，...

インスタンスを作る場合は pwm = PWM.new(...) のような代入式が最初に作成される．これは以下の手順で作成する．

+ Rubyコードを解析し、右辺はとりあえず createRubyExpressionBlock で「生のRubyブロック」にしておく．
+ registerOnSend や registerOnVasgn が呼ばれ，その「生のRubyブロック」の中身が解析される
+ changeRubyExpressionBlock や changeBlock を使って生コードブロック RubyExpressionBlock をカラフルな「画面表示のブロック」に作り替える

# プログラムの構造

## プログラムの骨格

```JavaScript
// pwm5.duty(30) が見つかると実行される
onSend: function (receiver, name, args, rubyBlockArgs, rubyBlock, node) {

    // 1. receiver（pwm5ブロック）のフィールドにある "VALUE"（変数名）を確認
    const receiverName = receiver.fields.VALUE.value; // "pwm5" が取れる

    // 2. name（メソッド名）を確認
    if (name === "duty") { // "duty" なのでマッチ！

        // 3. args[0]（引数）を確認
        // args[0].value で 30 が取れる

        // 4. receiver（pwm5ブロック）を、microcom_pwm_duty ブロックに変身させる！
        const block = this._changeBlock(receiver, "microcom_pwm_duty", "statement");

        // 5. 変身したブロックの隙間に、ピン番号や数値を埋め込む
        this._addNumberInput(block, "PIN", "math_integer", pin, 10);
        this._addNumberInput(block, "DUTY","math_number", args[0], 10);

        return block;
    }
}
```



## インスタンスを作らない場合 (1)

以下のようにインスタンスを作らないで利用するクラスについては，クラス名 HTTP が self.::HTTP というメソッド呼び出し (AST の send ノード) と解釈される．RubyExpression というカテゴリに分類される．

```ruby
HTTP.get( "https://hogehoge.org")
```

そのため，self.::HTTP と ::HTTP.get の 2 つを登録する必要がある．クラス (というか大文字で始まる文字列) は先頭に :: を付ける必要がある．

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

クラス名を付けない以下のような場合，puts メソッドは self.puts というメソッド呼び出し (AST の send ノード) と解釈される．RubyExpression というカテゴリに分類される．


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

これも RubyExpression というカテゴリに分類される．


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

この場合は，wlan は self.::WLAN というメソッド呼び出し (AST の send ノード) と解釈されるのではなく，
ローカル変数 (AST の lvar ノード) と解釈される．これは RubyExpression ではなく，RubyArgument というカテゴリに分類される．


この場合は，前述の「インスタンスを作らない場合」で用いた registerOnSend メソッドでは発火しない．

そのため，onSend: という汎用フックの中で switch 文を書くのが良い．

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

        const receiverName = receiver.fields.VALUE.value; // RubyArgument が前提
        if (!receiverName) return null;

        const match = receiverName.match(/^wlan$/);
        if (!match) return null;
	
        switch (name) {
	    
            // wlan.connect
            case "connect": {
                if (args.length != 2) return null; 
                if (!this._isStringOrBlock(args[0])) return null;
                if (!this._isStringOrBlock(args[1])) return null;
		
                const block = this._changeBlock(
                      receiver, "peripherals_wifi_connect", "statement"
                );
                this._addTextInput(block, "SSID", args[0], "test");
                this._addTextInput(block, "PASS", args[1], "test");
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


