# SmT セットアップ

smt-gui と smt-vm の 2 つを git clone して設定を行う．

smt-gui を npm install すると scrach-vm が自動的にインストールされるが，
自作の拡張機能込み済 scrach-vm に入れ替える必要があるため，npm link を行っ
ている．それを行うために，git clone する際に smt-vm を scratch-vm にリネームしている．

```shell
   $ mkdir SmT
   $ cd SmT

   $ git clone https://github.com/gfd-dennou-club/smt-gui.git
   $ git clone https://github.com/gfd-dennou-club/smt-vm.git scratch-vm

   $ cd ~/SmT/smt-gui
   $ npm install

   $ cd ~/SmT/scratch-vm
   $ npm install
   $ sudo npm link

   $ cd ../smt-gui
   $ npm link scratch-vm
```