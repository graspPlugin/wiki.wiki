# はじめに
本実験室のロボットシステムを動作させるためにはChoreonoidに`GraspPlugin`と`JaksInterface`プラグインを導入する必要があります．
ここではその手順を示します．

なお前提として以下の2つのセットアップが必要となるので済ませておいてください．
* [rcs_ros2](https://github.com/graspPlugin/wiki/wiki/rcs_ros2%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [Choreonoid](https://github.com/graspPlugin/wiki/wiki/%5Bcnoid%5DChoreonoid%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)

# GraspPluginの導入
### GraspPluginとは？
[GraspPlugin](https://www.jstage.jst.go.jp/article/jrsj/31/3/31_31_232/_pdf)とは辻先生と大阪大学の原田先生が開発したChoreonoid用のプラグイン群です．
アーム先端にエンドエフェクタが取り付けられた構成のロボットシステムに対して、把持計画、軌道計画、作業計画など、（逆運動学を含む）種々の計画問題を解くことが出来るものです．

`GraspPlugin`にはベースとなる`Grasp`のほかに`TaskBase`や`PRM`といったプラグインが含まれます．

本研究室ではこのGraspPluginを用いてGP7の軌道・把持動作を生成します．

### ソースコードのダウンロードと必須パッケージのインストール
この手順を行う前にあらかじめGitHubとSSH接続を確立しておく必要があります．[このページ](https://github.com/graspPlugin/wiki/wiki/GitHub%E3%81%A8%E3%81%AESSH%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A)を参考にあらかじめ接続しておきましょう．

なお、ubuntu20.04環境とubuntu24.04環境では少し操作が異なります。
特にブランチ選択に気をつけてください。

ソースファイルのダウンロード
```sh
cd ~/choreonoid-1.7.0/ext/
git clone git@github.com:graspPlugin/grasp-plugin.git graspPlugin
```
```sh
cd ~/choreonoid-2.2.0/ext/
git clone git@github.com:graspPlugin/grasp-plugin.git graspPlugin
```
前提ソフトウェアのインストール
```sh
bash ./graspPlugin/Grasp/install-requisities-ubuntu.sh
```

### ブランチの切り替え
```sh
cd graspPlugin/
git checkout ubuntu-2004_premaster
```
```sh
cd graspPlugin/
git checkout ubuntu-2404_main
```

### ビルド
GraspPluginを含めた状態でchoreonoidを再ビルドします．
一旦`choreonoid`ディレクトリに移動しcmakeを実行
```sh
cd ~/choreonoid-1.7.0/
cmake .
make -j16
```
```sh
cd ~/choreonoid-2.2.0/
cmake .
# ccmakeでオプションを設定
ccmake ..
```
ここでビルドオプションの画面が表示されるので，方向キーで`ENABLE_BACKWARD_COMPATIBILITY`を選択し， Enterキーを押して`ON`に切り替える．

`c`->`g`キーを押し設定変更を適用する．
```sh
make -j16
```

# JaksInterfaceの導入
### JaksInterfaceとは？
`JaksInterface`とはChoreonoid上で`rcs-ros2`と通信を行いロボットシステムを制御するためのプラグインです．

現在は`GraspPlugin`やその他プラグインの機能を使いつつ開発を行っています．

### 必須パッケージのインストール
`JaksInterface`に必要な必須パッケージをインストールします．
```sh
cd ~/choreonoid-1.7.0/ext/graspPlugin/CnoidInterface
bash install-requisities-ubuntu.sh
```
```sh
cd ~/choreonoid-2.2.0/ext/graspPlugin/CnoidInterface
bash install-requisities-ubuntu.sh
```

### ccmakeによるビルド設定とビルド実行
ccmakeを用いてCnoidInterface他必要なプラグインを設定します．
```sh
cd ~/choreonoid-1.7.0/
ccmake .
```
```sh
cd ~/choreonoid-2.2.0/
ccmake .
```
方向キーで`GRASP_PLUGINS`を選択し，
Enterキーを押してから以下のように記述します．これは`~/choreonoid-1.7.0/ext/graspPlugin/`配下のうちビルドしたいプラグインを羅列したものです．
```
Grasp;GeometryHandler;PRM;TaskBase;ROS2;CnoidInterface;JaksInterface
```
記述後に再びEnterキーを押します．

方向キーで`BUILD_GEOMETRY_EXE`を選択し，
Enterキーを押して`ON`に切り替えます．

ubuntu24.04環境の場合、`BUILD_POSE_SEQ_PLUGIN`も選択し`ON`にしてください。

`c`->`e`->`c`->`e`->`g`の順にキーに押します．

再度choreonoidをビルドします．
```sh
make -j16
```

# 動作確認
choreonoidを起動し正常に`GraspPlugin`や`CnoidInterface`プラグインが読み込めているかを確認します．
```sh
choreonoid
```