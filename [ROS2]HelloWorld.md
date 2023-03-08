# はじめに
ROS2のノードを用いて文字列を出力する実行ファイルを作成します．

今回のノードの記述方法はROS2では既に非推奨となっているやり方です．あくまでROSに初めて触れる方向けですのでご注意ください．

# 環境
|-|version|
|:---:|:---:|
| Ubuntu | 20.04 |
|ROS2 | Foxy|

# ソースファイルの作成と記述
パッケージディレクトリ内の`src`ディレクトリに移動し，ソースファイル`hello_ros_world.cpp`を作成します．
```sh
touch hello_ros_world.cpp
```

`hello_ros_world.cpp`の内部に以下を記述します．
```cpp
#include <rclcpp/rclcpp.hpp>

int main(int argc, char *argv[]) {
  rclcpp::init(argc, argv);

  auto node = rclcpp::Node::make_shared("hello_ros_world");
  RCLCPP_INFO(node->get_logger(), "hello ros world!!");

  rclcpp::shutdown();

  return 0;
}
```

# CMakeLists.txtの記述
パッケージディレクトリ直下の`CMakeLists.txt`を編集していきます．

今回はrclcppパッケージを新たに使用するため，デフォルトで記述されている`find_package(ament_cmake REQUIRED)`付近に以下を追記します．
```sh
find_package(rclcpp REQUIRED)
```

また作成したソースファイルから`hello_ros_world`という名前の実行ファイルを生成するように以下を追記します．

`ament_target_dependencies`により`rclcpp`パッケージへの依存を記述します．
```sh
add_executable(hello_ros_world src/hello_ros_world.cpp)
ament_target_dependencies(hello_ros_world rclcpp)
```

最後に端末上の`ros2`コマンドから生成した実行ファイルを指定できるようにするため`install`の`TARGET`に追記します．

今回は既に記述している`hello_world`という実行ファイルの下に追記します．
```sh
install(
  TARGETS
  hello_world
  hello_ros_world
  DESTINATION lib/${PROJECT_NAME}
)
```

# package.xmlの記述
パッケージディレクトリ直下の`package.xml`を編集していきます．

デフォルトで記述されている`test_depend`タグ付近に以下を追記します．
```sh
<depend>rclcpp</depend>
```

# ビルドと実行
ワークスペースディレクトリに移動しビルドを行います．
```sh
colcon build
```

# 実行
ros2コマンドで実行ファイルを指定します．
```sh
ros2 run my_pkg hello_ros_world
```

以下のように出力されたら成功です．
```sh
[INFO] [1677472023.557262302] [hello_ros_world]: hello ros world!!
```

# 参考サイト
+ [Writing a simple publisher and subscriber (C++)](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html)
+ [ROS2の最小構成publisher:初級 -ROS1 style-](https://qiita.com/NeK/items/12faa483de71eb55162f)