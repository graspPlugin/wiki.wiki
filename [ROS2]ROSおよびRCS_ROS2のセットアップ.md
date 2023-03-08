# はじめに
本実験室のロボットや力覚センサ，グリッパの制御にはROS2と呼ばれるフレームワークを使用する．このページではROS2と各種デバイスを制御するためのパッケージのインストールを行う．

# 目次
+ [環境](#anchor1)
+ [ROS2のインストール](#anchor2)
+ [OpenCV4.2.0のインストール](#install_opencv)
+ [RCS_ROS2のインストール](#anchor3)


# <a name = anchor1>環境</a>
|-|version|
|:---:|:---:|
| Ubuntu | 20.04 |
|ROS2 | Foxy|

# <a name = anchor2>ROS2のインストール</a>
### APTリポジトリの追加
ROS2用のAPTリポジトリを以下のコマンドで追加する．
```sh
sudo apt update && sudo apt install curl gnupg2 lsb-release
```
```sh
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key  -o /usr/share/keyrings/ros-archive-keyring.gpg
```
```sh
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

### APTパッケージリストの更新とROS2のインストール
```sh
sudo apt update && sudo apt install -y ros-foxy-desktop
```

### パスの設定
端末を開いた際にROS2用のコマンドを使用できるようにする．
```sh
echo -e "\nsource /opt/ros/foxy/setup.bash\n" >> ~/.bashrc
```

上を入力後，現在開いている端末を閉じ再度開く．
<details>
<summary>理由を知りたい方はこちらから</summary>

我々はShellと呼ばれるプログラムを介してOSを扱う．代表的なShellに`bash`や`zsh`，`fish`などがある．
多くのLinuxディストリビューションはデフォルトでbashが搭載されている．
bashを扱うにあたり設定ファイルが2つ存在する．
*  .bash_profile ... ログイン時に一度実行
*  .bashrc ... 端末起動時に実行

である．`.bashrc`を変更後，その設定を適用（反映）させるために再読込みする必要がある．方法は2通りである．

*  現在開いている端末を閉じて再度開く
*  コマンドライン上で以下を入力
```sh
bash
```
</details>

### colconのインストール
ROS2用パッケージをビルドするためのビルドツール'colcon'をインストールする．
```sh
sudo apt install python3-colcon-common-extensions
```

### 動作確認
最後にデモ用のプログラムを実行し，ROS2が正常にインストールされ機能しているかを確認する．
端末を立ち上げ以下を入力し実行．
```sh
ros2 run demo_nodes_cpp talker
```
次に別の端末を立ち上げ以下を入力しを実行する．
```sh
ros2 run demo_nodes_cpp listener
```

１つ目の端末（talker）で出力されているメッセージを2つ目の端末（listener）で取得できていれば成功．

# <a name=install_opencv>OpenCV4.2.0のインストール</a>
[このページ](https://github.com/graspPlugin/wiki/wiki/OpenCV4.2.0%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を参考にOpenCVをシステムにインストールする．

# <a name=anchor3>RCS_ROS2のインストール</a>
### GitHubとのSSH接続
これから行う手順はあらかじめGitHubとSSH接続を確立しておく必要があります．[このページ](https://github.com/graspPlugin/wiki/wiki/GitHub%E3%81%A8%E3%81%AESSH%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A)を参考にあらかじめ設定しておきましょう．

### ソースコードのダウンロードとビルド
```sh
cd
git clone git@github.com:graspPlugin/rcs-ros2.git rcs_ros2
cd ~/rcs_ros2/
bash script/install-requisites-ubuntu-20.04.sh
colcon build
```

### .bashrcへの追記
端末を開くと同時に自動でセットアップ用のファイルを読み込むように.bashrcに以下を追記する．
```sh
echo "source ~/rcs_ros2/install/local_setup.bash" >> ~/.bashrc
```

### 力覚センサのudevファイルの設定
力覚センサ用のudevファイルをシステムに適用することで，パソコンを再起動したりセンサを抜き差しするたびに権限を与える手間を省くことができる．
`デバイスを接続せずに以下のコマンドを打つ`（認識されなくなってしまうため）
```sh
cd ~/rcs_ros2/src/force_sensor
sudo cp 60-udev.rules /etc/udev/rules.d/
```
```sh
sudo udevadm control --reload-rules
```


# 参考サイト
+ [ubuntu20.04LTSへのROS2 Foxyのインストール](https://qiita.com/porizou1/items/53053ce806304fd71f06)