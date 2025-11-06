## スプライトの入れ替え

デフォルトのステージ (master, slave) の作成．master と slave の 2 つの作業領域を用意する．デフォルトで用意する変数名は "var1" とする．

+ smt-gui/src/lib/default-project/index.js (図の登録)
+ smt-gui/src/lib/default-project/project-data.js

## 右カラムの縮小 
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