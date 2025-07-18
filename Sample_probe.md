# 金星に到着したらロボットを止めてプローブをリリース

## 考え方

サーボモーターの角度を変えるブロックをつなげないこと，プログラムの最初にサーボモーターの角度を 0 度にしておくこと，の 2 つがポイント．

以下のプログラム例では，サーボモーターの角度を 90 度に変えてから元の角度 0 度に戻すまでに 1 秒間の待ち時間を入れている．待ち時間を入れない場合には，一瞬で角度を 0 度 → 90 度 → 0 度に変えようとするので，実際的にはサーボモーターは動きません．

## プログラムの骨格
<img width="900" alt="image" src="https://github.com/user-attachments/assets/10ae875c-c7a2-4540-b127-bdd09c31ffa3" />

### 注意事項
![image](https://github.com/user-attachments/assets/21fcabdf-0174-4383-81bd-d591baf610ef)

### サンプルプログラム
<img width="900" alt="image" src="https://github.com/user-attachments/assets/7325ee08-3881-4013-b116-ede1cae61909" />

## 動作例

https://github.com/user-attachments/assets/2f8bb372-76fb-4f89-8714-27f1744e3b77

<!--
## 赤いライトセンサー（松江高専作成）の場合
![image](https://github.com/user-attachments/assets/8a7da4fa-4e91-4336-9596-404b468469a9)
## 青いライトセンサー（Grove社赤外線反射センサー）の場合
![image](https://github.com/user-attachments/assets/585f0a22-d22c-4eca-8124-0b8f056c8b57)
-->