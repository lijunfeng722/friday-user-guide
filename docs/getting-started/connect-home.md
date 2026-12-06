# 连接自己的家

在 [Miloco 完成账号绑定](installation-home-assistant.md)后，先确认它列出的家庭、房间和设备属于你选择的账号。

## 读取设备

在包含 Miloco 模式的 Friday 源码目录运行以下命令。

```sh
./bin/home --mode miloco snapshot
```

快照读取已授权的设备和当前状态。如果设备已列出但属性没有返回值，检查设备是否在线、该属性是否可读和当前账号权限。用房间和设备标识核对同名设备。

## 在界面检查

```sh
./bin/home --mode miloco serve
```

打开 Friday 的家庭连接页面。在「打开 Miloco 控制台」完成绑定，返回后选择「连接并读取设备」。

![Miloco 账号绑定和读取按钮的合成页面](../assets/screenshots/friday-miloco-setup.png)

进入「米家设备」。选择目标设备，查看其 MIoT 规格开放的状态与操作。查看状态、发送控制以及现场确认设备响应是三个独立步骤。新发现的设备依照本机设置的操作范围执行。

摄像头、画面识别与设备控制各有独立组件。继续查看[设备操作](../guides/devices.md)或[摄像头与识别](../guides/cameras.md)。
