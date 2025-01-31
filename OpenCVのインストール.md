# はじめに
APTでros2パッケージをインストールした際にOpenCVも一緒にインストールされますが，GStreamerという無効にしたい機能が有効の状態でインストールされます．
そこでこのページではGstreamerを無効にした上でOpenCVをビルドし，使えるようにする手順を説明します．

なお、本項ではv4.10.0のインストール方法も掲載しています。ubuntu24.04を使用される場合のみこちらを選択してください。

# 環境・バージョン
OS: Ubuntu 20.04 : 4.2.0

OS: Ubuntu 24.04 : 4.10.0

# インストール
### 前提パッケージのインストール
```
sudo apt update && sudo apt install -y cmake g++ wget unzip cmake-curses-gui
```

### OpenCVのソースコードのダウンロード

<details>
<summary>ubuntu20.04</summary>

```sh
# ホームディレクトリへ移動
cd
# ソースコードをダウンロード
wget -O opencv.zip https://github.com/opencv/opencv/archive/4.2.0.zip
# ダウンロードしたzipファイルを解凍
unzip opencv.zip
```

</details>


<details>
<summary>ubuntu24.04</summary>


```sh
# ホームディレクトリへ移動
cd
# ソースコードをダウンロード
wget -O opencv.zip https://github.com/opencv/opencv/archive/4.10.0.zip
# ダウンロードしたzipファイルを解凍
unzip opencv.zip
```

</details>

### ビルドオプションの設定（GStreamerの無効化）

<details>
<summary>ubuntu20.04</summary>

```sh
# 解凍したディレクトリへ移動
cd opencv-4.2.0
```

</details>


<details>
<summary>ubuntu24.04</summary>

```sh
# 解凍したディレクトリへ移動
cd opencv-4.10.0
```

</details>

```sh
# buildディレクトリを作成し移動
mkdir build && cd build
# cmake
cmake ..
# ccmakeでオプションを設定
ccmake ..
```
ここでビルドオプションの画面が表示されるので，方向キーで`WITH_GSTREAMER`を選択し， Enterキーを押して`OFF`に切り替える．

`c`->`g`キーを押し設定変更を適用する．

### ビルドとインストール
`make`コマンドでビルドを行う．結構時間がかかるので気長に待ちましょう．
```sh
# nprocコマンドで確認した数値をjオプションで指定することでマルチスレッドで処理しビルドが早くなる
# nprocで8の場合 -> make -j8
make -j16
```
終了したらビルドでできた成果物をシステムにインストールする．
```sh
sudo make install
sudo /sbin/ldconfig
```

これでOpenCVをGStreamer機能を無効化した状態でインストールすることができました．

# 参考サイト
+ [OpenCV: Installation in Linux](https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html)
+ [OpenCVのインストール方法](https://pyopyopyo.hatenablog.com/entry/20100410/p1)