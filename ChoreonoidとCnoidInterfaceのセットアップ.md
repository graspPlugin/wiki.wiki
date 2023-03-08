# はじめに
実験室のロボットシステムをChoreonoid上から動かせるようにするためのソフトウェア及びハードウェアのセットアップを行います．

基本的に端末（ターミナル）での作業となるのでLinuxに慣れ親しむことをおすすめします．

端末での操作は基本的に下に示す矩形で囲む部分です．
```sh
$ pwd
/home/robotlab
```

ここで`$`マークは端末上に表示されているもので（実際には`ユーザ名@PC名$ `のようなかんじ），
この例で端末に入力する文字列は`$`マーク以降の文字列`pwd`になります．

$マークのついていない行は基本的に入力に対する出力を表します．

# 目次
+ [環境・バージョン](#anchor1)
+ [前提ソフトウェアのインストール](#anchor1_5)
+ [Choreonoidのインストール](#anchor2)
+ [GraspPluginのインストール](#anchor3)
+ [Dynamixelのセットアップ](#anchor4)

# <a name = "anchor1">環境・バージョン</a>
OS: Ubuntu20.04  
Choreonoid: 1.7.0  

# <a name = "anchor1_5">前提ソフトウェアのインストール</a>
[このページ](https://github.com/graspPlugin/wiki/wiki/ROS2,-RCS_ROS2%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
を参考にROS2とRCS_ROS2をインストールする

# <a name = "anchor2">Choreonoidのインストール</a>
参照サイト[Choreonoid Install](https://choreonoid.org/ja/manuals/1.7/install/install.html)  

### ソースコードのビルド
[Choreonoidのホームページ](https://choreonoid.org/ja/downloads.html)からソースコードをダウンロードしビルドを行う．
```sh
# ホームディレクトリへ移動
$ cd
$ pwd
/home/robotlab
# バージョン1.7.0のZIPファイルをダウンロード
$ wget https://choreonoid.org/_downloads/82c0099aa3492a273519e1906ea56e54/choreonoid-1.7.0.zip
# ZIPファイルの解凍
$ unzip choreonoid-1.7.0.zip
# 開発ツールと依存ソフトウェアのインストール
$ cd ~/choreonoid-1.7.0/
$ misc/script/install-requisites-ubuntu-18.04.sh
# choreonoid本体のビルド（インストール）
$ cmake .
$ make
$ sudo make install
```

### 動作確認（起動）
インストールで生成したchoreonoidの実行ファイルは`/home/robotlab/choreonoid-1.7.0/bin`に配置される．

それを実行し起動確認を行う．
```sh
$ cd ~/choreonoid-1.7.0
$ bin/choreonoid
```

### bin/choreonoidへのシンボリックリンク作成
現状のままだと，カレントディレクトリによってchoreonoidを起動するためのコマンドを適宜変えないといけない．

そこで単に
```sh
$ choreonoid
```
と打ち込んでchoreonoidを使用するためにシンボリックリンクを作成する．
```sh
# 既存のシンボリックリンクが存在するかを確認
$ which choreonoid
/usr/local/bin/choreonoid
# 存在すれば一旦削除．なければ次のlnコマンドを実行
$ sudo rm /usr/local/bin/choreonoid
# ビルドしたchoreonoidへのシンボリックリンクを作成
$ sudo ln -s /home/robotlab/choreonoid-1.7.0/bin/choreonoid /usr/local/bin/choreonoid
# 作成したリンクの確認
$ readlink /usr/local/bin/choreonoid
/home/robotlab/choreonoid-1.7.0/bin/choreonoid
```

# <a name = "anchor3">GraspPluginのインストール</a>
### GraspPluginとは？
[GraspPlugin](https://www.jstage.jst.go.jp/article/jrsj/31/3/31_31_232/_pdf)とは辻先生と大阪大学の原田先生が開発したChoreonoidのプラグインです．
アームの先端にハンドが取り付けられた構成のロボットシステムに対して、把持計画、軌道計画、作業計画など、（逆運動学を含む）種々の計画問題を解くことが出来るものです．
本研究室ではこのGraspPluginを用いてGP7の軌道・把持動作を生成します．

### ソースコードのダウンロードと必須パッケージのインストール
この手順を行う前にあらかじめGitHubとSSH接続を確立しておく必要があります．[このページ](https://github.com/graspPlugin/wiki/wiki/GitHub%E3%81%A8%E3%81%AESSH%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A)を参考にあらかじめ接続しておきましょう．
```sh
$ cd ~/choreonoid-1.7.0/ext/
$ git clone git@github.com:graspPlugin/grasp-plugin.git graspPlugin
$ bash ./graspPlugin/Grasp/install-requisities-ubuntu.sh
```

### ブランチの切り替え
```sh
$ cd graspPlugin/
$ git checkout ubuntu-2004_premaster
```

### ccmakeによるビルド設定とビルド実行
一旦`choreonoid-1.7.0`ディレクトリに移動しccmake（GUIによるビルド設定ツール）を実行
```sh
$ cd ~/choreonoid-1.7.0/
$ ccmake .
```
`c`->`e`->`c`->`e`->`g`の順にキーに押す．

GraspPluginを含めた状態でchoreonoidをビルドする．
```sh
$ make
```

### CnoidInterfaceのビルド
GP7はGraspPlugin上のCnoidInterfaceと呼ばれるプラグインを用いて制御する．
制御プログラムの開発も主にこのCnoidInterfaceを改良する形で行う．

CnoidInterfaceに必要な前提パッケージをインストールする．
```sh
$ cd ~/choreonoid-1.7.0/ext/graspPlugin/CnoidInterface
$ bash install-requisities-ubuntu.sh
```

再びccmakeを用いて，CnoidInterface他必要なプラグインを記述する．
```sh
$ cd ~/choreonoid-1.7.0/
$ ccmake .
```
方向キーで`GRASP_PLUGINS`を選択し，
Enterキーを押してから以下のように記述する．
```
Grasp;GeometryHandler;PRM;TaskBase;ROS2;CnoidInterface
```
記述後に再びEnterキーを押す．

方向キーで`BUILD_GEOMETRY_EXE`を選択し，
Enterキーを押して`ON`に切り替える．

`c`->`e`->`c`->`e`->`g`の順にキーに押す．

再度choreonoidをビルドする．
```sh
$ make
```

choreonoidを起動し正常にプラグインが読み込めているかを確認する．
```sh
$ choreonoid
```

# <a name = "anchor4">Dynamixelのセットアップ</a>
### Dynamixelとは？
Dynamixelは研究室のグリッパなどで使用しているサーボモータのシリーズです．

ここではDynamixelをGraspPluginから使用できるようにセットアップを行います．

### Dynamixelの設定・ビルド
```sh
$ cd ~/choreonoid-1.7.0/ext/graspPlugin/WRCInterfaceKnz/dynamixel-c++/build/linux64/
$ make
$ make clean
$ make
$ sudo make install
```
`デバイスを接続せずに以下のコマンドを打つ` （認識されなくなってしまうため）
```sh
$ cd ~/choreonoid-1.7.0/ext/graspPlugin/WRCInterfaceKnz/dynamixel-c++/
$ sudo cp 50-udev.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules
```