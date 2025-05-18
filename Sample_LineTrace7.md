# 金星エリアを直進し，エリアの縁で展開し，エリアの縁に沿って進む

## 考え方

* まず，ロボットを金星エリアの縁まで前進させる．縁に到着すると両方のセンサーが「黒」になるはず．
* 次に，ロボットを回転させる．外側になるセンサーが「黒」，内側になるセンサーが「白」になるまで回転させればよい．
* あとは [[例1|Sample_LineTrace3]]， [[例2|Sample_LineTrace4]] のように，片方のセンサーだけ用いたライントレースを行えばよい

## プログラムの骨格

![image](https://github.com/user-attachments/assets/1b3013f5-c5b0-42c1-bb18-ca94d0d7e4b1)

## 動画

https://github.com/user-attachments/assets/a46f5d63-ad63-4e40-b23f-450eab4dfac5

https://github.com/user-attachments/assets/bd72d571-41d2-4e44-bcd5-1c5f79872c4e

