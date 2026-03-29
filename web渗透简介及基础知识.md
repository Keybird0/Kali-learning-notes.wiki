# Web渗透简介及基础知识

## 0x01 Web 安全概述

> Web 应用已成为最主要的攻击面之一。了解 Web 安全是渗透测试的核心技能。

### OWASP Top 10（2021 版）

> [OWASP Top 10](https://owasp.org/www-project-top-ten/) 是 Web 应用安全领域最权威的风险分类：

| 排名 | 风险类型 | 说明 |
| --- | --- | --- |
| A01 | 失效的访问控制 | 权限绕过、IDOR、越权访问 |
| A02 | 加密机制失效 | 敏感数据明文传输/存储、弱加密 |
| A03 | 注入 | SQL注入、命令注入、LDAP注入等 |
| A04 | 不安全设计 | 架构层面的安全缺陷 |
| A05 | 安全配置错误 | 默认配置、目录列表、错误信息泄露 |
| A06 | 自带缺陷和过时的组件 | 使用已知漏洞的第三方库/框架 |
| A07 | 身份识别和认证失效 | 弱密码、会话管理缺陷、暴力破解 |
| A08 | 软件和数据完整性故障 | 不安全的反序列化、CI/CD完整性 |
| A09 | 安全日志和监控失效 | 缺乏日志记录和告警 |
| A10 | 服务端请求伪造(SSRF) | 服务端发起非预期的请求 |

## 0x02 Web 技术基础

### HTTP 协议

> - **HTTP/1.1**：最广泛使用的版本
> - **HTTP/2**：二进制协议、多路复用、头部压缩
> - **HTTP/3**：基于 QUIC（UDP），更快的连接建立

### 常见 HTTP 方法
```
GET      — 获取资源
POST     — 提交数据
PUT      — 更新资源
DELETE   — 删除资源
PATCH    — 部分更新
OPTIONS  — 查询支持的方法（CORS 预检请求）
HEAD     — 只获取响应头
```

### 重要的 HTTP 头
```
Cookie / Set-Cookie      — 会话管理
Authorization            — 认证信息（Bearer Token、Basic Auth）
Content-Type             — 请求/响应体格式
X-Forwarded-For          — 客户端真实 IP（代理场景）
Referer                  — 来源页面
User-Agent               — 客户端标识
```

### 重要的安全响应头
```
Content-Security-Policy (CSP)           — 防止 XSS
X-Content-Type-Options: nosniff         — 防止 MIME 嗅探
X-Frame-Options: DENY/SAMEORIGIN        — 防止点击劫持
Strict-Transport-Security (HSTS)        — 强制 HTTPS
X-XSS-Protection                        — 浏览器 XSS 过滤（已弃用）
```

## 0x03 常见 Web 漏洞类型

### 注入类
- **SQL 注入** — 通过注入 SQL 语句操纵数据库
- **命令注入** — 通过注入系统命令执行任意操作
- **LDAP 注入** — 注入 LDAP 查询语句
- **模板注入 (SSTI)** — 注入服务端模板引擎代码

### 客户端攻击
- **XSS（跨站脚本）** — 注入恶意 JavaScript 到页面
- **CSRF（跨站请求伪造）** — 诱使用户执行非预期操作
- **点击劫持** — 通过透明 iframe 劫持用户点击

### 认证与授权
- **暴力破解** — 穷举用户名/密码
- **会话劫持** — 窃取或伪造 Session/Token
- **IDOR** — 不安全的直接对象引用（越权访问）
- **JWT 攻击** — 伪造或篡改 JSON Web Token

### 服务端
- **SSRF（服务端请求伪造）** — 利用服务端发起内网请求
- **XXE（XML 外部实体注入）** — 通过 XML 解析读取文件/SSRF
- **文件上传漏洞** — 上传 WebShell 获取服务器控制权
- **反序列化漏洞** — 通过恶意序列化数据执行代码

### 信息泄露
- **目录遍历** — 读取服务器上的任意文件
- **源码泄露** — .git/.svn 目录暴露、备份文件泄露
- **错误信息泄露** — 详细的错误堆栈暴露系统信息

## 0x04 Web 渗透测试工具

### 必备工具

| 工具 | 用途 | 类型 |
| --- | --- | --- |
| [Burp Suite](https://portswigger.net/burp) | Web 代理/扫描/测试 | 商业（社区版免费） |
| [OWASP ZAP](https://www.zaproxy.org/) | Web 代理/扫描 | 免费开源 |
| [SQLMap](https://sqlmap.org/) | SQL 注入自动化 | 免费开源 |
| [Nmap](https://nmap.org/) | 端口/服务扫描 | 免费开源 |

### 信息收集
| 工具 | 用途 |
| --- | --- |
| [ffuf](https://github.com/ffuf/ffuf) | 目录/文件 Fuzz |
| [dirsearch](https://github.com/maurosoria/dirsearch) | 目录扫描 |
| [Gobuster](https://github.com/OJ/gobuster) | 目录/DNS/VHost 枚举 |
| [Nikto](https://github.com/sullo/nikto) | Web 服务器扫描 |
| [whatweb](https://github.com/urbanadventurer/WhatWeb) | 网站指纹识别 |
| [Wappalyzer](https://www.wappalyzer.com/) | 技术栈识别（浏览器插件） |

### 漏洞扫描
| 工具 | 用途 |
| --- | --- |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | 模板驱动的漏洞扫描 |
| [Nikto](https://github.com/sullo/nikto) | Web 服务器漏洞扫描 |
| [WPScan](https://github.com/wpscanteam/wpscan) | WordPress 专用扫描 |

### 利用工具
| 工具 | 用途 |
| --- | --- |
| [SQLMap](https://sqlmap.org/) | SQL 注入利用 |
| [XSStrike](https://github.com/s0md3v/XSStrike) | XSS 检测与利用 |
| [Commix](https://github.com/commixproject/commix) | 命令注入利用 |

## 0x05 学习资源

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — 最佳 Web 安全免费课程
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — Web 安全测试标准
- [HackTricks](https://book.hacktricks.xyz/) — 渗透测试技巧大全
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) — 各类漏洞的 Payload 集合
