# ライトセンサーの値を確認しよう

この例では，右側のセンサーを 3 に，左側のセンサーを 4 にしています．
値の確認は「書き込みツール」から行います．

![image](https://github.com/user-attachments/assets/3678ac07-ad44-492d-be73-8075eaba0f1d)

## レクチャー動画

<!--[![image](https://github.com/user-attachments/assets/4cf18cda-d77f-4f49-9067-61cdcacd3c2c)](https://www.youtube.com/watch?v=CZPXYb332XE)-->
[![image](https://github.com/user-attachments/assets/4cf18cda-d77f-4f49-9067-61cdcacd3c2c)](https://drive.google.com/file/d/1JkKNUmr4hqUthqLAPcaFOQBTbH6KgfBL/view?usp=drive_link)

## ライトセンサーの仕様
ライトセンサーによって、取得できる値が異なります
### 赤いライトセンサー（松江高専作成）の場合
* 黒：`0`付近の値
* 白：おおよそ`200`より大きい値（個体差あり）

### 青いライトセンサー（Grove社赤外線反射センサー）の場合

* 黒：`0 より大きい値` (センサーの値 > 0)
* 白：`0` (センサーの値 = 0)

このライトセンサーは白を検知した時にLEDが点灯します

![lightsensor](https://github.com/user-attachments/assets/d064c8a7-b103-422c-a92a-1a7c1ee97286)

ライトセンサーの感度が悪い場合は、ライトセンサー側で調節が可能です
図の赤丸で示すネジをドライバーで緩めたり締めたりすることで調整してください．
白に近づけたら LED が点灯し，黒に近づけたら LED が消灯するようにしてください．

![画像1](https://github.com/user-attachments/assets/d51199a5-abf5-4069-9bba-ed7fc89a2c45)
