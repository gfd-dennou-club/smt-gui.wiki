# 金星に到着したら，その場で回転して，地球の方向を向けてロボットを止める

## 考え方

回転するのは，片方のモーターを前進，もう片方のモーターを後退，にします．

地球の方向に向かせるやり方は主に 2 通り．

* 回転の秒数を与える．走らせてみて，何秒待てば地球の方向を向くか，試行錯誤で決める．
* センサーを使う．回転した結果として「センサーの片方が白・もう片方が黒」という状態を判断する (注: この方法が使えるかは，金星エリアのどこで回転をしたかに依ります．回転したときに「黒」が無いとダメです)．

![image](https://github.com/user-attachments/assets/dc4e21d9-6e17-4d71-b194-ddcb546aaab0)


## プログラムの骨格 (右回転の例)

以下は右回転の例です．左回転の場合は前進・後退するモーターを左右逆にしてください．

![image](https://github.com/user-attachments/assets/23962909-5710-4ef9-8fab-8ff00059d5ed)

![image](https://github.com/user-attachments/assets/95564ec1-6218-4dc3-82b3-9d4f53bb67b3)


## 動画

右回転の場合．

https://github.com/user-attachments/assets/29e79b68-cae1-4953-863d-513e28c0b382

金星エリアに到着してすぐに地球に戻るといったプログラムも書けます (左回転，回転の秒数を指定した場合)

https://github.com/user-attachments/assets/bb28af09-f067-41e1-9f23-8403cadef65e


<!--
![image](https://github.com/user-attachments/assets/e6744151-952b-42bf-a52a-6bd0bb84d881)
-->
