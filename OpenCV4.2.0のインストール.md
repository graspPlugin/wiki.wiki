# はじめに
APTで`ros-foxy-desktop`パッケージをインストールした際にOpenCVも一緒にインストールされますが，GStreamerという無効にしたい機能が有効の状態でインストールされます．
そこでこのページではGstreamerを無効にした上でOpenCVをビルドし，使えるようにする手順を説明します．

# 環境・バージョン
OS: Ubuntu 20.04

# インストール
### 前提パッケージのインストール
```
sudo apt update && sudo apt install -y cmake g++ wget unzip
```

### OpenCVのソースコードのダウンロード
```
cd
wget -O opencv.zip https://github.com/opencv/opencv/archive/4.2.0.zip
unzip opencv.zip
```

### ビルドオプションの設定（GStreamerの無効化）
```
cd opencv-4.2.0
mkdir build && cd build
ccmake ..
```
ここでビルドオプションの画面が表示されるので，方向キーで`WITH_GSTREAMER`を選択し， Enterキーを押して`OFF`に切り替える．

`c`->`g`キーを押し設定変更を適用する．

### ビルドとインストール
`make`コマンドでビルドを行う．結構時間がかかるので気長に待ちましょう．
```
make
```
終了したらビルドでできた成果物をシステムにインストールする．
```
sudo make install
sudo /sbin/ldconfig
```

これでOpenCVをGStreamer機能を無効化した状態でインストールすることができました．

# 参考サイト
+ [OpenCV: Installation in Linux](https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html)
+ [OpenCVのインストール方法](https://pyopyopyo.hatenablog.com/entry/20100410/p1)