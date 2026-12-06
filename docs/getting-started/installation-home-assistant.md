# 通过 Miloco 接入米家设备

当前源码使用小米官方 Miloco 读取已绑定家庭的设备和能力。示例家庭可独立运行。已有 Miloco 的主机可直接检查账号和设备目录。

## 1. 准备官方安装器

在 Friday 源码目录运行以下命令。先确认 `plan` 输出的 Miloco 目标版本为 `v2026.10.16`。

```sh
python3 scripts/setup-dependencies.py plan
python3 scripts/setup-dependencies.py prepare
```

`prepare` 从小米官方发行版下载安装器，核对大小与 SHA-256，返回 `data/deployment/miloco/v2026.10.16/install.sh`。这一步只准备文件。已经取得官方文件时，可通过 `prepare --installer /path/to/install.sh` 离线复核。

手册附带的[依赖准备脚本](../assets/scripts/setup-dependencies.py)与源码同版。单独下载时，将[脚本许可证](../assets/scripts/FRIDAY-SCRIPT-LICENSE.txt)、[校验清单](../assets/scripts/SETUP-SHA256SUMS)和脚本放在同一目录。用 macOS 的 `shasum -a 256 -c SETUP-SHA256SUMS` 或 Linux 的 `sha256sum -c SETUP-SHA256SUMS` 核对，再运行 `python3 setup-dependencies.py prepare --project /path/to/Friday`。

## 2. 安装并绑定小米账号

根据主机和实际宿主选择 OpenClaw 或 Hermes。已有可用的同版本安装可以复用。以下为 OpenClaw 的新装准备阶段。[小米官方平台指南](https://github.com/XiaoMi/xiaomi-miloco/blob/v2026.10.16/scripts/install-guide.md)

```sh
./scripts/install-miloco.sh data/deployment/miloco/v2026.10.16/install.sh --agent-platform=openclaw --agent-prepare
```

按安装器输出进入本机 Miloco 页面，完成小米账号绑定。按所选平台指南补齐 `--agent-finish` 所需参数。Linux 的后台维护依赖当前用户的 systemd 服务。查阅离线指南时，`python3 scripts/setup-dependencies.py miloco-source` 返回与发行标签匹配的源码目录。

## 3. 核对设备与权限

在 Miloco 的授权家庭中找到目标设备。同一型号的不同设备仍各有自己的标识。进入 Friday 的「米家设备」查看可读状态和可用操作。也可在源码目录使用只读入口。

```sh
./bin/home --mode miloco snapshot
./bin/home --mode miloco serve
```

运行服务后在本机打开 Friday。按设备型号开放的 MIoT 规格核对可读属性、可写属性、通知和动作。仅能看到目录时，继续核对目标设备的实际读回值。设备物理效果另行验收。[连接自己的家](connect-home.md)
