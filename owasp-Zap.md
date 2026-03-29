# OWASP ZAP (Zed Attack Proxy)

## 0x01 简介

> OWASP ZAP 是目前最流行的免费开源 Web 应用安全测试工具之一，由 OWASP 社区维护。
>
> - 官网：[https://www.zaproxy.org/](https://www.zaproxy.org/)
> - GitHub：[https://github.com/zaproxy/zaproxy](https://github.com/zaproxy/zaproxy)
> - 适合初学者和专业人员
> - 支持自动化扫描和手动测试
> - 内置代理拦截（类似 Burp Suite）
> - 丰富的插件市场（Marketplace）
> - 支持 API 和 CI/CD 集成

## 0x02 安装

```shell
# Kali 中已预装，如未安装：
sudo apt update
sudo apt install -y zaproxy

# 或使用 Docker
docker run -u zap -p 8080:8080 -p 8090:8090 -i ghcr.io/zaproxy/zaproxy:stable zap-webswing.sh
```

## 0x03 核心功能

### 代理拦截
- 配置浏览器代理为 `127.0.0.1:8080`（ZAP 默认监听端口）
- 拦截、查看和修改 HTTP/HTTPS 请求和响应
- 支持 WebSocket 拦截

### 主动扫描
- 自动对目标发送攻击载荷
- 检测 SQL 注入、XSS、路径遍历、命令注入等
- 支持自定义扫描策略

### 被动扫描
- 分析经过代理的所有流量
- 不向目标发送额外请求
- 检测信息泄露、不安全的 Cookie 设置、缺失的安全头等

### 爬虫 (Spider)
- 传统爬虫：解析 HTML 链接
- Ajax Spider：使用浏览器引擎爬取 JavaScript 渲染的页面

### Fuzzer
- 对参数进行模糊测试
- 支持自定义字典和载荷

## 0x04 快速开始

```
1. 启动 ZAP：在终端输入 zaproxy 或从菜单启动
2. 配置浏览器代理为 127.0.0.1:8080
3. 安装 ZAP CA 证书到浏览器（用于 HTTPS 拦截）
4. 浏览目标网站，ZAP 会自动记录流量
5. 右键点击目标 → Attack → Active Scan 开始扫描
6. 查看 Alerts 标签页中的发现
```

## 0x05 命令行使用

```shell
# 快速扫描（Baseline Scan）
docker run -t ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t https://target.com

# 完整扫描
docker run -t ghcr.io/zaproxy/zaproxy:stable zap-full-scan.py -t https://target.com

# API 扫描
docker run -t ghcr.io/zaproxy/zaproxy:stable zap-api-scan.py -t https://target.com/api/openapi.json -f openapi
```

## 0x06 与 Burp Suite 对比

| 特性 | OWASP ZAP | Burp Suite |
| --- | --- | --- |
| 价格 | 完全免费 | 社区版免费/专业版付费 |
| 开源 | 是 | 否 |
| 自动化扫描 | 支持 | 专业版支持 |
| 插件生态 | Marketplace | BApp Store |
| API/CI 集成 | 内置支持 | 专业版支持 |
| 适合人群 | 入门+专业 | 专业人员 |
