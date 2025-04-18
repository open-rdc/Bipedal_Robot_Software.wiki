# 実験装置
- Steadywin-GIM8108-8
- 安定化電源
- USBケーブル (type A to C)またはUSB2CAN

## Odrivetool のインストール方法
```
sudo apt update
sudo apt upgrade
sudo apt install python3 python3-pip 
sudo pip3 install --upgrade odrive
echo "PATH=$PATH:~/.local/bin/" >> ~/.bashrc 
```

## Windows PC(wsl) の場合

### 1. wslを起動し，Steadywin-GIM8108-8の接続許可を行う
- PCとSteadywin-GIM8108-8のUSBデバイスのSTATEを「Shared」→「Attached」に変更する
- https://learn.microsoft.com/ja-jp/windows/wsl/connect-usb
```
PS C:\Users\azara> usbipd list
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
1-2    1209:0d32  USB シリアル デバイス (COM4), CyberBeast Motor Driver Device          Shared
1-3    04f2:b725  Integrated Camera, Camera DFU Device                          Not shared
2-1    0000:3825  USB 入力デバイス                                                    Not shared
2-3    27c6:550a  Goodix fingerprint                                            Not shared
2-4    0bda:4853  Realtek Bluetooth Adapter                                     Shared

Persisted:
GUID                                  DEVICE
6e8e7fe5-4833-43df-853f-f201de69bc54  USB Serial Converter A, USB Serial Converter B, USB Seria...

PS C:\Users\azara> usbipd attach --wsl --busid 1-2
usbipd: info: Using WSL distribution 'Ubuntu-22.04' to attach; the device will be available in all WSL 2 distributions.
usbipd: info: Using IP address 172.26.64.1 to reach the host.
PS C:\Users\azara> usbipd list
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
1-2    1209:0d32  USB シリアル デバイス (COM4), CyberBeast Motor Driver Device          Attached
1-3    04f2:b725  Integrated Camera, Camera DFU Device                          Not shared
2-1    0000:3825  USB 入力デバイス                                                    Not shared
2-3    27c6:550a  Goodix fingerprint
    Not shared
2-4    0bda:4853  Realtek Bluetooth Adapter
    Shared

Persisted:
GUID                                  DEVICE
6e8e7fe5-4833-43df-853f-f201de69bc54  USB Serial Converter A, USB Serial Converter B, USB Seria...

```
### 2. ターミナルで「odrivetool」を入力するとモーターが操作できるようになる
![399135902-69f182cb-fdfd-4a6b-a820-979bb3d5bfb7](https://github.com/user-attachments/assets/b9fe0295-32d3-438a-8ce2-2a67203d2f47)

### Window PC(wsl)でCAN通信を行う場合
- 以下の方法でwslのカーネルをビルドすればできる（任意）
- https://blog.hcmos.jp/posts/can_with_wsl/

## Linux PC の場合
-  Windows PC(wsl) の場合の2と同じ


# 参考
- [Steadywin-GIM8108-8を回す odrivetool編](https://zenn.dev/robohase01/articles/6eae2db2af93d8)
- [Steadywin-GIM8108-8を回す ROS 2編](https://zenn.dev/robohase01/articles/4697e25ca87c76)
