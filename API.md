# 目次
+ [CnoidInterface](#anchor1)
   + [インターフェース作成](#anchor1_1)
   + [制御関連](#anchor1_2)
   + [ロボット関連](#anchor1_3)
   + [力覚センサ関連](#anchor1_4)
   + [グリッパ関連](#anchor1_5)
   + [動作関連](#anchor1_6)
+ [Python Motion Module](#anchor2)

# <a name = "anchor1">CnoidInterface</a>
### <a name = "anchor1_1">インターフェース作成</a>
+ **createGp7ParaInterface(string model_name)**  
パラレルグリッパロボットのインターフェースを作成する.  
:arrow_forward: 引数:  
　①string model_name:　パラレルグリッパロボットのモデル名  
:arrow_heading_up: 返り値:  
　①cnoidinterface:　パラレルインターフェース  

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
```
</details><br><br>

+ **createGp7ShutInterface(string model_name)**  
シャッターグリッパロボットのインターフェースを作成する.  
:arrow_forward: 引数:  
　①string model_name:　シャッターグリッパロボットのモデル名  
:arrow_heading_up: 返り値:  
　①cnoidinterface:　シャッターインターフェース    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ShutInterface("gp7_shuttergripper_z_wrist")
```
</details><br><br>

## <a name = "anchor1_2">制御関連</a>
+ **setMode(int operating_mode)**  
ロボット・力覚センサ・カメラ・グリッパ全てのモードを指定したモードに切り替える.  
:arrow_forward: 引数:  
　①int operating_mode:　切り替えるモード  
　　・SIM_MODE (1):　シミュレーションモードに切り替える.  
　　・REAL_MODE (2):　実機モードに切り替える. ロボット・力覚センサ・カメラ・グリッパの全てがオンライン状態である必要がある.  
:arrow_heading_up: 返り値:  
　①bool:　モード切り替えの成否  
　　・True:　モード切り替え成功  
　　・False:　モード切り替え失敗    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
gp7_para.setMode(REAL_MODE)
```
</details><br><br>

+ **setMode(int device_id, int operating_mode)**  
ロボット・力覚センサ・カメラ・グリッパのいずれかのモードを指定したモードに切り替える.  
:arrow_forward: 引数:  
　①int device_id:  
　　・ROBOT (0):  
　　・FORCE_SENSOR (1):  
　　・CAMERA (2):  
　　・GRIPPER (3):  
　②int operating_mode:  
　　・SIM_MODE (1):  
　　・REAL_MODE (2):  
:arrow_heading_up: 返り値:  
　①bool: モード切り替えの成否  
　　・True:　モード切り替え成功  
　　・False:　モード切り替え失敗    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
gp7_para.setMode(GRIPPER, REAL_MODE)
```
</details><br><br>

+ **getMode(int device_id)**  
ロボット・力覚センサ・カメラ・グリッパのいずれかのモードを取得する.  
:arrow_forward: 引数:  
　①int device_id:  
　　・ROBOT (0):  
　　・FORCE_SENSOR (1):  
　　・CAMERA (2):  
　　・GRIPPER (3):  
:arrow_heading_up: 返り値:  
　①int:  
　　・1:　シミュレーションモード  
　　・2:　実機モード    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
gp7_para.getMode(ROBOT)
```
</details><br><br>

+ **setServoState(bool servo_state)**  
サーボ状態の切り替えを行う.（ロボットが実機モードである必要がある）.  
:arrow_forward: 引数:  
　①bool servo_state:  
　　・True:　サーボON  
　　・False:　サーボOFF  
:arrow_heading_up: 返り値:  
　①bool:　サーボ切り替えの成否  
　　・True:　サーボ切り替え成功  
　　・False:　サーボ切り替え失敗    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
gp7_para.setServoState(True)
```
</details><br><br>

## <a name = "anchor1_3">ロボット関連</a>
+ **getModelJointAngles()**  
シミュレーション上のロボットの各関節角度を取得する.  
:arrow_forward: 引数:  
　なし  
:arrow_heading_up: 返り値:  
　①list:　各関節角度が格納されたリスト    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
q = gp7_para.getModelJointAngles()
```
</details><br><br>

+ **getRealJointAngles()**  
実機の各関節角度を取得する.  
:arrow_forward: 引数:  
　なし  
:arrow_heading_up: 返り値:  
　①list:　各関節角度が格納されたリスト    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
q = gp7_para.getRealJointAngles()
```
</details><br><br>

+ **getModelPRpy(string joint_name = "default")**  
シミュレーション上のロボットの指定した関節の位置・姿勢を取得する.  
:arrow_forward: 引数:  
　①string joint_name = "default":　関節の名前.デフォルトは手先.  
:arrow_heading_up: 返り値:  
　①tuple(list, list):　(位置, 姿勢)    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
p, R = gp7_para.getModelPRpy()
```
</details><br><br>

+ **setIKCenter()**  
逆運動学を解くための初期値を現在のシミュレーターのロボットの位置に設定する.  
逆運動学を解けない，または望まない解が出る場合に理想的な解の周辺に設定すると良い.  
:arrow_forward: 引数:  
　なし  
:arrow_heading_up: 返り値:  
　①bool:　成否  
　　・True:　成功  
　　・False:　失敗    

+ **setIKCenter(list q)**  
逆運動学を解くための初期値を指定した関節角度に設定する.  
逆運動学を解けない，または望まない解が出る場合に理想的な解の周辺に設定すると良い.  
:arrow_forward: 引数:  
　①list q:　初期値とする関節角度  
:arrow_heading_up: 返り値:  
　①bool:　成否  
　　・True:　成功  
　　・False:　失敗    

## <a name = "anchor1_4">力覚センサ関連</a>
+ **getForce()**  
全ての軸に対する力・モーメントの値を取得する.  
:arrow_forward: 引数:  
　なし  
:arrow_heading_up: 返り値:  
　①list:　各力覚値が格納されたリスト（[Fx,Fy,Fz,Mx,My,Mz]）    

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
forces = gp7_para.getForce()
print(f"Fx: {forces[0]}")
```
</details><br><br>

## <a name = "anchor1_5">グリッパ関連</a>


## <a name = "anchor1_6">動作関連</a>
+ **moveJ(int servo_power, list target_joint_angles, list forces, bool is_wait, bool check_coll)**  
ロボットを指定した関節角度に移動させる.  
:arrow_forward: 引数:  
　①int servo_power:　動作スピードを決める値.　1〜100の範囲の値を入れる.　値が大きいほど動作スピードが上がる.  
　②list target_joint_angles:　関節角度の配列.　第１関節から順に[q1,q2,...q6]の順に指定する.　単位は[deg].  
　③list forces:　力覚センサの閾値を指定する.　x軸方向の力から順に[Fx,Fy,Fz,Mx,My,Mz]の順に指定する.　単位は力[N]，モーメントが[Nm]  
:arrow_heading_up: 返り値:  
　①cnoidinterface:　パラレルインターフェース  

<details><summary>サンプルコード</summary>

```
from cnoid.CnoidInterface import *
gp7_para = createGp7ParaInterface("gp7_paralellgripper")
```
</details><br><br>


# <a name = "anchor2">Python Motion Module</a>