# Kali Linux的安装

## 安装必知：

> 1. 安装工具：光盘，镜像，U盘，电脑，手机，按需选工具（U盘至少 8GB 推荐 16GB+）
> 2. 支持安装设备：U盘移动、手机、电脑、虚拟机、WSL、Docker、云平台
> 3. 安装选择项:
>    1. **live** — 体验版，可以通过启动 U 盘来运行 Kali Linux。缺点：不可以安装新的软件包或保存更新修改
>    2. **live usb persistence** — 制作 U 盘移动版系统（数据持久化）
>    3. **live usb encrypted persistence** — 制作加密 U 盘移动版系统
>    4. **install** — 直接安装，字符界面
>    5. **graphical install** — 图形化安装

> ⚠️ **重要变更（2020.1+）**：Kali Linux 不再默认使用 root 用户。
> - 预构建虚拟机镜像默认用户名/密码：**`kali` / `kali`**
> - 安装版在安装过程中会提示你创建普通用户
> - 需要 root 权限时使用 `sudo`

### 1. 虚拟机安装

> #### 方式1：从 ISO 安装
>
> > 下载地址：[https://www.kali.org/get-kali/#kali-installer-images](https://www.kali.org/get-kali/#kali-installer-images)
> >
> > 和其它系统一样的安装步骤，安装完成后建议安装对应虚拟化平台的增强工具。
> >
> > VMware 用户推荐安装 open-vm-tools：
> > ```shell
> > sudo apt update
> > sudo apt install -y open-vm-tools-desktop fuse3
> > sudo reboot
> > ```
> >
> > VirtualBox 用户安装增强功能包：
> > ```shell
> > sudo apt update
> > sudo apt install -y virtualbox-guest-x11
> > sudo reboot
> > ```

> #### 方式2：直接使用官方预构建虚拟机镜像（推荐新手）
>
> > 下载地址：[https://www.kali.org/get-kali/#kali-virtual-machines](https://www.kali.org/get-kali/#kali-virtual-machines)
> >
> > 提供 VMware、VirtualBox、Hyper-V、QEMU 等格式。
> >
> > VMware 可以直接双击 `.vmx` 配置文件打开；VirtualBox 双击 `.vbox` 文件或导入 `.ova`。
> >
> > 默认用户名/密码：**`kali` / `kali`**

### 2. 电脑硬盘安装

> 使用 ISO 刻录工具（如 balenaEtcher、Rufus、Ventoy）制作启动 U 盘，重启电脑，进入 BIOS，选择 U 盘启动项，按提示安装即可。
>
> 推荐工具：
> - **[balenaEtcher](https://etcher.balena.io/)** — 跨平台，操作简单
> - **[Ventoy](https://www.ventoy.net/)** — 支持多 ISO 共存
> - **[Rufus](https://rufus.ie/)** — Windows 下功能强大

### 3. 通过 Docker 安装

> 官方文档：[https://www.kali.org/docs/containers/using-kali-docker-images/](https://www.kali.org/docs/containers/using-kali-docker-images/)
>
> ```shell
> # 拉取官方镜像
> docker pull kalilinux/kali-rolling
>
> # 运行容器
> docker run --tty --interactive kalilinux/kali-rolling
>
> # 容器内安装工具集（官方镜像默认不含安全工具）
> apt update && apt install -y kali-tools-top10
> ```
>
> 常用元包（metapackage）：
> - `kali-tools-top10` — 最常用的 10 个工具
> - `kali-linux-default` — 默认安装的所有工具
> - `kali-linux-large` — 大型工具集
> - `kali-linux-everything` — 所有工具（体积很大）

### 4. WSL 安装（Windows 用户推荐）

> Windows 10/11 用户可以通过 WSL (Windows Subsystem for Linux) 安装 Kali：
>
> ```powershell
> # PowerShell 中执行
> wsl --install -d kali-linux
> ```
>
> 安装完成后可以安装图形界面（Win-KeX）：
> ```shell
> sudo apt update
> sudo apt install -y kali-win-kex
> # 启动图形界面
> kex --win -s
> ```
>
> 官方文档：[https://www.kali.org/docs/wsl/wsl-preparations/](https://www.kali.org/docs/wsl/wsl-preparations/)

### 5. 手机安装

> - **方式1**：使用 **Kali NetHunter**（推荐）
>   - 官方下载：[https://www.kali.org/get-kali/#kali-mobile](https://www.kali.org/get-kali/#kali-mobile)
>   - 有三种版本：NetHunter（需 root）、NetHunter Rootless（免 root）、NetHunter Lite
>   - 官方文档：[https://www.kali.org/docs/nethunter/](https://www.kali.org/docs/nethunter/)
>
> - **方式2**：使用 **Linux Deploy**（需 root）在 Android 上部署完整 Kali
>
> - **方式3**：使用 **Termux** + **proot-distro** 安装（免 root）
>   ```shell
>   pkg install proot-distro
>   proot-distro install kali
>   proot-distro login kali
>   ```

### 6. 持久加密USB安装

> 知识铺垫：
> ```
> LUKS: Linux Unified Key Setup
>   后端：dm-crypt
>   前端：cryptsetup
>   磁盘分区加密规范
>   不依赖于操作系统的磁盘级加密
> ```
>
> 安装步骤：
> > 1. 刻录启动 U 盘
> > 2. 为 U 盘创建额外分区
> > 3. 使用 LUKS 加密分区
> > 4. 打开加密分区
> > 5. 格式化加密分区 + 卷标
> > 6. 挂载加密分区，并创建 persistence.conf 文件
> > 7. 使用 U 盘启动，选中 `live usb encrypted persistence` 即可
>
> 具体过程（Linux 为例）：
> ```shell
> # 刻录 ISO 到 U 盘（sdb 为你的 U 盘设备）
> sudo dd if=kali-linux-*.iso of=/dev/sdb bs=4M status=progress
>
> # 创建额外分区（使用 parted 或 fdisk）
> sudo parted /dev/sdb
> (parted) print
> (parted) mkpart primary <end_of_iso> 100%
> (parted) quit
>
> # LUKS 加密分区
> sudo cryptsetup --verbose --verify-passphrase luksFormat /dev/sdb3
> sudo cryptsetup luksOpen /dev/sdb3 usb_persist
>
> # 格式化并配置
> sudo mkfs.ext4 -L persistence /dev/mapper/usb_persist
> sudo mkdir -p /mnt/usb
> sudo mount /dev/mapper/usb_persist /mnt/usb
> echo "/ union" | sudo tee /mnt/usb/persistence.conf
>
> # 清理
> sudo umount /mnt/usb
> sudo cryptsetup luksClose usb_persist
>
> # 重启，选择 U 盘启动，选中 live usb encrypted persistence 即可
> ```
>
> 官方文档：[https://www.kali.org/docs/usb/usb-persistence-encryption/](https://www.kali.org/docs/usb/usb-persistence-encryption/)

### 7. 云平台安装

> Kali 官方提供多个云平台的部署支持：
> - **AWS**：在 AWS Marketplace 搜索 "Kali Linux"
> - **Azure**：在 Azure Marketplace 搜索 "Kali Linux"
> - **Linode / DigitalOcean** 等也有社区镜像
>
> 官方文档：[https://www.kali.org/docs/cloud/](https://www.kali.org/docs/cloud/)
