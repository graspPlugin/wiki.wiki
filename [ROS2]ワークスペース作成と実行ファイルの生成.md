# はじめに
ROS2開発用のワークスペースおよびパッケージを作成し，C++のソースファイルから実行ファイルを生成するまでの手順を解説します．

今回はC++の標準ライブラリのみを用いて文字列を出力するプログラムを作ります．

# 環境
|-|version|
|:---:|:---:|
| Ubuntu | 20.04 |
|ROS2 | Foxy|

# ワークスペースディレクトリの作成
任意の場所でワークスペースの大元となるディレクトリを作成し，そこに移動します．

今回はホームディレクトリ直下に作成します．ディレクトリ名は`ros2_ws`とします．
```sh
cd ~
```
```sh
mkdir ros2_ws && cd ros2_ws
```
# パッケージの作成
ワークスペースディレクトリ内に`src`ディレクトリを作成します．
```sh
mkdir src && cd src
```
パッケージのひな型を作成します．パッケージ名は`my_pkg`とします．

`build-type`オプションでC++を用いてビルドするように指定します．
```sh
ros2 pkg create --build-type ament_cmake my_pkg
```

# ソースファイルの作成と記述
パッケージディレクトリ内の`src`ディレクトリに移動し，ソースファイル`hello_world.cpp`を作成します．
```sh
cd my_pkg/src/
```
```sh
touch hello_world.cpp
```

`hello_world.cpp`の内部に，以下のような文字列を出力するプログラムを記述します．
```cpp
#include <iostream>

int main() {
  std::cout << "hello world!!" << std::endl;
  return 0;
}
```

# CMakeLists.txtの記述
パッケージディレクトリ`my_pkg`直下の`CMakeLists.txt`の最後尾に以下を追記します．
```sh
add_executable(hello_world src/hello_world.cpp)
```
`add_executable`は指定したソースファイルを用いて実行ファイルを生成するcmakeの命令です．

ここでは，`src/hello_world.cpp`を使って`hello_world`という名前の実行ファイルを生成するようにしています．

更に端末上の`ros2`コマンドから生成した実行ファイルを指定できるようにするため以下を記述します．
```sh
install(
  TARGETS hello_world
  DESTINATION lib/${PROJECT_NAME}
)
```

# ビルド
ROS2からはビルドツールにcolconが採用されています．このツールにより指定した依存関係から適切な順序でビルドを行ってくれます．

ビルドはワークスペースディレクトリで行いますので，`ros2_ws`に移動します．
```sh
cd ~/ros2_ws/
```
ビルドを実行します．
```sh
colcon build
```

以下のように出力されたら成功です．失敗した場合は間違った箇所がないかもう一度確認しましょう．
```
Starting >>> my_pkg  
Finished <<< my_pkg [0.17s]                  

Summary: 1 package finished [0.30s]
```

# パスの設定
実行ファイルまでのパスを通します．`ros2_ws`内の`install`ディレクトリにセットアップ用のスクリプトが配置されているので読み込みます．
```sh
source install/local_setup.bash
```
なお，`local_setup.bash`はワークスペースディレクトリごとに存在し，各々読み込む必要があります．

そのため予め`~/.bashrc`に上記のコマンドを記述しておき，端末を立ち上げたときに自動で読み込むようにするのをおすすめします．

# 実行
ここまでの手順でros2コマンドで実行ファイルを指定できるようになります．以下のコマンドを入力しましょう．
```sh
ros2 run my_pkg hello_world
```

プログラム内で指定した文字列が端末に出力されたら終了です．お疲れ様でした．

# 参考サイト
+ [ROS 2 Documentation:Foxy Creating a package](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)