# はじめに
本実験室のロボットシステム（ロボットや力覚センサ，グリッパ，カメラなど）の制御にはROS2を使用する．このページではROS2と各種デバイスを制御するためのパッケージ群`rcs-ros2`（ROS2のワークスペースとなる）のインストールを行う．

これから行う手順はあらかじめGitHubとSSH接続を確立しておく必要がある．[このページ](https://github.com/graspPlugin/wiki/wiki/GitHub%E3%81%A8%E3%81%AESSH%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A)を参考にするとよい．

# 目次
+ [環境](#anchor1)
+ [ROS2のインストール](#anchor2)
+ [OpenCVのインストール](#install_opencv)
+ [Dynamixel SDKのインストール](#install_dxl)
+ [librealsenseのインストール](#install_rs2)
+ [rcs-ros2のインストール](#anchor3)

# <a name = anchor1>環境</a>
|-|version|-|
|:---:|:---:|:---:|
| Ubuntu | 20.04 |24.04|
|ROS2 | Foxy|Jazzy|

# <a name = anchor2>ROS2のインストール</a>
[このページ](https://github.com/graspPlugin/wiki/wiki/%5BROS2%5DROS2%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を参考にROS2をシステムにインストールする．

# <a name=install_opencv>OpenCVのインストール</a>
[このページ](https://github.com/graspPlugin/wiki/wiki/OpenCV%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を参考にOpenCVをシステムにインストールする．

# <a name=install_dxl>Dynamixel SDKのインストール</a>
グリッパで使用しているサーボモータ`Dynamixel`の開発用キットをインストールする．

GitHubからソースファイルのダウンロードする．
```sh
git clone https://github.com/ROBOTIS-GIT/DynamixelSDK.git
```

`make`を使ってビルドしシステムへインストールする．
```sh
# ディレクトリの移動
cd DynamixelSDK/c++/build/linux64/
# ビルド
make -j$(nproc)
# システムへのインストール
sudo make install
```

# <a name=install_rs2>librealsenseのインストール</a>
(ubuntu24.04システム構成限定)
[このページ](https://github.com/graspPlugin/wiki/wiki/librealsense%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を参考にlibrealsense2をシステムにインストールする．

# <a name=anchor3>rcs-ros2のインストール</a>

### ソースファイルのダウンロードとビルド
ホームディレクトリに移動しソースファイルをダウンロードする．
```sh
cd
git clone git@github.com:graspPlugin/rcs-ros2.git rcs_ros2
```
ブランチ切り替え&前提ソフトウェアのインストール
ubuntu20.04の場合は`ubuntu_2004_master`を、ubuntu24.04の場合は`ubuntu_2404_main`ブランチを使用します。

<details>
<summary>ubuntu20.04</summary>

```sh
cd ~/rcs_ros2/
git switch ubuntu_2004_master
bash script/install-requisites-ubuntu-20.04.sh
```

</details>

<details>
<summary>ubuntu24.04</summary>

```sh
cd ~/rcs_ros2/
git switch ubuntu_2404_main
bash script/install-requisites-ubuntu-24.04.sh
```

</details>

最後に`colcon`を用いてビルドを行う．
```sh
colcon build
```

### .bashrcへの追記
端末を開くと同時に自動でセットアップ用のファイルを読み込むように.bashrcに以下を追記する．
```sh
echo -e "\nsource ~/rcs_ros2/install/local_setup.bash\n" >> ~/.bashrc
```

### udevルールの追加
Dynamixelと力覚センサのudevルールを適用することで，パソコンを再起動したりセンサを抜き差しするたびに権限を与える（`chmod`）手間を省くことができる．
`デバイスを接続せずに以下のコマンドを打つ`（認識されなくなってしまうため）
```sh
# Dynamixel
cd ~/rcs_ros2/src/gripper/
sudo cp 50-udev.rules /etc/udev/rules.d/
# 力覚センサ
cd ~/rcs_ros2/src/force_sensor/
sudo cp 60-udev.rules /etc/udev/rules.d/
# udevルールの再読込
sudo udevadm control --reload-rules
```