# 熟悉Kali环境

### 这里我们主要学习熟悉 Linux 的命令环境及简单 Bash/Zsh 脚本的编写

> ⚠️ Kali 2020.4+ 默认 shell 为 Zsh（兼容大部分 Bash 语法），且默认不再使用 root 用户，需要时使用 `sudo`。

#### 1. 必修指令

```shell
# 文件操作
ls, cd, pwd, cat, less, head, tail, cp, mv, rm, mkdir, find, locate

# 进程管理
top, htop, ps, kill, jobs, bg, fg

# 网络（现代命令优先）
ip addr, ip route, ss, curl, wget, dig, nslookup

# 文本处理
grep, awk, sed, sort, uniq, cut, wc, tr, jq

# 系统信息
uname, whoami, id, hostname, df, du, free, lsb_release

# 编辑器
vi/vim, nano

# 权限与用户
chmod, chown, sudo, su
```

> **注意**：旧版命令与现代替代：
> | 旧命令 | 现代替代 | 说明 |
> | --- | --- | --- |
> | `ifconfig` | `ip addr` | 查看网络接口 |
> | `route` | `ip route` | 查看/管理路由 |
> | `netstat` | `ss` | 查看网络连接 |
> | `arp` | `ip neigh` | 查看 ARP 缓存 |
>
> 如需使用旧命令：`sudo apt install net-tools`

#### 2. 管道符与重定向

```shell
|      # 管道，将前一个命令的输出传给后一个命令
&      # 后台运行
&&     # 前一个命令成功才执行后面的
||     # 前一个命令失败才执行后面的
>      # 输出重定向（覆盖）
>>     # 输出重定向（追加）
<      # 输入重定向
2>     # 错误输出重定向
2>&1   # 将标准错误合并到标准输出
```

#### 3. 常用操作示例

```shell
# 查看进程
ps aux | grep ssh

# 查看网络连接（现代方式）
ss -tunlp                                  # 查看所有监听端口
ss -tunp | grep -v '127.0.0.1\|::1'       # 查看外部连接

# 提取外部连接 IP
ss -tn | awk '{print $5}' | grep -v 'Local\|Address' | cut -d: -f1 | sort -u

# 修改 MAC 地址
sudo ip link set eth0 down
sudo macchanger -r eth0                    # 随机 MAC
sudo ip link set eth0 up

# 挂载 ISO
sudo mount -o loop kali.iso /media/cdrom

# 文件查找
find / -iname "nmap" 2>/dev/null           # 不区分大小写查找
find . -name "*.conf" -exec cp {} /tmp/ \;
which nmap                                  # 查找可执行文件位置
whereis nmap                                # 查找二进制/源码/手册

# 查看系统日志（systemd journal）
journalctl -xe                             # 查看最近日志
journalctl -u ssh                          # 查看 ssh 服务日志
```

#### 4. Shell 脚本编写

```bash
#!/bin/bash

# 99 乘法表
for n in $(seq 9); do
    for m in $(seq $n); do
        printf "%d*%d=%-4d" $m $n $((m * n))
    done
    echo
done
```

```bash
#!/bin/bash

# Ping 扫描一个 C 段
subnet="${1:-192.168.0}"
for n in $(seq 1 254); do
    ping -c 1 -W 1 "$subnet.$n" 2>/dev/null | grep "ttl=" | awk '{print $4}' | tr -d ':' &
done
wait
echo "扫描完成"
```

```bash
#!/bin/bash

# 从文件读取目标并使用 nmap 扫描
while IFS= read -r line; do
    if [[ "$line" =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
        ip="$line"
    else
        port="$line"
        nmap -p"$port" -sV "$ip"
    fi
done < targets.txt
```

#### 5. 常用快捷键

```
Ctrl+C    中断当前命令
Ctrl+Z    挂起当前命令（可用 bg/fg 恢复）
Ctrl+D    退出当前 shell
Ctrl+L    清屏
Ctrl+R    搜索历史命令
Tab       自动补全
```
