---
title: Android 开发者从 0 学 Agent（四）：用 MCP 协议打造 Android ADB 调试助手
date: 2026-12-10 22:30:00
categories:
  - Agent学习笔记
tags:
  - Agent
  - AI
  - MCP
  - Android
  - ADB
  - Python
---

回头看前 3 课，所有工具函数（查天气、记备忘录、搜知识库）都**硬编码在 Agent 自己的代码里**。如果我们写了一套顺手的 Android ADB 调试工具，既想给自己写的 Gemini Agent 用，又想直接插到 Cursor、Claude Desktop 或其他 AI IDE 里复用，难道每换一个宿主都要复制粘贴一遍代码吗？

第 4 课通过业界标准协议 **MCP（Model Context Protocol）** 彻底解决工具解耦问题，并结合我的 Android 本行，亲手写了一个跨进程的 **Android ADB 调试助手**。

<!-- more -->

## 一、用 Android 的 AIDL 秒懂 MCP 架构

**MCP（Model Context Protocol）** 就是 AI 时代的 **AIDL / USB-C 标准接口**。它把“Agent 大脑”和“外部工具”彻底拆成两个独立进程，通过标准 JSON-RPC 通信：

```text
┌─────────────────────────────────────┐         ┌──────────────────────────────────────┐
│   MCP Client + Gemini Agent (进程A)  │         │   Android ADB MCP Server (进程B)     │
│   mcp_agent.py                      │         │   android_mcp_server.py              │
│                                     │  stdio  │                                      │
│  · 一行 adb 代码都没有               │ ◀═════▶ │  · 一行 Gemini / LLM 代码都没有       │
│  · list_tools() 动态发现工具清单     │ JSONRPC │  · 用 @mcp.tool() 暴露 ADB 工具      │
│  · call_tool() 跨进程调用            │         │  · 自动调用本机 Android SDK 的 adb    │
└─────────────────────────────────────┘         └──────────────────────────────────────┘
```

这种架构最大的魅力在于**热插拔与跨客户端复用**：今天写的 `android_mcp_server.py` 是一个标准 MCP Server，以后不改一行代码就能接入任何支持 MCP 的 AI 客户端。

## 二、服务端实现：`android_mcp_server.py`

基于官方 MCP Python SDK v2 的 `MCPServer`，通过 `@mcp.tool()` 装饰器对外暴露工具（体感极像 Retrofit 或 AIDL 接口声明）。

我首先实现了 5 个 Android 日常开发高频工具：
- `list_android_devices`：列出已连接的真机或模拟器
- `get_device_info`：查询品牌、型号、Android 版本、SDK API Level、分辨率和电量
- `get_current_activity`：通过 `dumpsys activity activities` 定位当前前台 App 与 Activity
- `list_installed_packages`：按关键字过滤第三方应用包名
- `read_logcat_errors`：拉取最近 Error 级 logcat（配合 `-d` 非阻塞模式与行数上限），让 Gemini 直接帮忙诊断崩溃

核心封装片段如下：

```python
from mcp.server.mcpserver import MCPServer
import subprocess
import sys

mcp = MCPServer("android-adb-assistant")

def _run_adb(args: list[str], serial: str = "", timeout: int = 10) -> dict:
    """安全执行 adb 子命令（使用参数列表而非 shell=True，防止命令注入）。"""
    adb_bin = _find_adb()
    cmd = [adb_bin]
    if serial.strip():
        cmd.extend(["-s", serial.strip()])
    cmd.extend(args)

    proc = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout, check=False)
    if proc.returncode != 0:
        return {"ok": False, "error": (proc.stderr or proc.stdout).strip()}
    return {"ok": True, "output": proc.stdout.strip()}

if __name__ == "__main__":
    # ⚠️ 日志必须写到 stderr，绝不能污染 stdout！
    print("[android-adb-mcp] MCP Server 正在通过 stdio 启动...", file=sys.stderr)
    mcp.run(transport="stdio")
```

### 两个必须牢记的工程避坑点

1. **绝不能在 `stdio` 模式下用 `print()` 打日志**：`stdout` 专门用于收发 JSON-RPC 协议帧，任何普通 `print()` 都会把协议流冲坏导致通信失败，调试日志必须输出到 `sys.stderr`。
2. **严防命令注入**：始终用 `subprocess.run(cmd_list, shell=False)` 传参列表，绝不把大模型传来的字符串直接拼接到 shell 命令里执行。

