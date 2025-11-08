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