# 「かにロボ 1」ブロック
![image](https://github.com/user-attachments/assets/267e6fbf-b823-4756-a36b-4fffc0aa1d4d)

## プログラミングツール

* https://ceres.epi.it.matsue-ct.ac.jp/smt/

## 講習会配布資料
* [KANIROBOプログラミングガイド2025_20250718_matsue.pdf](https://github.com/user-attachments/files/21310823/KANIROBO.2025_20250718_matsue.pdf)

## レクチャー動画付きのサンプル

* 練習 1-1: [[モーターを動かす(左右のモータを交互に動かす)|Sample_Motor]]
* 練習 1-2: [[モーターを動かす(その場で回転)|Sample_Motor2]]
* 練習 2: [[サーボモータを動かす|Sample_Servo]]
* 練習 3: [[ライトセンサの値の確認|Sample_LightSensor]]
* 練習 3': [[ライトセンサの調整方法|Sample_LightSensor2]]
* 実践: [[ライントレース (片道)|Sample_LineTrace1]]

## サンプルブロック

* [[金星エリアまでライントレース|Sample_LineTrace2]]
* [[金星に到着したらロボットを止めてプローブをリリース|Sample_probe]]
* [[金星に到着したら，その場で回転して，地球の方向を向けてロボットを止める|Sample_Rotate1]] 
* [[金星エリアの縁に沿って外側から中心へ向かう (進む距離は繰り返しの数で制御)|Sample_LineTrace3]] 
* [[金星エリアの縁に沿って中心から外側へ向かい，コースに戻る|Sample_LineTrace4]] 
* [[金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む|Sample_LineTrace7]] 

## 補足
### ライトセンサー、サーボモータのポート番号
ブロック中で指定するライトセンサー、サーボモータの番号は以下の写真を参考にしてください
![スクリーンショット 2025-05-13 002202](https://github.com/user-attachments/assets/387e12cd-0da0-449d-b52d-1b75449e81eb)


<!--

# 「かにロボ 1」ブロック
![image](https://github.com/user-attachments/assets/267e6fbf-b823-4756-a36b-4fffc0aa1d4d)

## レクチャー動画付きのサンプル

* 練習 1-1: [[モーターを動かす(左右のモータを交互に動かす)|Sample_Motor]]
* 練習 1-2: [[モーターを動かす(その場で回転)|Sample_Motor2]]
* 練習 2: [[サーボモータを動かす|Sample_Servo]]
* 練習 3: [[ライトセンサの値の確認|Sample_LightSensor]]
* 実践: [[ライントレース (片道)|Sample_LineTrace1]]

## 動作例

### 金星エリアまでライントレース (片道)
左右のセンサーが同時に「白」になるまで以下の動作を繰り返す．
* 右(左)センサーが「黒」の場合，右(左)のモーターを動かす
* 右(左)センサーが「白」の場合，右(左)のモーターを止める

https://github.com/user-attachments/assets/b15ce49a-2d2b-4e9b-98e8-d648fb137f4c

### 金星に到着したら 2 秒進んでプローブをリリース
プログラムの最初にサーボモーターの角度をゼロにしておく．サーボモーターの角度を 90 度にしたあと，1 秒くらいおいてサーボモーターの角度をゼロに戻しておく．

https://github.com/user-attachments/assets/2f8bb372-76fb-4f89-8714-27f1744e3b77

### 金星エリアで直ちに反転
反転させる場合は，片方のモーターを前進，もう片方のモーターを後退，にする．

* 右回転で，センサーを使うケース
  * 右センサーが白，左センサーが黒を感知するまで，「右のモーターを後ろ・左のモーターを前に動かす」を繰り返す

https://github.com/user-attachments/assets/29e79b68-cae1-4953-863d-513e28c0b382

* 右回転で，秒数で制御するケース
  * 右センサーが白，左センサーが黒を感知するまで，「右のモーターを後ろ・左のモーターを前に動かす」を繰り返す

### 金星エリアで直ちに回転して戻る (回転秒数指定)
金星エリアで直ちに回転して戻る (回転秒数指定)

https://github.com/user-attachments/assets/bb28af09-f067-41e1-9f23-8403cadef65e


### 金星エリアの縁に沿って進む (時計回り)
エリアの外側にあるライトセンサ 1 台でライントレースする．この例ではロボットを進める距離を繰り返しの回数で制御している．

https://github.com/user-attachments/assets/ad682157-5ad7-4b30-bb7f-1914d74816cd



### 金星エリアの縁に沿って進み (反時計回り)，コースに戻る
エリアの外側にあるライトセンサ 1 台でライントレースする．

https://github.com/user-attachments/assets/664b8270-207d-48d4-a691-74a8c9f2ce9b



### 金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む (反時計回り)
金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む (反時計回り)

https://github.com/user-attachments/assets/bd72d571-41d2-4e44-bcd5-1c5f79872c4e


### 金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む (時計回り)
金星エリアを直進しエリアの縁で展開しエリアの縁に沿って進む (時計回り)

https://github.com/user-attachments/assets/a46f5d63-ad63-4e40-b23f-450eab4dfac5


## 補足
### ライトセンサー、サーボモータのポート番号
ブロック中で指定するライトセンサー、サーボモータの番号は以下の写真を参考にしてください
![スクリーンショット 2025-05-13 002202](https://github.com/user-attachments/assets/387e12cd-0da0-449d-b52d-1b75449e81eb)


# 「かにロボ 1」ブロック
![image](https://github.com/user-attachments/assets/267e6fbf-b823-4756-a36b-4fffc0aa1d4d)

## レクチャー動画付きのサンプル

* 練習 1-1: [[モーターを動かす(左右のモータを交互に動かす)|Sample_Motor]]
* 練習 1-2: [[モーターを動かす(その場で回転)|Sample_Motor2]]
* 練習 2: [[サーボモータを動かす|Sample_Servo]]
* 練習 3: [[ライトセンサの値の確認|Sample_LightSensor]]
* 実践: [[ライントレース (片道)|Sample_LineTrace1]]

## サンプルブロック

* [[金星エリアまでライントレース|Sample_LineTrace2]]
* [[金星に到着したらロボットを止めてプローブをリリース|Sample_probe]]
* [[金星に到着したら，その場で回転して，地球の方向を向けてロボットを止める|Sample_Rotate1]] 
* [[金星エリアの縁に沿って進む (時計回り)|Sample_LineTrace3]] 
* [[金星エリアの縁に沿って進み (反時計回り)，コースに戻る|Sample_LineTrace4]] 
* [[金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む (反時計回り)|Sample_LineTrace5]] 
* [[金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む (時計回り)|Sample_LineTrace6]] 

## 補足
### ライトセンサー、サーボモータのポート番号
ブロック中で指定するライトセンサー、サーボモータの番号は以下の写真を参考にしてください
![スクリーンショット 2025-05-13 002202](https://github.com/user-attachments/assets/387e12cd-0da0-449d-b52d-1b75449e81eb)


-->
