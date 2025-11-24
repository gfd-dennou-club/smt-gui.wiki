# ブロックから Ruby への変換

## 定義ファイルの作成

smt-gui/src/lib/ruby-generator/ 以下に定義ファイルを作成する．
今回は sample.js という名前とした

scratch-vm/src/extensions/sample/index.js 内の opcode で指定した文字列を使っている．
opcode: command0 → sample_command0 のように，クラス名に opcode を接続したような名前を用いる．

sample.js
```JavaScript
/**
 * Define Ruby code generator for Sample Blocks
 * @param {RubyGenerator} Generator The RubyGenerator
 * @return {RubyGenerator} same as param.
 */
export default function (Generator) {

    Generator.kanirobo_motor_init = function (block) {
        return (
            `motor1 = GPIO.new(25, GPIO::OUT)\n` +
            `motor2 = GPIO.new(32, GPIO::OUT)\n` +
            `motor1_pwm = PWM.new(26, timer:0, channel:0)\n` +
            `motor2_pwm = PWM.new(33, timer:0, channel:1)\n`
        );
    };

    Generator.kanirobo_motor = function (block) {
        Generator.prepares_[`motor`] = Generator.kanirobo_motor_init(null);
        const id  = Generator.getFieldValue(block, 'ID',  Generator.ORDER_NONE) || null;
        const dir = Generator.getFieldValue(block, 'DIR', Generator.ORDER_NONE) || null;
        const pwr = Generator.getFieldValue(block, 'PWR', Generator.ORDER_NONE) || null;
        return (
            `motor${id}.write(${dir})\n` +
            `motor${id}_pwm.duty( ( 100 - 2 * ${pwr} ) * ${dir} + ${pwr} ) \n`
        );
    };
}
```
+ メニューから値を取る場合 -> Generator.getFieldValue 
+ キーボード入力した値を用いる場合 -> Generator.valueToCode


## インデックスファイルの修正

smt-gui/src/lib/ruby-generator/index.js
```
//略
import SampleBlocks from "./sample.js";

//略
SampleBlocks(RubyGenerator);
```