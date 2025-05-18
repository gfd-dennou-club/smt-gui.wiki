# 金星エリアの縁に沿って進む (時計回り)

## 考え方

エリアの外側にあるライトセンサ 1 台でライントレースする．外側から中心へ向かう場合は，どこまで進めば良いかセンサーでは判断できないので，繰り返しの回数を指定する．何回にするかは試しに走らせてみて，試行錯誤する．

* 外側のセンサーが「黒」⇒ 外側のモーターを前進・内側のモーターを止める ⇒ ロボは内側へ向かう
  * 反時計回りの場合，右のセンサーが「黒」⇒ 右のモーターを前進・左のモーターを止める ⇒ ロボは左側 (=内側) へ向かう
* 外側のセンサーが「白」⇒ 外側のモーターを止める・内側のモーターを前進 ⇒ ロボは外側へ向かう
  * 反時計回りの場合，右のセンサーが「白」⇒ 右のモーターを止める・左のモーターを前進 ⇒ ロボは右側 (=外側) へ向かう

![image](https://github.com/user-attachments/assets/05d5b4fe-f3a2-4082-9f1a-80c4cf2a6ec2)


## プログラムの骨格

![image](https://github.com/user-attachments/assets/3c19d349-2c44-436d-86b5-8ec73162196f)


## 動画

https://github.com/user-attachments/assets/ad682157-5ad7-4b30-bb7f-1914d74816cd

<!--
## 赤いライトセンサー（松江高専作成）の場合
![image](https://github.com/user-attachments/assets/e36f4eb1-666b-46ad-bac7-9b22a151b754)
## 青いライトセンサー（Grove社赤外線反射センサー）の場合

![image](https://github.com/user-attachments/assets/1cfee389-6a0e-47cd-aaf3-b027d35275e5)
-->