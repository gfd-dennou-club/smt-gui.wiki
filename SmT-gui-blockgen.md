注：まだ覚書段階で間違いを含んでいる可能性が高いです．ご注意ください．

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


