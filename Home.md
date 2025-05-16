Welcome to the smt-gui and smt-vm wiki!

SmT は smalruby をベースとしたマイコン向けのビジュアルプログラミングツールです． 

# SmT の使い方

* 「かにロボ 1」ブロックを使ったプログラム例は [[こちら|SmT-user-kanirobo1]]．
* 「かにロボ 2」ブロックを使ったプログラム例は [[こちら|SmT-user-kanirobo2]]．
* Ruby を使ったプログラム作成方法は [[こちら|https://github.com/gfd-dennou-club/mrubyc-esp32/wiki/Sample_kanirobo]]．

## 「かにロボ 1」ブロック
![image](https://github.com/user-attachments/assets/267e6fbf-b823-4756-a36b-4fffc0aa1d4d)

### レクチャー動画付きのサンプル

* 練習 1-1: [[モーターを動かす(左右のモータを交互に動かす)|Sample_Motor]]
* 練習 1-2: [[モーターを動かす(その場で回転)|Sample_Motor2]]
* 練習 2: [[サーボモータを動かす|Sample_Servo]]
* 練習 3: [[ライトセンサの値の確認|Sample_LightSensor]]
* 実践: [[ライントレース (片道)|Sample_LineTrace1]]

### サンプルブロック

* [[金星エリアまでライントレース|Sample_LineTrace2]]
* [[金星に到着したら 2 秒進んでプローブをリリース|Sample_probe]]
* [[金星エリアで直ちに回転 (カラーセンサで判断)|Sample_Rotate1]] 
* [[金星エリアで直ちに回転して戻る (回転秒数指定)|Sample_Rotate2]] 
* [[金星エリアの縁に沿って進む (時計回り)|Sample_LineTrace3]] 
* [[金星エリアの縁に沿って進み (反時計回り)，コースに戻る|Sample_LineTrace4]] 
* [[金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む (反時計回り)|Sample_LineTrace5]] 
* [[金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む (時計回り)|Sample_LineTrace6]] 

## 「かにロボ 2」ブロック
![image](https://github.com/user-attachments/assets/03fbe863-4f8c-4d1b-ac66-91408aedb1be)

* 練習 1: [[モーターを動かす|Sample2_Motor]]
* 練習 2: [[サーボモータを動かす|Sample2_Servo]]
* [[ライントレースの例|Sample2_LineTrace1]]

## 汎用ブロック

* [[ライントレースの例|Sample3_LineTrace1]]

## Ruby を直接書く

* [[モーター，サーボ，ライトセンサの利用法|https://github.com/gfd-dennou-club/mrubyc-esp32/wiki/Sample_kanirobo]]

# SmT の開発

SmT の開発者向け資料は [[こちら|SmT-developer]]．

# 補足
## ライトセンサー、サーボモータのポート番号
ブロック中で指定するライトセンサー、サーボモータの番号は以下の写真を参考にしてください
![スクリーンショット 2025-05-13 002202](https://github.com/user-attachments/assets/387e12cd-0da0-449d-b52d-1b75449e81eb)


