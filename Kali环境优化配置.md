# Kali环境配置优化

> ⚠️ 以下内容基于 Kali 2024/2025+ (Rolling Release) 版本，默认使用 `kali` 普通用户，需要 root 权限时使用 `sudo`。

### 1. 网络配置

> 现代 Kali 默认使用 NetworkManager 管理网络，大多数情况下自动配置即可。

```shell
# 查看网络接口和 IP（ip 命令取代了旧版 ifconfig）
ip addr show
ip route show

# 临时配置（使用 ip 命令）
sudo ip addr add 192.168.1.10/24 dev eth0
sudo ip route add default via 192.168.1.1

# 使用 nmcli 管理网络（推荐）
nmcli device status                    # 查看设备状态
nmcli connection show                  # 查看连接
nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.10/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "8.8.8.8 114.114.114.114"
nmcli connection up "Wired connection 1"  # 应用配置

# DNS 配置（现代系统由 NetworkManager 管理，不建议直接编辑 resolv.conf）
# 如需手动指定 DNS，通过 nmcli 设置或编辑连接配置文件
```

> **注意**：`ifconfig`、`route`、`netstat` 等命令属于 net-tools 包，现代 Kali 默认不再预装，已被 `ip`、`ss` 等 iproute2 工具取代。如需使用旧命令：`sudo apt install net-tools`

### 2. 更改下载源，更新软件

> Kali 现在能自动选择较快的镜像，通常无需手动修改。如需手动配置国内源：

```shell
sudo vi /etc/apt/sources.list

# Kali Rolling 源格式（注意：组件名已更新，包含 non-free-firmware）
deb https://mirrors.tuna.tsinghua.edu.cn/kali kali-rolling main non-free non-free-firmware contrib
# deb-src https://mirrors.tuna.tsinghua.edu.cn/kali kali-rolling main non-free non-free-firmware contrib
```

