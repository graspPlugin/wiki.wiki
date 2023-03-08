# はじめに
実験室のロボットシステムをChoreonoid上から動かせるようにするためのソフトウェア及びハードウェアのセットアップを行います．

基本的に端末（ターミナル）での作業となるのでLinuxに慣れ親しむことをおすすめします．

端末への入力は基本的に下に示すような矩形で囲んだ部分です．
```sh
pwd
```

# 目次
+ [環境](#anchor1)
+ [Choreonoidのインストール](#anchor2)
+ [GraspPluginのインストール](#anchor3)
+ [Dynamixelのセットアップ](#anchor4)

# <a name = "anchor1">環境</a>
|-|version|
|:---:|:---:|
| Ubuntu | 20.04 |
|Choreonoid|1.7.0|

# <a name = "anchor2">Choreonoidのインストール</a>
参照サイト[Choreonoid Install](https://choreonoid.org/ja/manuals/1.7/install/install.html)  

### ソースコードのビルド
[Choreonoidのホームページ](https://choreonoid.org/ja/downloads.html)からソースコードをダウンロードしビルドを行う．
ホームディレクトリへ移動
```sh
cd
```
バージョン1.7.0のZIPファイルをダウンロード
```sh
wget https://choreonoid.org/_downloads/82c0099aa3492a273519e1906ea56e54/choreonoid-1.7.0.zip
```
ZIPファイルの解凍
```sh
unzip choreonoid-1.7.0.zip
```
開発ツールと依存ソフトウェアのインストール
```sh
cd ~/choreonoid-1.7.0/
misc/script/install-requisites-ubuntu-18.04.sh
```
choreonoid本体のビルド（インストール）
```sh
cmake .
make
sudo make install
```

### 動作確認（起動）
インストールで生成したchoreonoidの実行ファイルは`~/choreonoid-1.7.0/bin`に配置される．

それを実行し起動確認を行う．
```sh
cd ~/choreonoid-1.7.0
bin/choreonoid
```

### bin/choreonoidへのシンボリックリンク作成
現状のままだと，カレントディレクトリによってchoreonoidを起動するためのコマンドを適宜変えないといけない．

そこで単に
```sh
choreonoid
```
と打ち込んでchoreonoidを使用するためにシンボリックリンクを作成する．

既存のシンボリックリンクが存在するかを確認
```sh
which choreonoid
# /usr/local/bin/choreonoid
```
存在すれば一旦削除
```sh
sudo rm /usr/local/bin/choreonoid
```
先ほどビルドしたchoreonoidへのシンボリックリンクを作成
```sh
sudo ln -s /home/robotlab/choreonoid-1.7.0/bin/choreonoid /usr/local/bin/choreonoid
```
作成したリンクの確認
```sh
readlink /usr/local/bin/choreonoid
# /home/robotlab/choreonoid-1.7.0/bin/choreonoid
```