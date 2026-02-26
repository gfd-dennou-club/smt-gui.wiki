## スプライトの入れ替え

デフォルトのステージ (master, slave) の作成．master と slave の 2 つの作業領域を用意する．デフォルトで用意する変数名は "var1" とする．

+ smt-gui/src/lib/default-project/index.js (図の登録 ← 不要かも)
+ smt-gui/src/lib/default-project/project-data.js

## 右カラムの縮小 
+ smt-gui/src/reducers/stage-size.js (初期値は reducers 以下にあるようだ)

```
const initialState = {
//    stageSize: STAGE_DISPLAY_SIZES.large
    stageSize: STAGE_DISPLAY_SIZES.small
};
```