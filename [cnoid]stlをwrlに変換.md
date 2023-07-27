# コマンド一覧
## フォルダ移行
```sh
cd ~/choreonoid-1.7.0/bin/
```
## 実行ファイルの存在確認
```sh
ls
```
実行ファイル(stl2vrml)が存在すれば、実行コマンドでstlファイルをwrlファイルに変換できる。  
実行ファイル(stl2vrml)が存在しない場合、以下を実行して実行ファイルを生成する。  
```sh
cd ~/choreonoid-1.7.0/
```
```sh
ccmake .
```
BUILD_GEOMETRY_EXEをOFFからONに  
cキー→eキー→gキー
```sh
cmake .
```
```sh
make -j16
```
実行ファイルを生成できたか確認。
```sh
cd ~/choreonoid-1.7.0/bin/
```
```sh
ls
```
stl2vrmlが存在することを確認。

## 実行コマンド　stlファイル wrlファイル　スケール
通常、そのままのスケールで変換するとchoreonoid上ではサイズが大きくなってしまう。  
そのため、変換する際にはスケールを0.001倍する。  
```sh
./stl2vrml sample.stl sample.wrl 0.001
```

# 出力ファイル
sample.wrl samplehrp.wrl 

### ※choreonoidに入れるのはhrp.wrlの方


