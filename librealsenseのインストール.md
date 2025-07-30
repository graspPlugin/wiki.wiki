# はじめに
rcs_ros2のカメラパッケージではrealsenseカメラを利用するため，librealsenseライブラリが要求されます．
インストールの方法は2通りあり，
* aptリポジトリを登録してインストール
* ソースコードをビルドしてインストール

リポジトリを登録する方法は簡単ですが，ソースコードをビルドするほうが確実にインストールできるので本項ではこちらの方法を記しておきます．


# 環境・バージョン

OS: Ubuntu 24.04

# インストール
### 前提パッケージのインストール
```

sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade

sudo apt-get install libssl-dev libusb-1.0-0-dev libudev-dev pkg-config libgtk-3-dev libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev at
```

### librealsenseのソースコードのダウンロード

```sh
# ホームディレクトリへ移動
cd
# ソースコードをクローン
git clone https://github.com/IntelRealSense/librealsense.git
# パーミッション設定&パッチ
cd librealsense
./scripts/setup_udev_rules.sh
./scripts/patch-realsense-ubuntu-lts-hwe.sh
```

### ビルドオプションの設定

```sh
# buildディレクトリを作成し移動
mkdir build && cd build
# cmake
cmake ..
# ccmakeでオプションを設定
ccmake ..
```
ここでビルドオプションの画面が表示されるので，方向キーで`CMAKE_BUILD_TYPE`を選択し， Enterキーを押して`Release`と入力
`FORCE_RSUSB_BACKEND`を`ON`に，`CHECK_FOR_UPDATES`を`OFF`にしてください．

`c`->`g`キーを押し設定変更を適用する．

### ビルドとインストール
`make`コマンドでビルドを行う．結構時間がかかるので気長に待ちましょう．
```sh
make -j$(nproc)
```
終了したらビルドでできた成果物をシステムにインストールする．
```sh
sudo make install
```

これでインストール完了です．以下のコマンドでソフトウェアがきちんと起動するか確かめましょう．
```sh
realsense-viewer
```

# 参考サイト
+ [librealsense: Linux Ubuntu Installation](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md)