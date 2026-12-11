---
layout: post
title: "Windows 本地部署 Basalt + Qwen4-35B-A3B 实战指南（RTX 5070 Ti 16GB）"
categories: [技术]
tags: [Basalt, Qwen4, LLM, Windows, CUDA, Blackwell, "Claude Code"]
---

> 适用环境：Windows 10 (1903+) / Windows 11 x64 + NVIDIA Blackwell 架构显卡（RTX 50 系列，`sm_120`）+ 32 GB 及以上内存 + NVMe SSD。

[`jesdga95/basalt`](https://github.com/jesdga95/basalt) 是专门针对 **NVIDIA Blackwell** 优化的本地大模型推理引擎。它最大的特点是：
* 支持把显存装不下的 MoE 路由专家自动放到系统内存运行，让 16 GB 显存显卡也能流畅跑 **Qwen4-35B-A3B**。
* 原生兼容 **OpenAI** 与 **Anthropic（Claude Code 可直连）** 接口，并自带 Web 监控与聊天界面。
* 支持 `--ple-io direct`（将约 10.73 GiB 的 n-gram 词表直接从 NVMe SSD 按需读取），大幅降低 32 GB 内存机器的压力。

本文分为两部分：
1. **手动一步步安装与配置教程**（含国内下载避坑与 Claude Code 接入）
2. **直接复制给 AI Agent 的自动化部署提示词**

---

## 前置选型：官方 `NVFP4` vs 社区 `STQ-16GB` 怎么选？

在 16 GB 显存（如 RTX 5070 Ti）+ 32 GB 内存机器上，最常用的两个 `Qwen4-35B-A3B` 打包版本对比如下（精度数据源自 Basalt 官方 Quality Suite v2 同卡实测）：

| 版本 | 文件大小 | 全集 Top-1 一致率 | BF16 KLD | 16GB 显存驻留 | 读代码/长提示词 (`pp16384`) | 内存压力（`--ple-io direct`） |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **官方 `NVFP4`** | 32.02 GB | **93.71%**（`code` 子集达 **97.63%**） | **0.0721** | ~65%（其余放内存） | **~15,702 tok/s** | 较高（实测加载总内存约 7.5–19.6 GiB 区间浮动，峰值需留意虚拟内存） |
| **`STQ-3.000bpw-16GB`** | 26.56 GB | 91.22% | 0.1330 | **97.8%** | ~10,656 tok/s | **较低（约 11.5–13.6 GiB）**，非常适合 32 GB 内存开大上下文 |

* **追求最高代码细节与逻辑准确率**：选 **官方 `NVFP4`**。
* **追求极低内存占用、频繁开 128K–256K 超长上下文**：选 **`STQ-3.000bpw-16GB`**（Basalt `v0.7.3` 已原生支持）。

---

## 第一部分：手动安装与部署完整步骤

以下以部署到 `D:\basalt` 为例。

### 1. 检查硬件与安装 CUDA Toolkit 13.0
1. 确认显卡为 NVIDIA Blackwell（如 RTX 5070 Ti / 5080 / 5090），显卡驱动为 **R580 或更新分支**（可在终端运行 `nvidia-smi` 查看）。
2. 安装 **CUDA Toolkit 13.0**（官方预编译包不含 CUDA 运行库，缺少会直接报错退出码 `-1073741515` / `0xC0000135`）。
   * 可以通过 `winget` 安装或从 NVIDIA 官网下载安装到如 `D:\App\CUDA`。
3. 确认环境变量 **系统 `PATH`** 中包含 CUDA 的 DLL 目录（CUDA 13 的 `cudart64_13.dll` 与 `cublas64_13.dll` 位于 **`bin\x64`**）：
   ```text
   D:\App\CUDA\bin\x64
   D:\App\CUDA\bin
   ```
   *(修改环境变量后需重新打开终端窗口才会生效。)*

### 2. 下载 Basalt 预编译包
前往 [`jesdga95/basalt` Releases](https://github.com/jesdga95/basalt/releases) 下载最新的 Windows x64 压缩包（例如 `basalt-v0.7.3-windows-x64.zip`），解压到 `D:\basalt`，确保目录结构如下：
```text
D:\basalt\
├── bin\basalt.exe
├── data\
├── docs\
├── serve\
├── tools\
└── requirements.txt
```

在 PowerShell 中验证 CUDA 与可执行文件是否正常：
```powershell
D:\basalt\bin\basalt.exe --version
```
正常应输出 `v0.7.3`。

### 3. 配置 Python 3.12 虚拟环境与依赖
Basalt 的 HTTP 服务端（`serve/`）需要 **Python 3.12+**。如果你的全局 Python 是较新的 3.14 等版本，推荐用 `uv` 创建独立的 Python 3.12 虚拟环境：

```powershell
cd D:\basalt
# 若本机未装 Python 3.12，先用 uv 安装（也可直接用本地 Python 3.12）
uv python install 3.12
uv venv --python 3.12 .venv

# 安装官方依赖
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

验证依赖导入无报错：
```powershell
.\.venv\Scripts\python.exe -c "import numpy, jinja2, yaml, PIL, pypdf, psutil, regex, tqdm; print('OK')"
```

### 4. 高速下载 `Qwen4-35B-A3B` 模型
在 `D:\basalt` 下新建 `models` 目录。

> **避坑提示**：如果直接用 `hf download` 遇到 Xet 流量配额提示或单线程极慢，推荐使用 `aria2c` 配合国内镜像 `hf-mirror.com` 做 16 线程断点续传（务必加 `--disable-ipv6=true --async-dns=false` 防止 Windows 下 DNS 解析报错）。

**安装 `aria2`（如尚未安装）：**
```powershell
scoop install aria2
```

**下载官方 `NVFP4`（32.02 GB）：**
```powershell
mkdir D:\basalt\models -Force
aria2c -c -x 16 -s 16 -k 8M --file-allocation=none --disable-ipv6=true --async-dns=false --no-conf --all-proxy="" --max-tries=0 --retry-wait=5 -d "D:\basalt\models" -o "Qwen4-35B-A3B-NVFP4.basalt" "https://hf-mirror.com/jesdga/Qwen4-35B-A3B-Basalt/resolve/main/Qwen4-35B-A3B-NVFP4.basalt"
```

*(如果改用 `STQ-3.000bpw-16GB`，把地址换成 `https://hf-mirror.com/florian862-art/Qwen4-35B-A3B-STQ-Basalt/resolve/main/Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt` 即可。)*

### 5. 创建配置文件与一键启动脚本

在 `D:\basalt\basalt_config.json` 写入以下配置（v2 格式）：

```json
{
  "version": 2,
  "models": [
    {
      "model": "models/Qwen4-35B-A3B-NVFP4.basalt",
      "alias": "qwen4",
      "gpu": "0",
      "kv": "int8",
      "max-context": 32768,
      "ple-io": "direct",
      "vision": "dynamic"
    }
  ],
  "server": {
    "host": "127.0.0.1",
    "port": 8080
  }
}
```

**关键参数说明：**
* `"kv": "int8"`：KV 显存比 `fp16` 减半且精度几乎无损；如果把 `"max-context"` 调到 `131072` 或 `262144`，可改用 `"nvfp4"` 进一步省 KV 显存。
* `"ple-io": "direct"`：直接从 SSD 流式读取 10.73 GiB 的 n-gram 表，32 GB 物理内存下**强烈建议保持 `direct`**，避免开 `ram` 挤爆内存。
* `"vision": "dynamic"`：按需调用视觉编码，空闲时不占显存（若电脑 `PATH` 中有 FFmpeg，还能自动支持视频输入）。

再新建一键启动脚本 `D:\basalt\start-qwen4.bat`：

```bat
@echo off
cd /d "%~dp0"
set "PATH=D:\App\CUDA\bin\x64;D:\App\CUDA\bin;%PATH%"
echo Starting Basalt with Qwen4-35B-A3B-NVFP4...
echo Web UI and OpenAI/Anthropic API will be at: http://127.0.0.1:8080
"%~dp0bin\basalt.exe" serve --config "%~dp0basalt_config.json" %*
pause
```

### 6. 启动、验证与常见客户端接入

双击 `start-qwen4.bat`，等待控制台打印 `[server] weights loaded` 即可使用（RTX 5070 Ti + 32GB RAM 实测约 10 秒加载完成，显存占用 ~12.1 GiB、内存 ~7.5 GiB，DFlash 2 加速生成代码实测可达 **330+ tok/s**）。

* **浏览器聊天 & 监控台**：打开 `http://127.0.0.1:8080/`
* **OpenAI 兼容客户端（Cherry Studio / Cline / Continue / Python SDK）**：
  * Base URL：`http://127.0.0.1:8080/v1`
  * Model：`qwen4`
  * API Key：任意非空字符（如 `local`）
* **Claude Code 直连（无需中转代理）**：
  Basalt 原生兼容 `/v1/messages` 并识别 `x-claude-code-session-id` 缓存槽位，在 PowerShell 中执行后启动 `claude`：
  ```powershell
  $env:ANTHROPIC_BASE_URL = "http://127.0.0.1:8080"
  $env:ANTHROPIC_AUTH_TOKEN = "local"
  $env:ANTHROPIC_MODEL = "qwen4"
  $env:ANTHROPIC_DEFAULT_OPUS_MODEL = "qwen4"
  $env:ANTHROPIC_DEFAULT_SONNET_MODEL = "qwen4"
  $env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "qwen4"
  claude
  ```

### 7. Windows 32 GB 内存排坑提示
* **提交内存（Commit Charge）不足**：Windows 会把 GPU 显存分配和 CPU 锁页内存都算进系统提交内存。如果加载模型时提示 Commit 不足，将 Windows 虚拟内存（页面文件）改为 **初始 `32768` MB、最大 `49152` MB**（不要把最大值死锁在 32 GB）并重启即可。
* **桌面显卡超时（TDR）**：若单卡兼顾显示器且遇到长推理驱动重置，可在注册表 `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers` 适当调大 `TdrDelay`。

---

## 第二部分：直接复制给 AI Agent 的部署提示词

如果你使用的是具备命令行执行能力的 AI Agent（如 Antigravity、Claude Code、Codex、Cursor Agent 等），可以直接复制下面这段提示词发给它，让它帮你全自动检查环境、部署并跑通测试：

```markdown
请帮我在当前 Windows 电脑上检查环境并部署本地大模型推理引擎 Basalt（https://github.com/jesdga95/basalt）来运行 Qwen4-35B-A3B，完成后让我可以直接使用。请按以下流程执行，并在每一步确认关键条件：

1. **环境与硬件预检**
   - 检查操作系统版本、CPU、物理内存容量、磁盘各分区剩余空间（优先选择空间充足的非系统盘如 D 盘）。
   - 运行 `nvidia-smi` 检查显卡型号（需 NVIDIA Blackwell 架构，如 RTX 50 系列 `sm_120`）、显存大小与驱动版本（需 R580+）。
   - 检查本机是否已安装 CUDA Toolkit 13.x（注意检查 `CUDA\bin\x64` 下的 `cudart64_13.dll` 和 `cublas64_13.dll` 是否在系统 `PATH` 中），以及 Python（需 3.12+，如全局版本过高或缺失可使用 `uv` 管理 Python 3.12）。
   - 检查当前 Windows 虚拟内存（页面文件）和剩余 Commit Charge，评估是否存在内存不足风险并给出提示。

2. **与我确认关键选择**
   - 在下载模型前，先向我汇报硬件检查结果和缺口（如是否缺 CUDA 13 需要我安装或由你通过 `winget` 安装）。
   - 根据我的显存与内存容量，简明对比 `Qwen4-35B-A3B-NVFP4.basalt`（官方高精度，32.02 GB）与 `Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt`（16GB 显存省内存版，26.56 GB），由我确认安装目录和要下载的模型版本。

3. **部署程序与 Python 环境**
   - 从 GitHub Releases 下载最新的 `basalt-v*-windows-x64.zip` 并解压到目标目录（如 `D:\basalt`），确保 `.venv` 与 `bin\basalt.exe` 同在根目录。
   - 使用 Python 3.12 创建 `.venv` 虚拟环境并安装 `requirements.txt` 中的依赖，运行 `bin\basalt.exe --version` 验证 CUDA 动态库加载正常（无 `0xC0000135` 报错）。

4. **高速下载模型**
   - 检查本机网络环境与代理设置，对比直连/镜像（如 `hf-mirror.com`）与代理的实际下载速率；若默认 `hf` 工具遭遇限流或单线程过慢，优先使用 `aria2c`（配合 `-c -x 16 -s 16 --file-allocation=none --disable-ipv6=true --async-dns=false`）多线程断点续传下载所选 `.basalt` 模型到 `models\` 目录，并在完成后校验文件字节大小。

5. **配置、启动与端到端实测**
   - 按 `version: 2` 规范生成 `basalt_config.json`（模型别名设为 `qwen4`，针对我的显存/内存合理配置 `kv`、`max-context`、`ple-io: "direct"` 和 `vision: "dynamic"`），并编写带 CUDA `PATH` 的一键启动脚本 `start-qwen4.bat`。
   - 启动服务后轮询 `/health` 确认 `"loaded": true`，分别实测 OpenAI `/v1/chat/completions` 与 Anthropic `/v1/messages` 接口（输出一段简单代码并记录生成速度 `tok/s`）。
   - 最后告诉我 Web UI 地址、OpenAI / Anthropic API 接入参数、Claude Code 环境变量映射方式，以及是否需要调整虚拟内存或上下文长度的建议。
```