> 推荐国内源：
> - [清华源](https://mirrors.tuna.tsinghua.edu.cn/kali/)
> - [中科大源](https://mirrors.ustc.edu.cn/kali/)
> - [阿里云源](https://mirrors.aliyun.com/kali/)

```shell
# 更新软件
sudo apt update && sudo apt full-upgrade -y

# 自动清理旧包
sudo apt autoremove -y && sudo apt autoclean
```

> **注意**：如果出现 GPG 签名错误：
> ```shell
> wget -q -O - https://archive.kali.org/archive-key.asc | sudo apt-key add -
> # 或使用新方式
> sudo wget https://archive.kali.org/archive-key.asc -O /etc/apt/trusted.gpg.d/kali-archive-key.asc
> ```

### 3. 安装常用软件及工具

> Kali 提供了元包（metapackage）来批量安装工具，推荐按需安装：

```shell
# 最常用的工具集
sudo apt install -y kali-tools-top10

# 默认工具集（等同于默认安装）
sudo apt install -y kali-linux-default

# 大型工具集
sudo apt install -y kali-linux-large

# 中文输入法（推荐 fcitx5 + 中文输入法引擎）
sudo apt install -y fcitx5 fcitx5-chinese-addons
# 或安装 ibus
sudo apt install -y ibus ibus-libpinyin
```

> 其他常用软件：
> ```shell
> # 开发工具
> sudo apt install -y git vim tmux curl wget jq
>
> # 浏览器
> sudo apt install -y chromium firefox-esr
>
> # 文件管理
> sudo apt install -y thunar filezilla
> ```

> 浏览器插件推荐（Firefox / Chrome）：
> - **FoxyProxy** — 代理切换
> - **Wappalyzer** — 识别网站技术栈
> - **HackBar** — 安全测试辅助
> - **Cookie-Editor** — Cookie 管理
> - **User-Agent Switcher** — UA 切换

### 4. 虚拟机增强工具

```shell
# VMware 用户
sudo apt update
sudo apt install -y open-vm-tools-desktop fuse3
sudo reboot

# VirtualBox 用户
sudo apt update
sudo apt install -y virtualbox-guest-x11
sudo reboot
```

### 5. Java 环境配置

```shell
# 推荐使用 apt 安装 OpenJDK（当前 LTS 版本为 JDK 21）
sudo apt update
sudo apt install -y default-jdk

# 验证
java -version
javac -version

# 如需安装特定版本
sudo apt install -y openjdk-21-jdk

# 如需管理多个 Java 版本
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

### 6. GPU 驱动安装

```shell
# NVIDIA 驱动安装
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y nvidia-driver nvidia-cuda-toolkit

# 重启
sudo reboot

# 验证
nvidia-smi
```

> 官方文档：[https://www.kali.org/docs/general-use/install-nvidia-drivers-on-kali-linux/](https://www.kali.org/docs/general-use/install-nvidia-drivers-on-kali-linux/)

### 7. 服务管理（systemd）

> 现代 Kali 使用 **systemd** 管理服务，取代了旧版的 init.d 和 update-rc.d。

```shell
# 启动/停止/重启服务
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh

# 查看服务状态
sudo systemctl status ssh

# 开机自启 / 取消开机自启
sudo systemctl enable ssh
sudo systemctl disable ssh

# 查看所有服务
systemctl list-units --type=service

# 查看开机自启的服务
systemctl list-unit-files --type=service --state=enabled
```

### 8. 并发线程限制

```shell
# 查看当前限制
ulimit -a

# 临时修改（当前 shell 有效）
ulimit -n 800000     # 最大文件描述符数

# 永久修改：编辑 /etc/security/limits.conf
# <domain> <type> <item> <value>
# *        soft   nofile  65535
# *        hard   nofile  65535
```

### 9. 代理配置

> 渗透测试中常需要使用代理来保护隐私或绕过限制。

```shell
# proxychains-ng（强烈推荐）
sudo apt install -y proxychains4

# 编辑配置
sudo vi /etc/proxychains4.conf
```

> proxychains4 配置要点：
> ```
> # 代理模式（三选一，取消对应注释）
> dynamic_chain    # 动态代理，自动跳过失效节点
> # strict_chain   # 严格按顺序，所有节点必须可用
> # random_chain   # 随机选择代理节点
>
> proxy_dns        # DNS 也走代理
>
> # 代理列表（文件末尾添加）
> [ProxyList]
> socks5 127.0.0.1 1080
> # http 127.0.0.1 8080
> ```

```shell
# 通过代理运行命令
proxychains4 nmap -sT -Pn 192.168.1.1
proxychains4 curl https://example.com

# 全局环境变量代理（可选，添加到 ~/.bashrc 或 ~/.zshrc）
export http_proxy="http://127.0.0.1:8080"
export https_proxy="http://127.0.0.1:8080"
export all_proxy="socks5://127.0.0.1:1080"

# APT 代理配置（可选）
# 创建 /etc/apt/apt.conf.d/proxy.conf
# Acquire::http::Proxy "http://127.0.0.1:8080/";
# Acquire::https::Proxy "http://127.0.0.1:8080/";
```

> **Tor 匿名网络**：
> ```shell
> sudo apt install -y tor
> sudo systemctl start tor
> # Tor 默认 SOCKS5 代理端口为 9050
> proxychains4 curl https://check.torproject.org
> ```

### 10. Shell 配置

> Kali 2020.4+ 默认 shell 已从 Bash 切换为 **Zsh**，使用 oh-my-zsh 框架。

```shell
# 确认当前 shell
echo $SHELL

# 如需切换回 bash
chsh -s /bin/bash

# Zsh 自定义配置文件
vi ~/.zshrc
```

### 11. 节电设置（笔记本用户）

> 渗透测试系统耗电较大，笔记本用户建议：
> 1. 设置无操作挂起和关闭显示器
> 2. 降低显示器亮度
> 3. 不使用时关闭无线网卡
> 4. 安装 TLP 电源管理工具：

```shell
sudo apt install -y tlp tlp-rdw
sudo systemctl enable tlp
sudo systemctl start tlp

# 查看电池状态
sudo tlp-stat -b
```
