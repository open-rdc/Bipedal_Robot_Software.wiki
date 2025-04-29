## 公式マニュアル
- https://www.steadywin.cn/pd.jsp?id=134
詳しくは，18ページあたり
- https://docs.odriverobotics.com/v/latest/index.html
- https://docs.odriverobotics.com/v/latest/manual/can-protocol.html#can-protocol

## Odrivetoolコマンド
- CANのIDの確認
`odrv0.axis0.config.can.node_id`  
- CANのIDの変更
`odrv0.axis0.config.can.node_id = xxx`  
- ※パラメータの保存
`odrv0.save_configuration()`  

### モータパラメータの適切な設定
- モータ電流の制限値の設定 [A]
`odrv0.axis0.motor.config.current_lim = 25`  
- 速度リミットの設定 [turn/s]
`odrv0.axis0.controller.config.vel_limit = 30`  
- 上記の設定を有効にする
`odrv0.axis0.controller.config.enable_torque_mode_vel_limit = 1`  
- キャリブレーション時の電流の上限値を設定　[A] (デフォルトで5A)
`odrv0.axis0.motor.config.calibration_current = 2`  
- 放電電流の最大値の下限と上限の設定 [A] (今回は値を変更せずに確認のみ行う)
`odrv0.config.dc_max_negative_current`  
`odrv0.config.dc_max_positive_current`  
- モータ極ペア値の設定 （GIM8108-8のデータシートのNumber of Pole Pairsより21を使う）
`odrv0.axis0.motor.config.pole_pairs = 21`  
- トルク定数（GIM8108-8のデータシートのTorque Constantより1.00を使う）
`odrv0.axis0.motor.config.torque_constant = 1`  
- モータの温度保護設定の有効
`odrv0.axis0.motor.motor_thermistor.config.enabled = 1`  
- モータの温度保護の下限値の設定　[℃]
`odrv0.axis0.motor.motor_thermistor.config.temp_limit_lower = 20`  
- モータの温度保護の上限値の設定　[℃]
`odrv0.axis0.motor.motor_thermistor.config.temp_limit_upper = 100`  
- モータ制御基板の温度保護設定の有効
`odrv0.axis0.motor.fet_thermistor.config.enabled = 1`  
- モータ制御基板の温度保護設定の下限値の設定　[℃]
`odrv0.axis0.motor.fet_thermistor.config.temp_limit_lower = 20`  
- モータ制御基板の温度保護設定の上限値の設定　[℃]
`odrv0.axis0.motor.fet_thermistor.config.temp_limit_upper = 100`  
- モータの温度を取得する
`odrv0.axis0.motor.motor_thermistor.temperature`  
- モータ制御基板の温度を取得する
`odrv0.axis0.motor.fet_thermistor.temperature`  
- モータの制御のPIDゲイン設定
`odrv0.axis0.controller.config.pos_gain=20.0`  
`odrv0.axis0.controller.config.vel_gain=0.16`  
`odrv0.axis0.controller.config.vel_integrator_gain=0.32`  
- モータのキャリブレーション (モータのキャリブレーション時にモータからビープ音がなり、一定の電流が流れる。)
`odrv0.axis0.requested_state = AXIS_STATE_MOTOR_CALIBRATION`  
- キャリブレーション後にエラーが出ていないか確認をする
`dump_errors(odrv0)`  
- モータのキャリブレーションデータの保存
`odrv0.axis0.motor.config.pre_calibrated = 1`  
- エンコーダのキャリブレーション（エンコーダのキャリブレーション時にゆっくりとモータが正転・逆転動作をする。）
`odrv0.axis0.requested_state = AXIS_STATE_ENCODER_OFFSET_CALIBRATION`  
- キャリブレーション後にエラーが出ていないか確認をする
`dump_errors(odrv0)`  
- キャリブレーションデータの保存
`odrv0.axis0.encoder.config.pre_calibrated = 1`  
- これまでキャリブレーションデータをモータ側に保存する
`odrv0.save_configuration()`  

- エンコーダの位置を確認するコマンド
`odrv0.axis0.encoder.pos_estimate`  
- エンコーダの速度を確認するコマンド
`odrv0.axis0.encoder.vel_estimate`  
- エンコーダのキャリブレーション状態を確認するコマンド
`odrv0.axis0.encoder.config.cpr`  


### モーター回転
- モーター始動　閉ループ制御状態
`odrv0.axis0.requested_state = 8`
- モーターを停止　アイドル状態
`odrv0.axis0.requested_state = 1`
### Filtered Position Control　ユーザーが自分で位置曲線を生成し、特定の頻度で位置制御命令を送信する

- 制御モードの設定 (0:電圧制御 1:トルク制御 2:速度制御 3:位置制御)
`odrv0.axis0.controller.config.control_mode = 2`  
- 制御値の入力モード設定 (0:アイドル 1:ダイレクトコントロール 2:スピードランプ 3:ポジションフィルタリング 5:台形速度曲線制御 6:トルクランプ 9:MITコントロール)
`odrv0.axis0.controller.config.input_mode = 1`  
`odrv0.axis0.trap_traj.config.vel_limit # 最大滑空速度、単位は回転/秒`  
`odrv0.axis0.trap_traj.config.accel_limit # 最大加速度、単位は回転/秒の 2 乗`  
`odrv0.axis0.trap_traj.config.decel_limit # 最大減速度、単位は回転/秒の 2 乗`  
`odrv0.axis0.controller.config.inertia # 慣性、単位は Nm/(回転/秒の 2 乗)`  


CANでアイドル状態にするコマンド id=0
`cansend can0 007#0100000000000000`  

# GIM8108-8のデフォルト設定
```
In [1]: odrv0.axis0.motor.config.current_lim
Out[1]: 50.0

In [2]: odrv0.axis0.controller.config.vel_limit
Out[2]: 30.0

In [3]: odrv0.axis0.controller.config.enable_torque_mode_vel_limit
Out[3]: False

In [4]: odrv0.axis0.motor.config.calibration_current
Out[4]: 2.0

In [5]: odrv0.axis0.motor.config.pole_pairs
Out[5]: 21

In [6]: odrv0.axis0.motor.config.torque_constant
Out[6]: 0.4300000071525574

In [7]: odrv0.axis0.motor.motor_thermistor.config.enabled
Out[7]: False

In [8]: odrv0.axis0.motor.motor_thermistor.config.temp_limit_lower
Out[8]: 25.0

In [9]: odrv0.axis0.motor.motor_thermistor.config.temp_limit_upper
Out[9]: 90.0

In [10]: odrv0.axis0.motor.fet_thermistor.config.enabled
Out[10]: False

In [11]: odrv0.axis0.motor.fet_thermistor.config.temp_limit_lower
Out[11]: 25.0

In [12]: odrv0.axis0.motor.fet_thermistor.config.temp_limit_upper
Out[12]: 80.0

In [13]: odrv0.axis0.controller.config.pos_gain
Out[13]: 20.0

In [14]: odrv0.axis0.controller.config.vel_gain
Out[14]: 0.1666666716337204

In [15]: odrv0.axis0.controller.config.vel_integrator_gain
Out[15]: 0.3333333432674408

```