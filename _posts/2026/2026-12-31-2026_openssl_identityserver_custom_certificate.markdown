---
layout: post
title: "使用 OpenSSL 为 IdentityServer 生成自定义证书（CER/PFX）"
categories: [技术]
tags: [OpenSSL, IdentityServer, SSL, X509, PFX, Windows]
---

> 本文记录在 Windows 环境下使用 OpenSSL 生成自签名 X.509 证书（`.cer`）与私钥（`.key`），并将其封装为 `.pfx`（PKCS#12）证书文件供 IdentityServer 签名 Token 使用的完整步骤。

---

## 一、准备 OpenSSL 环境

### 方式一：直接使用 Git Bash（推荐，免单独安装）

如果本机已经安装了 Git（Git for Windows），其内置环境已经自带 OpenSSL，**无需单独下载安装**。直接打开 **Git Bash**，输入以下命令确认可用后即可直接操作：

```bash
openssl version
```

> **提示**：在 Git Bash 中执行交互式 `openssl` 命令时，如果遇到输入提示未立即显示或键盘交互异常，可在命令前加上 `winpty` 执行（例如 `winpty openssl req ...`）。

### 方式二：单独下载安装 Windows 版 OpenSSL

若未安装 Git 或需要使用独立版本，可前往官网下载 Windows 版 OpenSSL（本文原测试使用 **Win64 OpenSSL 1.1** 版本）：

- 下载地址：[Win32/Win64 OpenSSL](https://slproweb.com/products/Win32OpenSSL.html)

安装完成后，确保 `openssl` 已加入系统环境变量 `PATH`，或直接切换到 OpenSSL 的 `bin` 目录下操作。

---

## 二、生成私钥与 X.509 自签名证书

打开 Git Bash、PowerShell 或 CMD，执行以下命令生成 2048 位 RSA 私钥（`cas.identityserver.key`）和有效期为 365 天的自签名证书（`cas.identityserver.cer`）：

```bash
openssl req -newkey rsa:2048 -nodes -keyout cas.identityserver.key -x509 -days 365 -out cas.identityserver.cer
```

### 常用参数说明

| 参数 | 说明 |
| --- | --- |
| `-newkey rsa:2048` | 生成新的 2048 位 RSA 密钥对 |
| `-nodes` | 不对私钥文件进行加密（No DES） |
| `-keyout` | 指定输出的私钥文件名 |
| `-x509` | 输出自签名 X.509 证书而非证书签名请求（CSR） |
| `-days 365` | 证书有效期为 365 天 |
| `-out` | 指定输出的证书文件名 |

### 命令行交互示例

执行命令后，按提示依次填写证书的 Distinguished Name（DN）信息（注意 `Country Name` 必须为 2 位国家代码，如 `CN`）：

```text
writing new private key to 'cas.identityserver.key'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [XX]:CHINA
string is too long, it needs to be less than 2 bytes long
Country Name (2 letter code) [XX]:CN
State or Province Name (full name) []:CQ
Locality Name (eg, city) [Default City]:CQ
Organization Name (eg, company) [Default Company Ltd]:CL
Organizational Unit Name (eg, section) []:IT
Common Name (eg, your name or your server's hostname) []:XDB
Email Address []:xiedaibin@sina.cn
```

---

## 三、将证书与私钥封装为 PFX 文件

下面将生成的证书（`.cer`）和私钥（`.key`）封装为一个 `.pfx`（PKCS#12）文件，以便 IdentityServer 加载并正确地签名 Token：

```bash
openssl pkcs12 -export -in cas.identityserver.cer -inkey cas.identityserver.key -out cas.identityserver.pfx
```

### 命令行交互示例

执行后会提示输入并确认导出密码（示例密码：`123456`，生产环境请替换为强密码）：

```text
[root@jason ~]# openssl pkcs12 -export -in cas.identityserver.cer -inkey cas.identityserver.key -out cas.identityserver.pfx
Enter Export Password:
Verifying - Enter Export Password:
```

> **注**：示例导出密码为 `123456`，在 IdentityServer 中加载 `cas.identityserver.pfx` 时需要一并配置该密码。
