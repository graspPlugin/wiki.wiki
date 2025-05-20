### ロボットシステム制御用ソフトウェア群のインストール
本実験室のロボットシステムを動作させるためには，rcs-ros2とChoreonoidが必要となります．

前提となる環境は以下に示す通りです．
現在ubuntu20.04のサポート終了予告に伴いubunt24.04へのアップデート作業中です。 下記環境表をもとに対応するchoreonoid,ROS2,OpenCVのバージョンを選択してください。
|-|version|-|
|:---:|:---:|:---:|
| Ubuntu | 20.04 | 24.04|
|ROS2 | Foxy| Jazzy |
|Choreonoid | 1.7.0|2.2.0|
|OpenCV | 4.2.0|4.10.0|

以下はそれらのセットアップ方法です．上から順に行ってください．
* [rcs_ros2のインストール](https://github.com/graspPlugin/wiki/wiki/rcs_ros2%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [Choreonoidのインストール](https://github.com/graspPlugin/wiki/wiki/%5Bcnoid%5DChoreonoid%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [graspPluginのインストール](https://github.com/graspPlugin/wiki/wiki/%5Bcnoid%5DGraspPlugin%E3%81%A8JaksInterface%E3%81%AE%E5%B0%8E%E5%85%A5)

### C++によるROS2開発
ROS2 FoxyとC++を用いた開発のための記事です．
* [ROS2のインストール](https://github.com/graspPlugin/wiki/wiki/%5BROS2%5DROS2%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [よく使うコマンド集](https://github.com/graspPlugin/wiki/wiki/%5BROS2%5D%E3%82%88%E3%81%8F%E4%BD%BF%E3%81%86%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E9%9B%86)
* [ワークスペース作成と実行ファイルの生成](https://github.com/graspPlugin/wiki/wiki/%5BROS2%5D%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%B9%E3%83%9A%E3%83%BC%E3%82%B9%E4%BD%9C%E6%88%90%E3%81%A8%E5%AE%9F%E8%A1%8C%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E7%94%9F%E6%88%90)
* [何もしないノード](https://github.com/graspPlugin/wiki/wiki/%5BROS2%5D%E4%BD%95%E3%82%82%E3%81%97%E3%81%AA%E3%81%84%E3%83%8E%E3%83%BC%E3%83%89)
* [独自インターフェイスの作成](https://github.com/graspPlugin/wiki/wiki/%5BROS2%5D%E7%8B%AC%E8%87%AA%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%95%E3%82%A7%E3%82%A4%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90)
* [ament_cmake_autoのすすめ](https://github.com/graspPlugin/wiki/wiki/%5BROS2%5Dament_cmake_auto%E3%81%AE%E3%81%99%E3%81%99%E3%82%81)

上記の記事を執筆するにあたり作成したソースファイルは[ここ](https://github.com/graspPlugin/ros2-tutorial)にあります．