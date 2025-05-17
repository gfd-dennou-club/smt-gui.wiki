# 金星に到着したらロボットを止めてプローブをリリース

## 考え方

サーボモーターの角度を変えた後に，待ち時間を入れることがポイント．

角度が変わるまでに時間がかかるので，サーボモーターの角度を変えるブロックをつなげないこと．必ず間に「XX 秒待つ」を挟まないとプローブのリリースに失敗します．

## プログラムの骨格

![image](https://github.com/user-attachments/assets/ffe4d83b-d2ee-41ab-8005-4bbb74ec3c33)

## 動作例

https://github.com/user-attachments/assets/2f8bb372-76fb-4f89-8714-27f1744e3b77
<!--
## 赤いライトセンサー（松江高専作成）の場合
![image](https://github.com/user-attachments/assets/8a7da4fa-4e91-4336-9596-404b468469a9)
## 青いライトセンサー（Grove社赤外線反射センサー）の場合
![image](https://github.com/user-attachments/assets/585f0a22-d22c-4eca-8124-0b8f056c8b57)
-->