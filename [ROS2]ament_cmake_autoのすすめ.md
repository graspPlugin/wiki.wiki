巷にあふれているROS2のチュートリアルでは，ほとんどの場合パッケージのビルドに`ament_cmake`を使用していますが，`ament_cmake_auto`を使用することで`CMakeLists.txt`に依存パッケージなどを自分で記述する必要がなくなります．今回はそんな便利な`ament_cmake_auto`について簡単にですが使い方を説明します．

# 環境
|-|version|
|:---:|:---:|
| Ubuntu | 20.04 |
|ROS2 | Foxy|

# 使い方
## 前提条件
今回の例ではパッケージ名を`my_pkg`，生成する実行ファイル名を`test_node`，それに必要なソースファイル名を`src/test_node.cpp`とします．

また`test_node`は`rclcpp`と`std_msgs`パッケージの2つに依存することとします．

## ament_cmake
これまでのament_cmakeを用いた方法では`package.xml`と`CMakeLists.txt`に以下の追記が必要となります．

### package.xml
`buildtool_depend`タグで`ament_cmake`を指定します．また`depend`タグで必要なROS2のパッケージを記述します．
```
<package format="3">
  <buildtool_depend>ament_cmake</buildtool_depend>

  <depend>rclcpp</depend>
  <depend>std_msgs</depend>
```

### CMakeLists.txt
`find_package`で使用するすべてのパッケージを記述する必要があります．また`add_executable`のあとにその実行ファイルが依存するパッケージを`ament_target_dependencies`で記述します．そして最後に`install`を行い`ament_package`を実行します．
```
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(test_node src/test_node.cpp)
ament_target_dependencies(test_node rclcpp std_msgs)

install(TARGETS
  test_node
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
```

## ament_cmake_auto
それでは`ament_cmake_auto`を用いてどのように記述することができるのかを見ていきましょう．

### package.xml
`buildtool_depend`タグで指定していた`ament_cmake`を`ament_cmake_auto`に書き換えます．これだけです．
```
<package format="3">
  <buildtool_depend>ament_cmake_auto</buildtool_depend>

  <depend>rclcpp</depend>
  <depend>std_msgs</depend>
```

### CMakeLists.txt
```
find_package(ament_cmake_auto REQUIRED)
ament_auto_find_build_dependencies()

ament_auto_add_executable(test_node src/test_node.cpp)

ament_auto_package()
```
たったこれだけの記述で今までと同じようにビルドを行うことができます．

`find_package`で`ament_cmake_auto`を読み込みます．その後`ament_auto_find_build_dependencies`を使用することで，`package.xml`から依存関係を読み込み必要な各パッケージについて`find_package`を自動で行ってくれます．今回は依存パッケージが`rclcpp`と`std_msgs`の2つだけなので行数の変化はあまりありませんが，依存パッケージが増えれば増えるほど，威力を発揮してきます．

そしてこれまで`add_executable`と`ament_target_dependencies`の2回に分けていた実行ファイルの生成が，`ament_auto_add_executable`だけで済みます．

更に`ament_auto_package`ではこれまで手動で書いていた`install`の部分を含めて自動で処理を行ってくれます．

# 最後に
`ament_cmake_auto`を用いることで，より大規模なパッケージになるほど記述が完結になりビルド設定に費やす時間を省くことができます．
まだまだ開発途中であり，独自インターフェイスのヘッダファイル生成を自動で行ってくれる`ament_auto_generate_code`もまだ中身が実装されていません（'23/3/8現在）．

これを機に`ament_cmake_auto`に移行してみてはいかがでしょうか．

最後に今回記事を執筆するにあたり参考になった以下のサイトの筆者に感謝を述べさせていただきます．大変ありがとうございました．

# 参考文献
* [ROS2のCMakeを簡単に！ament_cmake_auto](https://hans-robo.hatenablog.com/entry/2020/12/15/153503)
* [让ROS2 CMake变得简单！ament_cmake_auto](https://zhuanlan.zhihu.com/p/438191834)

下の中国語のサイトは上のサイトを元に執筆されたものですが，非常に参考になりましたのでここに掲載させていただきます．