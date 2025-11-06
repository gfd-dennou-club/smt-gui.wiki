# ブロックの整理

## 使わない拡張機能を削除

+ scratch-vm/src/extension-support/extension-manager.js
+ smt-gui/src/lib/libraries/extensions/index.jsx
+ smt-gui/src/lib/ruby-generator/index.js

## 使わないカテゴリ・ブロックの削除

+ smt-gui/src/lib/make-toolbox-xml.js
  + motion, looks, sound, event, sensing, color
  + operators の中の random

## 使わない ruby-generator の削除
+ smt-gui/src/lib/ruby-generator/index.js

## 使わない code-generator の削除
+ smt-gui/src/lib/ruby-to-blocks-converter/index.js

# 右カラムの縮小 
+ components/gui/gui.jsx (以下の方法だと，上部のステージの拡大・縮小のアイコンは効かなくなる)
```
@@ -160,8 +160,9 @@ const GUIComponent = props => {
     }

     return (<MediaQuery minWidth={layout.fullSizeMinWidth}>{isFullSize => {
-        const stageSize = resolveStageSize(stageSizeMode, isFullSize);
-
+        //const stageSize = resolveStageSize(stageSizeMode, isFullSize);
+       const stageSize = STAGE_SIZE_MODES.small
+
         return isPlayerOnly ? (
             <StageWrapper
                 isFullScreen={isFullScreen}
```