## 三、客户端实现：`mcp_agent.py`

客户端文件里**一行 ADB 代码都没有**，完整生命周期非常清晰：
1. `stdio_client(server_params)` 拉起 MCP Server 子进程；
2. `await session.initialize()` 完成协议握手；
3. `await session.list_tools()` **动态拉取** Server 暴露的所有工具及 JSON Schema；
4. 把 MCP 的 Tool Schema 转换成 Gemini 的 `types.FunctionDeclaration`；
5. 当 Gemini 决定调用工具时，通过 `await session.call_tool(func_name, arguments=func_args)` 跨进程执行，并把结果喂回模型。

```python
def _mcp_tools_to_gemini_tool(mcp_tools) -> types.Tool:
    declarations = []
    for tool in mcp_tools:
        schema = getattr(tool, "input_schema", None) or getattr(tool, "inputSchema", None)
        declarations.append(
            types.FunctionDeclaration(
                name=tool.name,
                description=tool.description or "",
                parameters_json_schema=schema,
            )
        )
    return types.Tool(function_declarations=declarations)
```

> 另外一个小细节：`google-genai` 的 `generate_content` 是同步网络调用，在 `async def chat()` 中用 `await asyncio.to_thread(...)` 放进后台线程执行，避免阻塞 `asyncio` 事件循环（就像 Android 里不能阻塞主线程一样）。

## 四、热插拔挑战 & 真实踩坑复盘：`open_url_on_device`

为了亲身体验 MCP 解耦的威力，我在课后挑战中**只修改了 `android_mcp_server.py`，完全没碰 `mcp_agent.py` 一行代码**，新增了一个让手机打开指定网页或 DeepLink 的工具 `open_url_on_device`。

第一次写完测试让它打开 `https://www.baidu.com` 时，ADB 提示解析 URL 出错，排查后发现了 3 个有意思的小笔误：

```python
# ❌ 初版报错写法：
# 1) url 误传给了 serial（被拼成了 adb -s https://www.baidu.com）
# 2) -l 写错了，指定 Intent Action 应该是 -a
# 3) "ndroid.intent.action.VIEW" 漏了开头的 a
res = _run_adb(
    ["shell", "am", "start", "-l", "ndroid.intent.action.VIEW", "-d"], serial=url
)
```

同时还顺带学到了一个 **Android ADB 的隐蔽坑**：`adb shell` 会把参数传给手机内部的 `sh` 再解析一次，如果 URL 或 DeepLink 里带有 `&`（如 `https://example.com?a=1&b=2`），手机 shell 会把 `&` 当成后台运行符截断地址！用标准库 `shlex.quote(url)` 包一层即可彻底避免：

```python
@mcp.tool()
def open_url_on_device(url: str, serial: str = "") -> dict:
    """在 Android 设备上通过 Intent 打开指定网页 URL 或 DeepLink。"""
    res = _run_adb(
        [
            "shell", "am", "start",
            "-a", "android.intent.action.VIEW",
            "-d", shlex.quote(url),
        ],
        serial=serial,
    )
    if not res["ok"]:
        return res
    return {"ok": True, "url": url, "output": res["output"]}
```

改完重新启动 `mcp_agent.py`，终端立刻打印：`✅ MCP 连接成功！动态发现 6 个工具`，一句“帮我打开 https://www.baidu.com”直接唤起了手机浏览器——真正体会到了标准协议热插拔的爽感！

## 五、四课阶段小结与后续方向

走到第 4 课，从 0 到 1 亲手打通了现代 Agent 开发的四大核心支柱：
1. **ReAct Loop & Function Calling**（第 1 课）
2. **Memory、上下文压缩与 Human-in-the-Loop**（第 2 课）
3. **Agentic RAG 语义检索**（第 3 课）
4. **MCP 跨进程工具解耦 + Android ADB 实战**（第 4 课）

接下来计划继续往进阶方向探索：**多智能体协作（Multi-Agent）、生产级编排框架（Google ADK / LangGraph）、Agent 评测体系（Evals）**，以及把这些能力进一步反哺到 Android 端侧场景中。
