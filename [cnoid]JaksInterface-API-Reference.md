# 目次
+ [JaksInterface](#anchor1)
   + [インターフェース作成](#anchor1_1)
   + [Force Sensor Module](#anchor1_2)
   + [Gripper Module](#anchor1_3)
   + [Camera Module](#anchor1_4)
   + [GP7 Module](#anchor1_5)
   + [干渉環境設定](#anchor1_6)
   + [ロボット動作指令](#anchor1_7)
   + [その他](#anchor1_8)
   + [WRS2025治具関連](#anchor1_9)
+ [Python Motion Module](#anchor2)
   + [ロボット動作指令](#anchor2_1)
   + [IRGripper指令](#anchor2_2)
   + [ビジョンシステム](#anchor2_3)
   + [その他](#anchor2_4)

# <a name = "anchor1">JaksInterface</a>
## <a name = "anchor1_1">インターフェース作成</a>
+ **createJaksInterface($`\textcolor{mediumblue}{\text{string}}`$ ros_namespace, $`\textcolor{mediumblue}{\text{string}}`$ robot_body_name)**  
ロボットのインターフェースを作成する.  
:arrow_forward: 引数:  
　①string ros_namespace:　ros名前空間名  
　②string robot_body_name:　ロボットモデル名  
:arrow_heading_up: 返り値:  
　①class JaksInterface*:　JaksInterfaceクラスのインスタンス  

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")  # parallelのInterfaceの作成
chuck = JaksInterface.createJaksInterface("/gp7_chuck/", "gp7_chucktergripper")  # chuckのInterfaceの作成
```
</details><br><br>

## <a name = "anchor1_2">Force Sensor Module</a>
+ **realModeReady()**  
力覚センサとの通信状態を確認する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　通信状態確認の結果.  
　　・True:　通信可.  
　　・False:　通信不可.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.ForceSensor.realModeReady()
```
</details><br><br>

+ **setMode($`\textcolor{mediumblue}{\text{enum}}`$ operating_mode)**  
力覚センサのモードを指定したモードに切り替える.  
:arrow_forward: 引数:  
　①enum OperatingMode operating_mode:　切り替えるモード.  
　　・SIM_MODE:　シミュレーションモードに切り替える.  
　　・REAL_MODE:　実機モードに切り替える.  
:arrow_heading_up: 返り値:  
　①bool:　モード切り替えの成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.ForceSensor.setMode(SIM_MODE)  # シミュレーションモードに切り替え
para.ForceSensor.setMode(REAL_MODE)  # 実機モードに切り替え
```
</details><br><br>

+ **getMode()**  
力覚センサの現在のモードを取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①enum OperatingMode:　モード.  
　　・OperatingMode.SIM_MODE:　シミュレーションモード.  
　　・OperatingMode.REAL_MODE:　実機モード.  
　　・OperatingMode.INVALID_MODE:　無効なモード.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.ForceSensor.setMode(SIM_MODE)
para.ForceSensor.getMode()
```
</details><br><br>

+ **getForce()**  
力覚センサの全ての軸に対する力[N]・モーメント[Nm]の値を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　力覚値取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②list:　各力覚値が格納されたリスト.（[Fx,Fy,Fz,Mx,My,Mz]）    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.ForceSensor.realModeReady()
para.ForceSensor.setMode(REAL_MODE)
is_successful, force = para.ForceSensor.getForce()
if is_successful:
    print(force)
```
</details><br><br>

+ **setForceLimit($`\textcolor{mediumblue}{\text{list}}`$ force_limit)**  
力覚上限値を設定する.  
:arrow_forward: 引数:  
　①list force_limit:　力覚上限値([N][Nm])を格納したリスト.（[Fx_min,Fx_max,Fy_min,Fy_max,Fz_min,Fz_max,Mx_min,Mx_max,My_min,My_max,Mz_min,Mz_max]）  
:arrow_heading_up: 返り値:  
　①bool:　力覚上限値設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.ForceSensor.realModeReady()
para.ForceSensor.setMode(REAL_MODE)
forces = para.ForceSensor.setForceLimit([-500, 500, -500, 500, -500, 500, -4, 4, -4, 4, -4, 4])
```
</details><br><br>

+ **setRelativeForceLimit($`\textcolor{mediumblue}{\text{list}}`$ relative_force_limit)**  
現在の力覚値からの相対量を入力として力覚上限値を設定する.  
:arrow_forward: 引数:  
　①list relative_force_limit:　相対力覚上限値([N][Nm])を格納したリスト.（[d_Fx,d_Fy,d_Fz,d_Mx,d_My,d_Mz]）  
:arrow_heading_up: 返り値:  
　①bool:　力覚上限値設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.ForceSensor.realModeReady()
para.ForceSensor.setMode(REAL_MODE)
forces = para.ForceSensor.setRelativeForceLimit([20, 20, 20, 1, 1, 1])
```
</details><br><br>

## <a name = "anchor1_3">Gripper Module</a>
+ **realModeReady()**  
グリッパーとの通信状態を確認する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　通信状態確認の結果.  
　　・True:　通信可.  
　　・False:　通信不可.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Gripper.realModeReady()
```
</details><br><br>

+ **setMode($`\textcolor{mediumblue}{\text{enum}}`$ operating_mode)**  
グリッパーのモードを指定したモードに切り替える.  
:arrow_forward: 引数:  
　①enum OperatingMode operating_mode:　切り替えるモード.  
　　・SIM_MODE:　シミュレーションモードに切り替える.  
　　・REAL_MODE:　実機モードに切り替える.  
:arrow_heading_up: 返り値:  
　①bool:　モード切り替えの成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Gripper.setMode(SIM_MODE)  # シミュレーションモードに切り替え
para.Gripper.setMode(REAL_MODE)  # 実機モードに切り替え
```
</details><br><br>

+ **getMode()**  
グリッパーの現在のモードを取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①enum OperatingMode:　モード.  
　　・OperatingMode.SIM_MODE:　シミュレーションモード.  
　　・OperatingMode.REAL_MODE:　実機モード.  
　　・OperatingMode.INVALID_MODE:　無効なモード.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Gripper.setMode(SIM_MODE)
para.Gripper.getMode()
```
</details><br><br>

+ **moveGripper($`\textcolor{mediumblue}{\text{string}}`$ order, $`\textcolor{mediumblue}{\text{list}}`$ values)**  
グリッパーを指定したオーダー通りに動かす.  
:arrow_forward: 引数:  
　①string order:　文字列型のオーダー.  
　②list values:　グリッパーの開き幅，電流値，速度などを指定する.  
:arrow_heading_up: 返り値:  
　①bool:　グリッパー動作の成否.  
　　・True:　成功.  
　　・False:　失敗.     

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Gripper.realModeReady()
para.Gripper.setMode(REAL_MODE)
para.Gripper.moveGripper("open", [0])  # パラレルグリッパを最大まで開く
para.Gripper.moveGripper("open_width", [50])  # パラレルグリッパを50mm開く
para.Gripper.moveGripper("speed_init", [20])  # パラレルグリッパをリセットしてから20mm開く
para.Gripper.moveGripper("close", [200])  # パラレルグリッパを200pwmで閉じる
para.Gripper.moveGripper("close_low", [0])  # パラレルグリッパを弱め力（120pwm）で閉じる
para.Gripper.moveGripper("close_middle", [0])  # パラレルグリッパを中くらいの力（300pwm）で閉じる
para.Gripper.moveGripper("close_high", [0])  # パラレルグリッパを強めの力（350pwm）で閉じる
para.Gripper.moveGripper("grasp_by_current", [1.0])  # パラレルグリッパを1.0Aで閉じる paraなら0.1~1.7,paraSなら0.7~4.0の間
para.Gripper.moveGripper("restart", [0])  # グリッパ再起動
para.Gripper.moveGripper("servo_off", [0])  # グリッパの力を抜く
paraS.Gripper.moveGripper("alt_tools_rotate", [2048])  # 追加ツールの回転(ポジション値，半回転)
paraS.Gripper.moveGripper("alt_tools_sensor_detect", [])  # センサが反応するまで回転
paraS.Gripper.moveGripper("alt_tools_sensor_undetect", [])  # センサが反応しなくなるまで回転

chuck = JaksInterface.createJaksInterface("/gp7_chuck/", "gp7_chucktergripper")
chuck.Gripper.realModeReady()
chuck.Gripper.setMode(REAL_MODE)
chuck.moveGripper("open", [30]) # シャッターグリッパを30*2.69[mA]で開く(電流制御)
chuck.moveGripper("move", [30]) # シャッターグリッパを30*2.69[mA]で閉じる(電流制御)
chuck.moveGripper("rotate", [30]) # シャッターグリッパを30[rpm]で回転させる(速度制御)
chuck.moveGripper("keep", [0]) # シャッターグリッパの回転を止める
```
</details><br><br>

## <a name = "anchor1_4">Camera Module</a>
+ **realModeReady()**  
カメラとの通信状態を確認する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　通信状態確認の結果.  
　　・True:　通信可.  
　　・False:　通信不可.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.realModeReady()
```
</details><br><br>

+ **setMode($`\textcolor{mediumblue}{\text{enum}}`$ operating_mode)**  
カメラのモードを指定したモードに切り替える.  
:arrow_forward: 引数:  
　①enum OperatingMode operating_mode:　切り替えるモード.  
　　・SIM_MODE:　シミュレーションモードに切り替える.  
　　・REAL_MODE:　実機モードに切り替える.  
:arrow_heading_up: 返り値:
　①bool:　モード切り替えの成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.setMode(SIM_MODE)  # シミュレーションモードに切り替え
para.Camera.setMode(REAL_MODE)  # 実機モードに切り替え
```
</details><br><br>

+ **getMode()**  
カメラの現在のモードを取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①enum OperatingMode:　モード.  
　　・OperatingMode.SIM_MODE:　シミュレーションモード.  
　　・OperatingMode.REAL_MODE:　実機モード.  
　　・OperatingMode.INVALID_MODE:　無効なモード.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.setMode(SIM_MODE)
para.Camera.getMode()
```
</details><br><br>

+ **getImage($`\textcolor{mediumblue}{\text{string}}`$ image_type)**  
カメラ画像を取得する.  
**GetCameraImage**と**GetCameraDepth**,**GetCameraInfrared**の統合版関数.これらの関数は非推奨となります.  
:arrow_forward: 引数:  
　①string image_type:　カラー画像"color"か深度画像"depth",深度画像のカラー化"depth_color"を指定する.  
:arrow_heading_up: 返り値:  
　①bool:　カメラ画像取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②array:　カメラ画像.  
　③array:　カメラ内部パラメータ行列.  
　④array:　レンズ歪み係数.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
import cv2

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.realModeReady()
para.Camera.setMode(REAL_MODE)
is_successful, img, K_mtx, dist_coef = para.Camera.getImage("color") # カラー画像
is_successful, img_depth, K_mtx, dist_coef = para.Camera.getImage("depth") # デプス画像
is_successful, img_depth_color, K_mtx, dist_coef = para.Camera.getImage("depth_color") # デプスのカラー化画像
if is_successful:
    cv2.imwrite("/home/robotlab/para_sample_image.png", img)
    cv2.imwrite("/home/robotlab/para_sample_depth.png", img_depth)
    cv2.imwrite("/home/robotlab/para_sample_depth_color.png", img_depth_color)
```
</details><br><br>

+ **getCameraDepthValue($`\textcolor{mediumblue}{\text{int}}`$ x, $`\textcolor{mediumblue}{\text{int}}`$ y)**  
指定したピクセルのdepth値を取得する．デフォルトで画像中央のdepth値を取得できる．  
:arrow_forward: 引数:  
　①int x:　画像座標系の座標x(0\~1280)．デフォルトは640  
　②int y:　画像座標系の座標x(0\~720)．デフォルトは360  
:arrow_heading_up: 返り値:  
　①bool:　depth値取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②float:　depth値

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
import cv2

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.realModeReady()
para.Camera.setMode(REAL_MODE)
is_successful, depth = para.Camera.getCameraDepthValue()
if is_successful:
    print(depth)
```
</details><br><br>

+ **getDepthArray($`\textcolor{mediumblue}{\text{int}}`$ ltx, $`\textcolor{mediumblue}{\text{int}}`$ lty, $`\textcolor{mediumblue}{\text{int}}`$ rbx, $`\textcolor{mediumblue}{\text{int}}`$ rby)**  
指定した範囲のdepth配列を取得する．  
:arrow_forward: 引数:  
　①int ltx:　画像座標系の左上座標x(0\~1280)．  
　②int lty:　画像座標系の左上座標y(0\~720)．  
　③int rbx:　画像座標系の右下座標x(0\~1280)．  
　④int rby:　画像座標系の右下座標y(0\~720)．  
:arrow_heading_up: 返り値:  
　①bool:　depth値取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②array<float>:　depth値の配列

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
import cv2

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.realModeReady()
para.Camera.setMode(REAL_MODE)
is_successful, depth = para.Camera.getDepthArray(100, 150, 200, 250)
if is_successful:
    print(depth)
```
</details><br><br>

+ **changeDepthFilter($`\textcolor{mediumblue}{\text{int}}`$ filter_mode)**  
depthの穴埋めフィルタを設定する.     
:arrow_forward: 引数:  
　①int filter_mode:　設定するフィルタ.  
　　・-1:　フィルタの無効化.  
　　・0:　左のピクセルで穴埋め.   
　　・1:　周囲のピクセル値で最も遠い値で穴埋め.   
　　・2:　周囲のピクセル値で最も近い値で穴埋め.   
:arrow_heading_up: 返り値:  
　①bool:　カメラパラメータ設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.realModeReady()
para.Camera.setMode(REAL_MODE)
para.Camera.changeDepthFilter(-1)  # 無効化
para.Camera.changeDepthFilter(1)  # デフォルトのフィルタ
```
</details><br><br>

## <a name = "anchor1_5">GP7 Module</a>
+ **realModeReady()**  
ロボットとの通信状態を確認する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　通信状態確認の結果.  
　　・True:　通信可.  
　　・False:　通信不可.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
```
</details><br><br>

+ **setMode($`\textcolor{mediumblue}{\text{enum}}`$ operating_mode)**  
ロボットのモードを指定したモードに切り替える.  
:arrow_forward: 引数:  
　①enum OperatingMode operating_mode:　切り替えるモード.  
　　・SIM_MODE:　シミュレーションモードに切り替える.  
　　・REAL_MODE:　実機モードに切り替える.  
:arrow_heading_up: 返り値:
　①bool:　モード切り替えの成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)  # シミュレーションモードに切り替え
para.GP7.setMode(REAL_MODE)  # 実機モードに切り替え
```
</details><br><br>

+ **getMode()**  
ロボットの現在のモードを取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①enum OperatingMode:　モード.  
　　・OperatingMode.SIM_MODE:　シミュレーションモード.  
　　・OperatingMode.REAL_MODE:　実機モード.  
　　・OperatingMode.INVALID_MODE:　無効なモード.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.GP7.getMode()
```
</details><br><br>

+ **setServoState($`\textcolor{mediumblue}{\text{bool}}`$ servo_state)**  
サーボ状態の切り替えを行う.  
:arrow_forward: 引数:  
　①bool servo_state:　サーボ状態.  
　　・True:　サーボON.  
　　・False:　サーボOFF.  
:arrow_heading_up: 返り値:  
　①bool:　サーボ切り替えの成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.setServoState(True)  # サーボオン
para.GP7.setServoState(False)  # サーボオフ
```
</details><br><br>

+ **getServoState()**  
サーボ状態を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　サーボ状態取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　①bool:　サーボ状態.  
　　・True:　サーボON.  
　　・False:　サーボOFF.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.setServoState(True)
para.GP7.getServoState()
```
</details><br><br>

+ **getJointAngles()**  
実機の各関節角度を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　各関節角度取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②list:　各関節角度が格納されたリスト.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.getJointAngles()
```
</details><br><br>

+ **setServoPowerLimit($`\textcolor{mediumblue}{\text{int}}`$ servo_power)**  
サーボパワーの上限値を設定する.　デフォルトのサーボパワー上限値は10[%].  
:arrow_forward: 引数:  
　①int servo_power:　サーボパワー上限値.  
:arrow_heading_up: 返り値:  
　①bool:　サーボパワー上限値設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.setServoPowerLimit(15)
```
</details><br><br>

+ **getServoPowerLimit()**  
サーボパワーの上限値を取得する.  
　なし.  
:arrow_heading_up: 返り値:  
　①int:　サーボパワー上限値.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.getServoPowerLimit()
```
</details><br><br>

+ **setSpeedLimit($`\textcolor{mediumblue}{\text{float}}`$ speed)**  
スピードの上限値を設定する.　デフォルトのスピード上限値は0.3[m/s].  
:arrow_forward: 引数:  
　①float speed:　スピード上限値.  
:arrow_heading_up: 返り値:  
　①bool:　スピード上限値設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.setSpeedLimit(0.35)
```
</details><br><br>

+ **getSpeedLimit()**  
スピードの上限値を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①float:　スピード上限値.    

<details><summary>サンプルコード</summary>

```python  
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.getSpeedLimit()
```
</details><br><br>

+ **stopMotion($`\textcolor{mediumblue}{\text{float}}`$ wait_time = 0)**  
ロボットの動作を停止する.  
:arrow_forward: 引数:  
    　① wait_time 指定した時間後に停止する.  
:arrow_heading_up: 返り値:  
    　① bool: 停止の成否.

<details><summary>サンプルコード</summary>

```python  
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)

para.moveJ(1, [0, -30, -30, 0, -90, 90], [20, 20, 20, 1, 1, 1], True, True)
para.GP7.stopMotion() # 即停止
```

</details><br><br>

## <a name = "anchor1_6">干渉環境設定</a>
+ **setEnvironment($`\textcolor{mediumblue}{\text{string}}`$ body_item_name)**  
指定したオブジェクトを干渉環境にセットする.  
:arrow_forward: 引数:  
　①string body_item_name:　干渉環境にセットするオブジェクト名.  
:arrow_heading_up: 返り値:  
　①bool:　干渉環境設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

collision_controller = CollisionController()  # インスタンス作成
collision_controller.setEnvironment("gp7_parallelgripper")
```
</details><br><br>

+ **setEnvironment()**  
チェックのついた全てのオブジェクトを干渉環境にセットする.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　なし.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

collision_controller = CollisionController()  # インスタンス作成
collision_controller.setEnvironment()
```
</details><br><br>

+ **removeEnvironment($`\textcolor{mediumblue}{\text{string}}`$ body_item_name)**  
指定したオブジェクトを干渉環境から取り除く.  
:arrow_forward: 引数:  
　①string body_item_name:　干渉環境から取り除くオブジェクト名.  
:arrow_heading_up: 返り値:  
　①bool:　干渉環境設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

collision_controller = CollisionController()  # インスタンス作成
collision_controller.setEnvironment("gp7_parallelgripper")
collision_controller.removeEnvironment("gp7_parallelgripper")
```
</details><br><br>

+ **removeEnvironment()**  
チェックのついた全てのオブジェクトを干渉環境から取り除く.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　なし.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

collision_controller = CollisionController()  # インスタンス作成
collision_controller.setEnvironment()
collision_controller.removeEnvironment()
```
</details><br><br>

+ **getBodyItemEnv()**  
干渉環境オブジェクトを取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①list:　干渉環境オブジェクト名の配列.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

collision_controller = CollisionController()  # インスタンス作成
collision_controller.setEnvironment()
collision_controller.getBodyItemEnv()
```
</details><br><br>

## <a name = "anchor1_7">ロボット動作指令</a>
+ **moveJ($`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{list}}`$ joint_angles, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces, $`\textcolor{mediumblue}{\text{bool}}`$ is_wait, $`\textcolor{mediumblue}{\text{bool}}`$ check_coll)**  
ロボットを指定した関節角度に移動させる.  
:arrow_forward: 引数:  
　①int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　②list joint_angles:　関節角度の配列.　第１関節から[q1,q2,...q6]の順に指定する.　単位は[deg].  
　③list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　④bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑤bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.moveJ(1, [0, -30, -30, 0, -90, 90], [20, 20, 20, 1, 1, 1], True, True)
```
</details><br><br>

+ **moveL($`\textcolor{mediumblue}{\text{float}}`$ speed, $`\textcolor{mediumblue}{\text{list}}`$ coordinates, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces, $`\textcolor{mediumblue}{\text{bool}}`$ is_wait, $`\textcolor{mediumblue}{\text{bool}}`$ check_coll)**  
ロボットの姿勢を変えずに，J6の先端(YRC_PALM)を指定した座標に移動させる.  
:arrow_forward: 引数:  
　①float speed:　動作スピードを決める値.　単位は[m/s].　上限値(デフォルト)は0.3[m/s].  
　②list coordinates:　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　③list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　④bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑤bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.moveL(0.05, [1.05, 0.425, 0.5], [20, 20, 20, 1, 1, 1], True, True)
```
</details><br><br>

+ **movePR($`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{list}}`$ p, $`\textcolor{mediumblue}{\text{list}}`$ R, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces, $`\textcolor{mediumblue}{\text{bool}}`$ is_wait, $`\textcolor{mediumblue}{\text{bool}}`$ check_coll)**  
ロボットを指定した位置・姿勢に移動させる. grasp-plaginの逆運動学を解く機能を利用している.　手先(palm)を基準として逆運動学を解いている.  
:arrow_forward: 引数:  
　①int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　②list p:　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　③list R:　（３×３）配列の回転行列.  
　④list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
p = [1.0675, 0.425, 0.3156]
R = [[0, 0, -1],[0, -1, 0],[-1, 0, 0]]
para.movePR(1, p, R, [10, 10, 10, 1, 1, 1], True, True)
```
</details><br><br>

+ **moveGrasp($`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{string}}`$ target_item_name, $`\textcolor{mediumblue}{\text{list}}`$ offset, $`\textcolor{mediumblue}{\text{int}}`$ grasp_id, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces, $`\textcolor{mediumblue}{\text{bool}}`$ is_wait,  
　　　　　　$`\textcolor{mediumblue}{\text{bool}}`$ check_coll)**  
指定したオブジェクトに対して，あらかじめ保存した把持パターンを元に移動する.  
:arrow_forward: 引数:  
　①int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　②string target_item_name:　対象となるオブジェクト.　choreonoid上におけるオブジェクト名を入力する.  
　③list offset:　指定した把持パターンからのオフセット距離.　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　④int grasp_id:　把持パターンを指定する.　-1を指定すると自動で把持パターンが選ばれ実行される.  
　⑤list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　⑥bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑦bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.moveGrasp(1, "belt", [0, 0, 0.05], 0, [20, 20, 20, 1, 1, 1], True, True)
```
</details><br><br>


## <a name = "anchor1_8">その他</a>
+ **getGraspJointAngles($`\textcolor{mediumblue}{\text{string}}`$ target_item_name, $`\textcolor{mediumblue}{\text{int}}`$ grasp_id)**  
把持パターンを解いたときの各関節角度を取得する.  
:arrow_forward: 引数:  
　①string target_item_name:　対象となるオブジェクト.　choreonoid上におけるオブジェクト名を入力する.  
　②int grasp_id:　把持パターンを指定する.　-1を指定すると自動で把持パターンが選ばれ実行される.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②list:　把持パターンを解いたときの関節角度の配列.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
is_successful, joint_angles = para.getGraspJointAngles("belt", 0)
if is_successful:
    print(joint_angles)
```
</details><br><br>

+ **setIKCenter()**  
GP7のモードがREAL_MODEの場合:　逆運動学を解くための初期値を現在の実機ロボットの関節角度に設定する.  
GP7のモードがSIM_MODEの場合:　逆運動学を解くための初期値を現在のロボットモデルの関節角度に設定する.  
逆運動学を解けない，または望まない解が出る場合に理想的な解の周辺に設定すると良い.  
デフォルトの値は[0, -30, -30, 0, -90, 0]（deg）.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.setIKCenter()
```
</details><br><br>

+ **setIKCenter($`\textcolor{mediumblue}{\text{list}}`$ q)**  
逆運動学を解くための初期値を指定した関節角度[deg]に設定する.  
逆運動学を解けない，または望まない解が出る場合に理想的な解の周辺に設定すると良い.  
デフォルトの値は[0, -30, -30, 0, -90, 0]（deg）.  
:arrow_forward: 引数:  
　①list q:　逆運動学の初期値とする関節角度.  
:arrow_heading_up: 返り値:  
　①bool:　成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.setIKCenter([0, -30, -30, 0, -90, 90])
```
</details><br><br>

+ **getIKCenter()**  
逆運動学を解くための初期値を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①list:　逆運動学を解くための初期値となる関節角度の配列.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.getIKCenter()
```
</details><br><br>

+ **getModelJointAngles()**  
シミュレーション上のロボットモデルの各関節角度を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①list:　関節角度の配列.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.getModelJointAngles()
```
</details><br><br>

+ **getJointAngles()**  
GP7のモードがREAL_MODEの場合:　実機ロボットの各関節角度を取得する.  
GP7のモードがSIM_MODEの場合:　ロボットモデルの各関節角度を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　各関節角度取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②list:　関節角度の配列.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
is_successful, joint_angles = para.getJointAngles()
if is_successful:
    print(joint_angles)
```
</details><br><br>

+ **getModelPR($`\textcolor{mediumblue}{\text{string}}`$ joint_name="")**  
シミュレーション上のロボットモデルの指定した関節の位置・姿勢を取得する.  
:arrow_forward: 引数:  
　①string joint_name="":　関節の名前.　デフォルトは手先(FINGERTIP).  
:arrow_heading_up: 返り値:  
　①list:　指定した関節の位置.  
　②list:　指定した関節の姿勢.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
p, R = para.getModelPR()  # 手先の位置・姿勢を取得する
print(p)
print(R)
p_camera, R_camera = para.getModelPR("CAMERA")  # カメラジョイントの位置・姿勢を取得する
print(p_camera)
print(R_camera)
```
</details><br><br>

+ **getPR($`\textcolor{mediumblue}{\text{string}}`$ joint_name="")**  
GP7のモードがREAL_MODEの場合:　実機ロボットの指定した関節の位置・姿勢を取得する.  
GP7のモードがSIM_MODEの場合:　ロボットモデルの指定した関節の位置・姿勢を取得する.  
:arrow_forward: 引数:  
　①string joint_name="":　関節の名前.　デフォルトは手先(FINGERTIP).  
:arrow_heading_up: 返り値:  
　①bool:　位置・姿勢取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②list:　指定した関節の位置.  
　③list:　指定した関節の姿勢.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
is_successful, p, R = para.getPR()  # 手先の位置・姿勢を取得する
if is_successful:
    print(p)
    print(R)
is_successful, p_camera, R_camera = para.getPR("CAMERA")  # カメラジョイントの位置・姿勢を取得する
if is_successful:
    print(p_camera)
    print(R_camera)
```
</details><br><br>

+ **rosNameSpace()**  
ros名前空間名を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①string:　ros名前空間名.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.rosNameSpace()
```
</details><br><br>

## <a name = "anchor1_9">WRS2025治具関連</a>

+ **moveConveyor($`\textcolor{mediumblue}{\text{string}}`$ order)**  
コンベアベルトを動かす指令を送る.  
:arrow_forward: 引数:  
　①String order: 　コンベアベルトの動作指令.    
　　 1. start:      コンベアベルトを動かす.  
　　 2. stop:       コンベアベルトを止める.  
　　 3. forward:    コンベア回転方向を前進に設定.  
　　 4. backward:   コンベア回転方向を後退に設定.  
　　 5. es:         緊急停止.  
:arrow_heading_up: 返り値:  
　①bool:　指令送信の成否.  
　　・True:　成功.  
　　・False:　失敗.  

<details><summary>サンプルコード</summary>

```python  
from cnoid.JaksInterface import *  

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")  
para.Conveyor.RealModeReady()
para.Conveyor.setMode(REAL_MODE)

para.Conveyor.moveConveyor("forward") # コンベア回転方向を前進に設定(まだ動かない)  
para.Conveyor.moveConveyor("start") # コンベアベルトはここで動く  

para.Conveyor.moveConveyor("stop") # コンベアベルトを止める  

```
</details><br><br>

+ **getConveyorState()**  
コンベアベルトの状態を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①string:　コンベアベルトの状態.  
　　 1. STOP : コンベアベルトが停止  
　　 2. MOVE_FORWARD : コンベアベルトが前進中  
　　 3. MOVE_BACKWARD : コンベアベルトが後退中  

<details><summary>サンプルコード</summary>

```python  
from cnoid.JaksInterface import *  

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")  
para.Conveyor.RealModeReady()
para.Conveyor.setMode(REAL_MODE)

print(para.Conveyor.getConveyorState())

```
</details><br><br>

+ **moveJig($`\textcolor{mediumblue}{\text{string}}`$ order)**  
カートン組み立て治具を動かす指令を送る.  releaseの初期値は起動した時点の位置．  
:arrow_forward: 引数:  
　①String order: 　カートン組み立て治具の動作指令.    
　　 1. reboot:      再起動.  
　　 3. assembly:    組み立てる.  
　　 4. release:   assemblyする前の位置まで戻る.  
　　 5. servooff:         緊急停止.  
:arrow_heading_up: 返り値:  
　①bool:　指令送信の成否.  
　　・True:　成功.  
　　・False:　失敗.  

<details><summary>サンプルコード</summary>

```python  
from cnoid.JaksInterface import *  

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")  
para.CartonJig.setMode(REAL_MODE)

para.CartonJig.moveJig("assembly")
para.CartonJig.moveJig("release") 


```
</details><br><br>


+ **moveSupplyBox($`\textcolor{mediumblue}{\text{string}}`$ order)**  
供給ボックス固定治具を動かす指令を送る.  
:arrow_forward: 引数:  
　①String order: 　供給ボックス固定治具の動作指令.    
　　 1. push:      ボックスを押し込む．  
　　 2. servooff_supply:      パワーオフ.  
:arrow_heading_up: 返り値:  
　①bool:　指令送信の成否.  
　　・True:　成功.  
　　・False:　失敗.  

<details><summary>サンプルコード</summary>

```python  
from cnoid.JaksInterface import *  

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")  
para.CartonJig.setMode(REAL_MODE)

para.CartonJig.moveSupplyBox("push")
para.CartonJig.moveSupplyBox("servooff_supply") 


```
</details><br><br>

# <a name = "anchor2">Python Motion Module</a>
## <a name = "anchor2_1">ロボット動作指令</a>
+ **moveJ($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{list}}`$ joint_angles, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True,  
　　　　$`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
ロボットを指定した関節角度に移動させる.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③list joint_angles:　関節角度の配列.　第１関節から[q1,q2,...q6]の順に指定する.　単位は[deg].  
　④list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
moveJ(para, 1, [0, -30, -30, 0, -90, 90])
```
</details><br><br>

+ **moveL($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{float}}`$ speed, $`\textcolor{mediumblue}{\text{list}}`$ coordinates, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True,  
　　　　$`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
ロボットの姿勢を変えずに，J6の先端(YRC_PALM)を指定した座標に移動させる.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②float speed:　動作スピードを決める値.　単位は[m/s].　上限値(デフォルト)は0.3[m/s].  
　③list coordinates:　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　④list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
moveL(para, 0.05, [1.05, 0.425, 0.5])
```
</details><br><br>

+ **movePR($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{list}}`$ p, $`\textcolor{mediumblue}{\text{list}}`$ R, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True,  
　　　　　$`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
ロボットを指定した位置・姿勢に移動させる. grasp-plaginの逆運動学を解く機能を利用している.　手先(FINGERTIP)を基準として逆運動学を解いている.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③list p:　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　④list R:　（３×３）配列の回転行列.  
　⑤list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑥bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑦bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
p = [1.0675, 0.425, 0.3156]
R = [[0, 0, -1],[0, -1, 0],[-1, 0, 0]]
movePR(para, 1, p, R)
```
</details><br><br>

+ **moveGrasp($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{string}}`$ target_item_name, $`\textcolor{mediumblue}{\text{list}}`$ offset=[0, 0, 0], $`\textcolor{mediumblue}{\text{int}}`$ grasp_id=-1,  
　　　　　　$`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True, $`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
指定したオブジェクトに対して，あらかじめ保存した把持パターンを元に移動する.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③string target_item_name:　対象となるオブジェクト.　choreonoid上におけるオブジェクト名を入力する.  
　④list offset:　指定した把持パターンからのオフセット距離.　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　⑤int grasp_id:　把持パターンを指定する.　デフォルト(-1)の場合，自動で把持パターンが選ばれ実行される.　  
　⑥list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑦bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑧bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
moveGrasp(para, 1, "belt", offset=[0, 0, 0.05], grasp_id=0)
```
</details><br><br>

+ **moveGraspByIKCenters($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{string}}`$ target_item_name, $`\textcolor{mediumblue}{\text{list}}`$ offset=[0, 0, 0],  
　　　　　　　　　　　　$`\textcolor{mediumblue}{\text{int}}`$ grasp_id=-1, $`\textcolor{mediumblue}{\text{list}}`$ ik_centers=[], $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True,  
　　　　　　　　　　　　$`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
パーツの姿勢が未知の場合に，失敗せずmoveGraspを行うための関数.　複数の関節角度を逆運動学を解くための初期値としてGraspPatternをトライし，最初にJ4がひっくり返らずに成功した初期値でmoveGraspを行う.　offsetはz軸のみ安全，他の軸は保証しない.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③string target_item_name:　対象となるオブジェクト.　choreonoid上におけるオブジェクト名を入力する.  
　④list offset:　指定した把持パターンからのオフセット距離.　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　⑤int grasp_id:　把持パターンを指定する.　デフォルト(-1)の場合，自動で把持パターンが選ばれ実行される.　  
　⑥list ik_centers: 逆運動学を解くための初期値候補を内包したリスト.  
　⑦list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑧bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑨bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
ik_centers = [[0, -30, -30, 0, -90, 0], [0, -30, -30, 0, -90, 90], [0, -30, -30, 0, -90, -90]]
moveGraspByIKCenters(para, 1, "belt", offset=[0, 0, 0.05], grasp_id=0, ik_centers=ik_centers)
```
</details><br><br>

+ **moveRelative($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{float}}`$ speed, $`\textcolor{mediumblue}{\text{list}}`$ target_vector, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True,  
　　　　　　　$`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
ロボットの現在位置からの相対座標(ワールド座標系)を指定して移動させる.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②float speed:　動作スピードを決める値.　単位は[m/s].　上限値(デフォルト)は0.3[m/s].  
　③list target_vector:　現在位置からの相対座標.（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　④list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
moveRelative(para, 0.05, [0, 0, 0.1])
```
</details><br><br>

+ **movePose($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{float}}`$ theta, $`\textcolor{mediumblue}{\text{string}}`$ rotate_axis, $`\textcolor{mediumblue}{\text{list}}`$ palm_axis_offset=[0, 0, 0],  
　　　　　　$`\textcolor{mediumblue}{\text{list}}`$ palm_offset=[0, 0, 0], $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
ワールド座標系の軸を回転軸として，指定した角度に達するまで徐々にロボットを回転動作させる.　姿勢も変化する.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③float theta:　回転角度.　単位は[deg].  
　④string rotate_axis:　ワールド座標系の軸("x","y","z")のいずれかを指定する.  
　⑤list palm_axis_offset:　回転軸の手先からのオフセット量.（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑥list palm_offset:　回転中の手先のオフセット量.　（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑦list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑧bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
movePose(para, 1, theta=90, rotate_axis="x", palm_axis_offset=[0.2, 0, 0], palm_offset=[0, 0, 0.1])
```
</details><br><br>

+ **moveCircle($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{float}}`$ theta, $`\textcolor{mediumblue}{\text{string}}`$ rotate_axis, $`\textcolor{mediumblue}{\text{list}}`$ palm_axis_offset=[0, 0, 0],  
　　　　　　$`\textcolor{mediumblue}{\text{list}}`$ palm_offset=[0, 0, 0], $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
ワールド座標系の軸を回転軸として，指定した角度に達するまで徐々にロボットを回転動作させる.　姿勢は変化しない.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③float theta:　回転角度.　単位は[deg].  
　④string rotate_axis:　ワールド座標系の軸("x","y","z")のいずれかを指定する.  
　⑤list palm_axis_offset:　回転軸の手先からのオフセット量.（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑥list palm_offset:　回転中の手先のオフセット量.　（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑦list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑧bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
moveCircle(para, 1, theta=90, rotate_axis="x", palm_axis_offset=[0.2, 0, 0], palm_offset=[0, 0, 0.1])
```
</details><br><br>

+ **translationMoveAtPalm($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{float}}`$ speed, $`\textcolor{mediumblue}{\text{list}}`$ palm_diff, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True,  
　　　　　　　　　　　　$`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
ロボットの現在位置からの相対座標(ハンド(YRC_PALM)座標系)を指定して移動させる.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②float speed:　動作スピードを決める値.　単位は[m/s].　上限値(デフォルト)は0.3[m/s].  
　③list palm_diff:　現在位置からの相対座標.（１×３）配列のハンド座標系[x,y,z].　単位は[m].  
　④list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
translationMoveAtPalm(para, 0.05, [0.1, 0, 0])
```
</details><br><br>

+ **rotationMoveAtPalm($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{list}}`$ euler, $`\textcolor{mediumblue}{\text{list}}`$ axis_offset=[0, 0, 0],  
　　　　　　　　　　　$`\textcolor{mediumblue}{\text{list}}`$ palm_offset=[0, 0, 0], $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ is_wait=True, $`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
手先座標系の軸を回転軸として，指定した角度だけロボットを回転動作させる.　 回転軌道の補間を行わない． 
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③list euler:　回転角度.　（１×３）配列の手先座標系[x軸周り,y軸回り,z軸回り].　単位は[deg].  
　④list axis_offset:　回転軸の手先からのオフセット量.（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑤list palm_offset:　手先のオフセット量.　（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑥list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑦bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑧bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
rotationMoveAtPalm(para, 1, euler=[0, 0, 45], axis_offset=[0.02, 0, 0], palm_offset=[0, 0, 0])
```
</details><br><br>

+ **movePoseAtPalm($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{list}}`$ euler, $`\textcolor{mediumblue}{\text{list}}`$ axis_offset=[0, 0, 0],  
　　　　　　　　　$`\textcolor{mediumblue}{\text{list}}`$ palm_offset=[0, 0, 0], $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
手先座標系の軸を回転軸として，指定した角度に達するまで徐々にロボットを回転動作させる.　姿勢も変化する.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③list euler:　回転角度.　（１×３）配列の手先座標系[x軸周り,y軸回り,z軸回り].　単位は[deg].  
　④list axis_offset:　回転軸の手先からのオフセット量.（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑤list palm_offset:　回転中の手先のオフセット量.　（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑥list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑦bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
movePoseAtPalm(para, 1, euler=[0, 0, 90], axis_offset=[0.2, 0, 0], palm_offset=[0, 0, 0.1])
```
</details><br><br>

+ **moveCircleAtPalm($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{list}}`$ euler, $`\textcolor{mediumblue}{\text{list}}`$ axis_offset=[0, 0, 0],  
　　　　　　　　　　$`\textcolor{mediumblue}{\text{list}}`$ palm_offset=[0, 0, 0], $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces=[], $`\textcolor{mediumblue}{\text{bool}}`$ check_coll=True)**  
手先座標系の軸を回転軸として，指定した角度に達するまで徐々にロボットを回転動作させる.　姿勢は変化しない.  
:arrow_forward: 引数:  
　①JaksInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　値が大きいほど動作スピードが上がる.　上限値(デフォルト)は10[%].  
　③list euler:　回転角度.　（１×３）配列の手先座標系[x軸周り,y軸回り,z軸回り].　単位は[deg].  
　④list axis_offset:　回転軸の手先からのオフセット量.（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑤list palm_offset:　回転中の手先のオフセット量.　（１×３）配列の手先座標系[x,y,z].　単位は[m].  
　⑥list thresh_forces:　現在の力覚値からの相対量を指定する.　相対分を足した/引いた力覚値が力覚上限値となる.  
　　　　　　　　　　　x軸方向の力から[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメント[Nm].  
　　　　　　　　　　　デフォルトの値が存在する.  
　⑦bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from MotionModule import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(REAL_MODE)
moveCircleAtPalm(para, 1, euler=[0, 0, 90], axis_offset=[0.1, 0, 0], palm_offset=[0, 0, 0.05])
```
</details><br><br>


## <a name = "anchor2_2">IRGripper指令</a>
+ **IRGripper($`\textcolor{mediumblue}{\text{JaksInterface}}`$ chuck, $`\textcolor{mediumblue}{\text{string}}`$ command, $`\textcolor{mediumblue}{\text{boolean}}`$ direction, $`\textcolor{mediumblue}{\text{int}}`$ speed, $`\textcolor{mediumblue}{\text{int}}`$ width)**  
無限回転グリッパ(IRGripper)の諸機能を使用する．  
:arrow_forward: 引数:  
　①JaksInterface chuck:　IRGripperのロボットインターフェース.  
　②String command: IRGripperに送信する指令．大文字小文字は区別しない．  
　　 1. Open/Close: グリッパの指の開閉．どちらを使用しても機能は同じ．  
　　 2. Grasp:      指が物体に衝突して停止するまで閉める．  
　　 3. Reset:      指の開き幅とエンコーダ値をリセットする．7の後に使用推奨．  
　　 4. Keep:       指の開き幅を固定する．  
　　 5. IR:         掌部の無限回転．  
　　 6. Stop_ir:    グリッパの高速無限回転停止．(5)のIRを止めるのに使用．  
　　 7. rotate:     掌の角度指定回転．  
　　 8. EmergencyStop: グリッパの緊急停止．  
　　 9. Reboot:     モータの再起動．
　　 10. center:    指の中心位置で把持する． 
　　 11. initpospalm:掌の位置を初期化する    
　③boolean direction: 5，7で使用．グリッパの回転方向．TrueでCW回転，FalseでCCW回転．デフォルトはTrue  
　④int speed: 5で使用．グリッパの回転速度を0\~100で指定．デフォルトは100  
　⑤int width: 1,7で使用．指の開閉幅を0\~100で指定．0が閉じきり，100が全開．  
:arrow_heading_up: 返り値:  
　①boolean:　動作の成否.  
　　・True:　成功．  
　　・False:　失敗.(コマンドのタイポ含む)  

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/RobotCompetition/Sample/scripts/SampleModule/"
sys.path.append(python_module_path)
from Sub_MotionModule import *

chuck = JaksInterface.createJaksInterface("/gp7_chuck/", "gp7_chuckgripper")
chuck.IRChuck.setMode(REAL_MODE)

IRGripper(chuck, "open", width = 40) # グリッパの開閉
IRGripper(chuck, "close", width = 100) # これでも全開する
IRGripper(chuck, "grasp") #把持
IRGripper(chuck, "center", width = 30) # 一度把持し，30度回転してもう一度把持(中心位置で把持
IRGripper(chuck, "keep") #指の位置固定

IRGripper(chuck, "ir", speed = 80) # グリッパのCW方向高速無限回転
IRGripper(chuck, "stop_ir") # 無限回転停止

IRGripper(chuck, "initpospalm", width = 30) # 掌を定位置に戻し指の開き幅を30にする
IRGripper(chuck, "rotate", direction = True, width = 30) # 掌のCW方向30度回転
IRGripper(chuck, "reset", width = 10) # 指の開き幅とエンコーダ値をリセットし，開き幅を10にする

IRGripper(chuck, "eMeRGencYsTOp") # 緊急停止 大小文字を区別しないのでこれでもOK
```
</details><br><br>

## <a name = "anchor2_3">ビジョンシステム</a>
+ **getPartsPositionByYolo($`\textcolor{mediumblue}{\text{JaksInterface}}`$ gp7, $`\textcolor{mediumblue}{\text{string}}`$ yaml_file, $`\textcolor{mediumblue}{\text{string}}`$ parts_name)**  
Yolov7による物体検出を行い，指定した物体の位置やカメラとの相対位置を取得する．  
:arrow_forward: 引数:  
      ①JaksInterface gp7:　ロボットインターフェース．  
      ②string yaml_file:　検出したい部品のyamlファイル名．  
      ③string parts_name:　検出したい部品の名前．   
:arrow_heading_up: 返り値:  
    　①bool:　検出の成否．  
    　　・True:　成功．  
    　　・False:　失敗．  
      ②list:　検出した部品とカメラ中心との相対位置．[x, y]．  
      ③list:　検出した部品の全ての位置．[x1, y1]．　最も近い部品座標をpos[0], pos[1]に格納    
      ④list:　カメラ中心の位置．[x, y]．  

<details><summary>サンプルコード</summary>

```python
from cnoid.JaksInterface import *
from cnoid.Util import *
import sys
topdir = executableTopDirectory
python_module_path = topdir + "/ext/graspPlugin/JaksInterface/python_Module/"
sys.path.append(python_module_path)
from VisualSensing import *

chuck = JaksInterface.createJaksInterface("/gp7_chuck/", "gp7_chuckgripper")
yaml_file = "peg_16_pick.yaml"
parts_name = "peg_16"

getPartsPositionByYolo(chuck, yaml_file, parts_name) 
```
