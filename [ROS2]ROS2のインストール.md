UbuntuへのROS2のインストール手順を示す．

# 環境
|-|version|-|
|:---:|:---:|:---:|
| Ubuntu | 20.04 |24.04|
|ROS2 | Foxy|Jazzy|

# ROS2のインストール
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
<details>
<summary>ubuntu20.04</summary>

```sh
sudo apt update && sudo apt install -y ros-foxy-desktop
```

</details>

<details>
<summary>ubuntu24.04</summary>

```sh
sudo apt update && sudo apt install -y ros-jazzy-desktop
```

</details>

### パスの設定
端末を開いた際にROS2用のコマンドを使用できるようにする．
<details>
<summary>ubuntu20.04</summary>

```sh
echo -e "\nsource /opt/ros/foxy/setup.bash\n" >> ~/.bashrc
```

</details>

<details>
<summary>ubuntu20.04</summary>

```sh
echo -e "\nsource /opt/ros/jazzy/setup.bash\n" >> ~/.bashrc
```

</details>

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

# 参考サイト
+ [ubuntu20.04LTSへのROS2 Foxyのインストール](https://qiita.com/porizou1/items/53053ce806304fd71f06)