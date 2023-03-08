巷にあふれているROS2のチュートリアルでは，通常パッケージのビルドに`ament_cmake`を使用していますが，`ament_cmake_auto`を使用することで`CMakeLists.txt`に依存パッケージなどを自分で記述する必要がなくなります．今回はそんな便利な`ament_cmake_auto`について簡単にですが使い方を説明します．

# 環境
|-|version|
|:---:|:---:|
| Ubuntu | 20.04 |
|ROS2 | Foxy|