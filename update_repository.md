## バックアップ

現状のリポジトリに対して新しいブランチを作る．

```
$ git checkout -b smt-r2.x.x
```

## リポジトリの移動

```
$ git checkout main
```

## アップストリームの設定
```
$ git remote add upstream https://github.com/smalruby/smalruby3-gui

$ git remote -v
origin  https://github.com/gfd-dennou-club/smt-gui.git (fetch)
origin  https://github.com/gfd-dennou-club/smt-gui.git (push)
upstream        https://github.com/smalruby/smalruby3-gui (fetch)
upstream        https://github.com/smalruby/smalruby3-gui (push)
```

## 本家の最新情報を取り込む
```
$ git fetch upstream

$ git merge upstream/develop
Auto-merging src/components/menu-bar/menu-bar.jsx
CONFLICT (content): Merge conflict in src/components/menu-bar/menu-bar.jsx
Auto-merging src/containers/ruby-tab.jsx
CONFLICT (content): Merge conflict in src/containers/ruby-tab.jsx
Auto-merging src/containers/ruby-tab/snippets-completer.js
Auto-merging src/lib/libraries/extensions/index.jsx
CONFLICT (content): Merge conflict in src/lib/libraries/extensions/index.jsx
Auto-merging src/lib/ruby-generator/index.js
Auto-merging src/locales/ja-Hira.js
Auto-merging src/locales/ja.js
Automatic merge failed; fix conflicts and then commit the result.
```

コンフリクトが発生するので，当該ファイルを手動で訂正する．修正した後にコミットする．
```
$ git add .
$ git commit -m "Merge upstream changes and resolved conflicts"
$ git push origin main
```