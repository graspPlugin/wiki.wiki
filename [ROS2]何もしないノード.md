# はじめに
クラスによるROS2風のノードを記述します．

今回は全体像を掴むため，何もしないノードを書いていきます．

# 環境
|-|version|
|:---:|:---:|
| Ubuntu | 20.04 |
|ROS2 | Foxy|

# ソースファイルの作成と記述
パッケージディレクトリ内の`src`ディレクトリに移動し，ソースファイル`simple_node.cpp`を作成します．
```sh
touch simple_node.cpp
```

`simple_node.cpp`の内部に以下を記述します．
```cpp
#include <rclcpp/rclcpp.hpp>

class SimpleNode : public rclcpp::Node {
public:
    SimpleNode(std::string node_name)
        : rclcpp::Node(node_name) {
        RCLCPP_INFO(get_logger(), "constructor called");
    }

    ~SimpleNode() {
        RCLCPP_INFO(get_logger(), "deconstructor called");
    }
};

int main(int argc, char* argv[]) {
    rclcpp::init(argc, argv);

    auto simple_node = std::make_shared<SimpleNode>("simple_node");
    rclcpp::spin(simple_node);

    rclcpp::shutdown();
    return 0;
}
```

# CMakeLists.txtの記述
パッケージディレクトリ直下の`CMakeLists.txt`を編集していきます．

デフォルトで記述されている`find_package(ament_cmake REQUIRED)`付近に以下を追記します．
```sh
find_package(rclcpp REQUIRED)
```

`simple_node`という名前の実行ファイルを生成するように以下を追記します．
```sh
add_executable(simple_node src/simple_node.cpp)
ament_target_dependencies(simple_node rclcpp)
```

最後に端末上の`ros2`コマンドから生成した実行ファイルを指定できるようにするため`install`の`TARGET`に追記します．

今回は既に記述している`hello_world`という実行ファイルの下に追記します．
```sh
install(
  TARGETS
  simple_node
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

実行時に文字列`constructor called`が出力されます．
```sh
[INFO] [1677473814.984992281] [simple_node]: constructor called
```

また，`Ctrl`+`C`を押したときに文字列`deconstructor called`が出力されて，ノードが終了します．
```sh
[INFO] [1677473816.331598644] [simple_node]: deconstructor called
```

# 参考サイト
+ [Writing a simple publisher and subscriber (C++)](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html)