## 公式マニュアル
- https://www.steadywin.cn/pd.jsp?id=134
- 詳しくは，34ページあたり
- https://docs.odriverobotics.com/v/latest/manual/can-protocol.html
## CAN IDの計算式
CAN_ID = (node_id << 5) + cmd_id
- node_id (ノードID)：モータごとのID(0~63)
- cmd_id(コマンドID)：送信するCANメッセージの種類(0x000~0x01F)
(0x00 << 5)　ビットシフト演算で16進数0x00を左に5ビットずらす

ODriveの公式CANプロトコル(MITベース)に準拠しており，11bitCAN IDの中に
上位6ビット→node_id　装置識別
下位5ビット→cmd_id　操作内容

例　ID = 0のモータに対してSet_Axis_State を送る
node_id = 0x00
cmd_id = 0x07（Set_Axis_State）
CAN_ID = (0x00 << 5) + 0x07 = 0x00 + 0x07 = 0x07
cansend can0 007#0100000000000000

例2：ID = 2 のモータに対して Set_Axis_State を送る
node_id = 0x02
cmd_id = 0x07
CAN_ID = (0x02 << 5) + 0x07 = 0x40 + 0x07 = 0x47
cansend can0 047#01000000

## 例
```
# モーターキャリブレーション　できれば，odrivetool
cansend can0 007#04000000

# dump_errors(odrvo) エラーがないか確認

# 数秒待ってから、エンコーダキャリブレーション できれば，odrivetool
cansend can0 007#07000000

# アイドルモード
cansend can0 007#0100000000000000

# 制御モード設定（Control_Mode=3, Input_Mode=3）
cansend can0 00B#03000000 03000000

# 状態をCLOSED_LOOP_CONTROL（8）に設定
cansend can0 007#08000000
