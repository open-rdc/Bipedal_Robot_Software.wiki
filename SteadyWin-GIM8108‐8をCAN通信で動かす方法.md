# 実験装置
- SteadyWin GIM8108‐8
- 安定化電源
- [DSD TECH SH-C30A USB-CAN バス アダプター ](https://amzn.asia/d/1BCB0UY) or [USBCAN innomaker製](https://amzn.asia/d/00Q3AAc)

## CAN通信用のライブラリ等のインストール方法
```
sudo apt update
sudo apt upgrade
sudo pip3 install python-can
```
## 手順
### 1. vcan（仮想CANインターフェイス）の作成
```
# Linuxカーネルにvcanモジュールをロードする
sudo modprobe vcan
# vcan0という名前の仮想CANインターフェイスを作成
sudo ip link add dev vcan0 type vcan
# 作成したvcan0インターフェイスを有効化
sudo ip link set vcan0 up
```
### 1の補足　CANドライバのロード（必要に応じて）
```
sudo modprobe can
sudo modprobe can_raw
sudo modprobe can_dev

# USB-CANデバイスの場合，slcan（シリアルCAN），peak_usb（PEAK社製デバイス用）など，デバイスに応じたドライバも必要らしい
sudo modprobe slcan
```
### 2. CANの立ち上げ
```
sudo ip link set can0 up type can bitrate 500000
```
- 1000000はCAN-FDじゃないとできない
- https://docs.odriverobotics.com/v/latest/fibre_types/com_odriverobotics_ODrive.html#ODrive.Can.Config
- https://docs.odriverobotics.com/v/latest/manual/can-protocol.html#baudrate-autobaud
### 3. ネットワークインターフェースの確認
```
ifconfig
```
### 4. CANの立ち下げ
```
sudo ip link set vcan0 down
sudo ip link set can0 down
```
### 以下，これらのやりとり
```
harukiogawa@harukiogawa-MacBookAir:~/RDCLab/Bipedal_Robot_Software/odrivetool/sample$ sudo modprobe vcan
[sudo] harukiogawa のパスワード:
harukiogawa@harukiogawa-MacBookAir:~/RDCLab/Bipedal_Robot_Software/odrivetool/sample$ sudo ip link add dev vcan0 type vcan
RTNETLINK answers: File exists
harukiogawa@harukiogawa-MacBookAir:~/RDCLab/Bipedal_Robot_Software/odrivetool/sample$ sudo ip link set vcan0 up
harukiogawa@harukiogawa-MacBookAir:~/RDCLab/Bipedal_Robot_Software/odrivetool/sample$ sudo ip link set can0 up type can bitrate 500000
harukiogawa@harukiogawa-MacBookAir:~/RDCLab/Bipedal_Robot_Software/odrivetool/sample$ ifconfig
can0: flags=193<UP,RUNNING,NOARP>  mtu 16
    	unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 10  (不明なネット)
    	RX packets 300  bytes 2400 (2.4 KB)
    	RX errors 0  dropped 0  overruns 0  frame 0
    	TX packets 0  bytes 0 (0.0 B)
    	TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
    	inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
    	ether 02:42:20:44:d9:a7  txqueuelen 0  (イーサネット)
    	RX packets 0  bytes 0 (0.0 B)
    	RX errors 0  dropped 0  overruns 0  frame 0
    	TX packets 0  bytes 0 (0.0 B)
    	TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
    	inet 127.0.0.1  netmask 255.0.0.0
    	inet6 ::1  prefixlen 128  scopeid 0x10<host>
    	loop  txqueuelen 1000  (ローカルループバック)
    	RX packets 151793  bytes 17474441 (17.4 MB)
    	RX errors 0  dropped 0  overruns 0  frame 0
    	TX packets 151793  bytes 17474441 (17.4 MB)
    	TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vcan0: flags=193<UP,RUNNING,NOARP>  mtu 72
    	unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 1000  (不明なネット)
    	RX packets 0  bytes 0 (0.0 B)
    	RX errors 0  dropped 0  overruns 0  frame 0
    	TX packets 0  bytes 0 (0.0 B)
    	TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlp3s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
    	inet 10.97.155.112  netmask 255.255.240.0  broadcast 10.97.159.255
    	inet6 fe80::42c5:ceaf:81e9:a411  prefixlen 64  scopeid 0x20<link>
    	ether f0:79:60:22:d8:5e  txqueuelen 1000  (イーサネット)
    	RX packets 3507106  bytes 3866428461 (3.8 GB)
    	RX errors 0  dropped 0  overruns 0  frame 11741940
    	TX packets 1397023  bytes 1700570942 (1.7 GB)
    	TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
    	device interrupt 18  

```
## USBからCANに切り替える方法
```
# CANの有効化
odrv0.config.enable_can_a = True

# 制御をアイドルにして動作を完全に止める
odrv0.axis0.requested_state = AXIS_STATE_IDLE

# CAN終端抵抗のオン/オフのGPIOピンの設定
odrv0.can.config.r120_gpio_num = 5

# CAN終端抵抗のオン/オフ
odrv0.can.config.enable_r120 = True

# 設定したファイルの保存
odrv0.save_configuration()
```
### 参考
- https://zenn.dev/nexis_r/articles/4697e25ca87c76?redirected=1