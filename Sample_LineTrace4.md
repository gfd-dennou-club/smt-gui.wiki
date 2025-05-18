# 金星エリアの縁に沿って中心から外側へ向かい，コースに戻る

## 考え方

エリアの外側にあるライトセンサ 1 台でライントレースする．

* 外側のセンサーが「黒」⇒ 外側のモーターを前進・内側のモーターを止める ⇒ ロボは内側へ向かう
  * 反時計回りの場合，右のセンサーが「黒」⇒ 右のモーターを前進・左のモーターを止める ⇒ ロボは左側 (=内側) へ向かう

* 外側のセンサーが「白」⇒ 外側のモーターを止める・内側のモーターを前進 ⇒ ロボは外側へ向かう
  * 反時計回りの場合，右のセンサーが「白」⇒ 右のモーターを止める・左のモーターを前進 ⇒ ロボは右側 (=外側) へ向かう


![image](https://github.com/user-attachments/assets/34508265-733f-45ce-916d-258348e95cad)


## プログラムの骨格

![image](https://github.com/user-attachments/assets/2d08487c-cd22-440e-8e88-eb3694df18a2)

## 動画

https://github.com/user-attachments/assets/664b8270-207d-48d4-a691-74a8c9f2ce9b

<!--
## 赤いライトセンサー（松江高専作成）の場合
![image](https://github.com/user-attachments/assets/6bac70cf-dcc1-4e8f-a8f9-9a2c32a328fd)

## 青いライトセンサー（Grove社赤外線反射センサー）の場合
![image](https://github.com/user-attachments/assets/6bedc402-71f0-49a8-bfa5-a1f74ef15cac)
-->