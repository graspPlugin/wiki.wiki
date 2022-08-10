[[_TOC_]]
# 関数一覧
## 制御・通信関連
+ **setMode(int operating_mode)**<br>
ロボットのモードを指定したモードに切り替える.<br>
:arrow_forward: 引数:<br>
　①int operating_mode:　切り替えるモード<br>
　　・SIM_MODE (1):　シミュレーションモードに切り替える.<br>
　　・REAL_MODE (2):　実機モードに切り替える. ロボット・力覚センサ・カメラ・グリッパの全てがオンライン状態である必要がある.<br>
:arrow_heading_up: 返り値:<br>
　①bool set_operating_mode_successfly:　モード切り替えの成否<br>
　　・True:　モード切り替え成功<br>
　　・False:　モード切り替え失敗<br><br>
+ **setMode(int device_id, int operating_mode)**<br>
:arrow_forward: 引数:<br>
　①int device_id:<br>
　　・ROBOT (0):<br>
　　・FORCE_SENSOR (1):<br>
　　・CAMERA (2):<br>
　　・GRIPPER (3):<br>
　②int operating_mode:<br>
　　・SIM_MODE (1):<br>
　　・REAL_MODE (2):<br>
:arrow_heading_up: 返り値:<br>
　①bool set_operating_mode_successfly:<br>
　　・True: モード切り替え成功<br>
　　・False: モード切り替え失敗<br><br>

## 動作関連