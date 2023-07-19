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
+ [Python Motion Module](#anchor2)
   + [動作関連](#anchor2_1)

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

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")  # parallelのInterfaceの作成
shut = JaksInterface.createJaksInterface("/gp7_shut/", "gp7_shuttergripper")  # shutterのInterfaceの作成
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

```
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

```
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

```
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
　①list:　各力覚値が格納されたリスト.（[Fx,Fy,Fz,Mx,My,Mz]）    

<details><summary>サンプルコード</summary>

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.ForceSensor.realModeReady()
para.ForceSensor.setMode(REAL_MODE)
para.ForceSensor.getForce()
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

```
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

```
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

```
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

```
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

```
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

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Gripper.realModeReady()
para.Gripper.setMode(REAL_MODE)
para.moveGripper("open", [0])  # パラレルグリッパを最大まで開く
para.moveGripper("open_width", [50])  # パラレルグリッパを50mm開く
para.moveGripper("close", [200])  # パラレルグリッパを200pwmで閉じる
para.moveGripper("close_low", [0])  # パラレルグリッパを弱め力（120pwm）で閉じる
para.moveGripper("close_middle", [0])  # パラレルグリッパを中くらいの力（300pwm）で閉じる
para.moveGripper("close_high", [0])  # パラレルグリッパを強めの力（350pwm）で閉じる

shut = JaksInterface.createJaksInterface("/gp7_shut/", "gp7_shuttergripper")
shut.Gripper.realModeReady()
shut.Gripper.setMode(REAL_MODE)
shut.moveGripper("open", [30]) # シャッターグリッパを30*2.69[mA]で開く(電流制御)
shut.moveGripper("move", [30]) # シャッターグリッパを30*2.69[mA]で閉じる(電流制御)
shut.moveGripper("rotate", [30]) # シャッターグリッパを30[rpm]で回転させる(速度制御)
shut.moveGripper("keep", [0]) # シャッターグリッパの回転を止める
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

```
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

```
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

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.setMode(SIM_MODE)
para.Camera.getMode()
```
</details><br><br>

+ **getCameraImage()**  
カメラ画像を取得する.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①bool:　カメラ画像取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②array:　カメラ画像.  
　③array:　カメラ内部パラメータ行列.  
　④array:　レンズ歪み係数.    

<details><summary>サンプルコード</summary>

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.realModeReady()
para.Camera.setMode(REAL_MODE)
is_successful, img, K_mtx, dist_coef = para.Camera.getCameraImage()
if is_successful:
    cv2.imwrite("/home/robotlab/para_sample_image.png", img)
```
</details><br><br>

+ **setCameraParameter($`\textcolor{mediumblue}{\text{int}}`$ parameter, $`\textcolor{mediumblue}{\text{int}}`$ value)**  
カメラのパラメータを設定する.  
:arrow_forward: 引数:  
　①int parameter:　設定するパラメータ.  
　　・AUTOFOCUS:　オートフォーカスモードの設定.  
　　・FOCAL_LENGTH:　焦点距離の設定.  
　②int value:　パラメータの詳細情報を指定する.  
:arrow_heading_up: 返り値:  
　①bool:　カメラパラメータ設定の成否.  
　　・True:　成功.  
　　・False:　失敗.    

<details><summary>サンプルコード</summary>

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.Camera.realModeReady()
para.Camera.setMode(REAL_MODE)
para.Camera.setCameraParameter(para.Camera.AUTOFOCUS, 0)  # オートフォーカスを無効化
para.Camera.setCameraParameter(para.Camera.AUTOFOCUS, 1)  # オートフォーカスを有効化
para.Camera.setCameraParameter(para.Camera.FOCAL_LENGTH, 100)  # 焦点距離の設定値(0〜225)を100に設定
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

```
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

```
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

```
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

```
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

```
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

```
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

```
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

```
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

```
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

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
para.GP7.getSpeedLimit()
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

```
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

```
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

```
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

```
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

```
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

```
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

```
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

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.realModeReady()
para.GP7.setMode(REAL_MODE)
p = [1.0675, 0.425, 0.3156]
R = [[0, 0, -1],[0, -1, 0],[-1, 0, 0]]
para.movePR(1, p, R, [10, 10, 10, 1, 1, 1], True, True)
```
</details><br><br>

+ **moveGrasp($`\textcolor{mediumblue}{\text{int}}`$ servo_power, $`\textcolor{mediumblue}{\text{string}}`$ target_item_name, $`\textcolor{mediumblue}{\text{list}}`$ offset, $`\textcolor{mediumblue}{\text{int}}`$ grasp_id, $`\textcolor{mediumblue}{\text{list}}`$ thresh_forces, $`\textcolor{mediumblue}{\text{bool}}`$ is_wait, $`\textcolor{mediumblue}{\text{bool}}`$ check_coll)**  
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

```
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

```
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

```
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

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.setIKCenter([0, -30, -30, 0, -90, 90])
```
</details><br><br>

+ **getIKCenter()**  
逆運動学を解くための初期値を指定した関節角度に設定する.  
逆運動学を解けない，または望まない解が出る場合に理想的な解の周辺に設定すると良い.  
:arrow_forward: 引数:  
　なし.  
:arrow_heading_up: 返り値:  
　①list:　逆運動学を解くための初期値となる関節角度の配列.    

<details><summary>サンプルコード</summary>

```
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

```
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

```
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
　①string joint_name="":　関節の名前.　デフォルトは手先.  
:arrow_heading_up: 返り値:  
　①list:　指定した関節の位置.  
　②list:　指定した関節の姿勢.    

<details><summary>サンプルコード</summary>

```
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
　①string joint_name="":　関節の名前.　デフォルトは手先.  
:arrow_heading_up: 返り値:  
　①bool:　位置・姿勢取得の成否.  
　　・True:　成功.  
　　・False:　失敗.  
　②list:　指定した関節の位置.  
　③list:　指定した関節の姿勢.    

<details><summary>サンプルコード</summary>

```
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

```
from cnoid.JaksInterface import *

para = JaksInterface.createJaksInterface("/gp7_para/", "gp7_parallelgripper")
para.GP7.setMode(SIM_MODE)
para.rosNameSpace()
```
</details><br><br>




# <a name = "anchor2">Python Motion Module</a>
## <a name = "anchor2_1">動作関連</a>
+ **moveJ(CnoidInterface gp7, int servo_power, list target_joint_angles, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True)**  
ロボットを指定した関節角度に移動させる.  
:arrow_forward: 引数:  
　①CnoidInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　1〜100の範囲の値を入れる.　値が大きいほど動作スピードが上がる.  
　③list target_joint_angles:　関節角度の配列.　第１関節から順に[q1,q2,...q6]の順に指定する.　単位は[deg].  
　④list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.  
　　　　　　　単位は力[N]，モーメント[Nm].  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
servo_power = 1
q = [0,0,0,0,-90,0]
moveJ(gp7_para, servo_power, q)
```
</details><br><br>

+ **moveL(CnoidInterface gp7, float speed, list target_coordinates, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True)**  
ロボットの姿勢を変えずに，指定した座標に移動させる.　手先(palm)ではなく，J6の先端(YRC_PALM)を指定した座標に移動させる.  
:arrow_forward: 引数:  
　①CnoidInterface gp7:　ロボットインターフェース.  
　②float speed:　動作スピードを決める値.　単位は[m/s].　上限値が決められている(0.1[m/s]).  
　③list target_joint_angles:　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　④list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.  
　　　　　　　単位は力[N]，モーメント[Nm].  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
speed = 0.01
p, R = gp7_para.getModelPRpy("YRC_PALM")
p[2] += 0.1
moveL(gp7_para, speed, p)
```
</details><br><br>

+ **moveP(CnoidInterface gp7, int servo_power, list p, list R, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True)**  
ロボットを指定した位置・姿勢に移動させる. grasp-plaginの逆運動学を解く機能を使用している.　手先(palm)を基準として逆運動学を解いている.  
:arrow_forward: 引数:  
　①CnoidInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　1〜100の範囲の値を入れる.　値が大きいほど動作スピードが上がる.  
　③list p:　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　④list R:　（３×３）配列の回転行列.  
　⑤list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.  
　　　　　　　単位は力[N]，モーメント[Nm].  
　⑥bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑦bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
servo_power = 1
p, R = gp7_para.getModelPRpy()
p[2] += 0.1
moveP(gp7_para, servo_power, p, R)
```
</details><br><br>

+ **moveRelative(CnoidInterface gp7, flaot speed, list target_vector, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True)**  
ロボットの現在位置からの相対座標を指定して移動させる.　ワールド座標系を入力する.  
:arrow_forward: 引数:  
　①CnoidInterface gp7:　ロボットインターフェース.  
　②float speed:　動作スピードを決める値.　単位は[m/s].　上限値が決められている(0.1[m/s]).  
　③list target_vector:　現在位置からの相対座標.（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　④list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.  
　　　　　　　単位は力[N]，モーメント[Nm].  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
speed = 0.01
moveRelative(gp7_para, speed, [0.1,0,0])
```
</details><br><br>

+ **translationMoveAtPalm(CnoidInterface gp7, flaot speed, list palm_diff, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True)**  
ロボットの現在位置からの相対座標を指定して移動させる.　ハンド座標系を入力する.  
:arrow_forward: 引数:  
　①CnoidInterface gp7:　ロボットインターフェース.  
　②float speed:　動作スピードを決める値.　単位は[m/s].　上限値が決められている(0.1[m/s]).  
　③list palm_diff:　現在位置からの相対座標.（１×３）配列のハンド座標系[x,y,z].　単位は[m].  
　④list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.  
　　　　　　　単位は力[N]，モーメント[Nm].  
　⑤bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑥bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
speed = 0.01
translationMoveAtPalm(gp7_para, speed, [0.1,0,0])
```
</details><br><br>

+ **rotationMoveAtPalm(CnoidInterface gp7, int servo_power, list euler, list offset, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True)**  
ハンド座標系の軸を回転中心に，指定した角度だけロボットを回転動作させる.　  
:arrow_forward: 引数:  
　①CnoidInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　1〜100の範囲の値を入れる.　値が大きいほど動作スピードが上がる.  
　③list euler:　回転角度.　（１×３）配列のハンド座標系[x軸周り,y軸回り,z軸回り].　単位は[deg].  
　④list offset:　回転軸のオフセット量.　（１×３）配列のハンド座標系[x,y,z].　単位は[m].  
　⑤list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.  
　　　　　　　単位は力[N]，モーメント[Nm].  
　⑥bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑦bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
servo_power = 1
rotationMoveAtPalm(gp7_para, servo_power, [30,0,0], [0,0,0])
```
</details><br><br>

+ **moveGrasp(CnoidInterface gp7, int servo_power, string target_name, list offset = [0,0,0], int graspID = -1, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True)**  
指定したオブジェクトに対して定義した把持パターンを元に，その位置まで移動する.  
:arrow_forward: 引数:  
　①CnoidInterface gp7:　ロボットインターフェース.  
　②int servo_power:　動作スピードを決める値.　1〜100の範囲の値を入れる.　値が大きいほど動作スピードが上がる.  
　③string target_name:　対象となるオブジェクト.　choreonoid上でのオブジェクト名を入力する.  
　④list offset:　定義した把持パターンからのオフセット距離.　（１×３）配列のワールド座標系[x,y,z].　単位は[m].  
　⑤int graspID:　把持パターンを指定する.　デフォルトでは動作可能な把持パターンが選ばれ実行される.　  
　⑥list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.  
　　　　　　　単位は力[N]，モーメント[Nm].  
　⑦bool is_wait:　動作中，スリープするかどうかを指定する.  
　　・True:　動作中，スリープが入る.　スリープ中は他の指令を送れない.  
　　・False:　動作中，スリープが入らない.　動作中，もう片方のロボットを動かすなどの指令を送ることができる.  
　⑧bool check_coll:　干渉判定を行うかどうかを指定する.  
　　・True:　干渉判定を行う.  
　　・False:　干渉判定を行わない.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
servo_power = 1
moveGrasp(gp7_para, servo_power, "peg_8", [0,0,0.01], 0)
```
</details><br><br>


+ **moveGraspByIKCenters(CnoidInterface gp7, int servo_power, string target_name, list offset = [0,0,0], int graspID = -1, list forces = [100,100,100,1,1,1], bool is_wait = True, bool check_coll = True), list ik_centers = [])**  
パーツの姿勢が未知の場合に，失敗せずmoveGraspを行うための関数．複数の関節角度を初期値としてGraspPatternをトライし，最初にJ4がひっくり返らずに成功した初期値でmoveGraspを行う．動作後の姿勢でSetIKCenterするので注意．offsetはz軸のみ安全，他の軸は保証しない．  
:arrow_forward: 引数:  
　moveGraspと共通のものは省略  
　⑧list ik_centers: 初期値候補となる複数の関節角度を内包したリスト.  
:arrow_heading_up: 返り値:  
　①bool:　動作の成否.  
　　・True:　成功.  
　　・False:　失敗.　エラーメッセージから失敗した原因を探ることができる.    

<details><summary>サンプルコード</summary>

```
import sys
from cnoid.Util import *
from cnoid.CnoidInterface import *
topdir = executableTopDirectory
MotionModulePath = topdir + "/ext/graspPlugin/CnoidInterface/python_MotionModule/"
sys.path.append(MotionModulePath)
from MotionModule import *

gp7_para = createGp7ParaInterface("gp7_parallelgripper")
servo_power = 1
ik_centers = [[0.0, -30.0, -30.0, 0.0, -90.0, 0.0], [0.0, -30.0, -30.0, 0.0, -90.0, 90.0],[0.0, -30.0, -30.0, 0.0, -90.0, -90.0]]
moveGraspByIKCenters(gp7_para, servo_power, "peg_8", [0,0,0.01], 0, ik_centers = ik_centers)
```
</details><br><br>
