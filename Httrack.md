# HTTrack

> ⚠️ **注意**：HTTrack 仍然可用，但在现代 Web 应用（大量 JavaScript 渲染、SPA 架构）面前效果有限。

## 0x01 简介

HTTrack 是一个网站离线浏览器/镜像工具，可以将整个网站下载到本地目录，保持原有的链接结构。

- 官网：[https://www.httrack.com/](https://www.httrack.com/)
- 适用于静态或轻度动态网站的镜像
- 对现代 SPA（Single Page Application）支持有限

## 0x02 安装与使用

```shell
# 安装
sudo apt install -y httrack

# 基本使用
httrack "http://target.com" -O "/tmp/mirror" "+*.target.com/*"

# 常用参数
# -O <path>      输出目录
# -r<n>          递归深度
# -v             详细输出
# -%e0           不限制外部链接
```

## 0x03 现代替代工具

对于现代 Web 应用的信息收集，推荐使用：

| 工具 | 用途 |
| --- | --- |
| [wget](https://www.gnu.org/software/wget/) | 网站镜像（内置于大多数 Linux） |
| [GoSpider](https://github.com/jaeles-project/gospider) | 快速 Web 爬虫 |
| [Katana](https://github.com/projectdiscovery/katana) | 支持 JS 渲染的现代爬虫 |
| [hakrawler](https://github.com/hakluke/hakrawler) | 快速 Web 爬虫 |

```shell
# wget 镜像网站
wget --mirror --convert-links --page-requisites --no-parent http://target.com

# Katana（支持 headless 浏览器）
katana -u http://target.com -jc -d 3
```
