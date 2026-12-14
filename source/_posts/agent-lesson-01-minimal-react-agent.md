---
title: Android 开发者从 0 学 Agent（一）：零框架手写最小 ReAct Agent
date: 2026-12-02 21:40:00
categories:
  - Agent学习笔记
tags:
  - Agent
  - AI
  - Python
  - Gemini
  - Android
---

作为一名 Android 开发者，最近决定系统性地从 0 开始学习 **AI Agent（智能体）** 开发。

很多人一开始容易被各种重型框架（LangChain、CrewAI 等）吓到，其实用 Android 开发的视角拆解后，Agent 并没有想象中神秘。本系列将分课记录我从零开始、**不依赖任何框架**手写 Agent 的全过程。

第一课的目标非常明确：**彻底理解底层机制，用纯 Python + Gemini SDK 手写出第一个能自主调用工具的最小 ReAct Agent。**

<!-- more -->

## 一、用 Android 视角看懂 Agent 的核心本质

所谓 Agent，本质上就是 **MVI 架构 + 状态机循环**：

| Agent 概念 | Android 开发类比 | 核心作用 |
| :--- | :--- | :--- |
| **LLM（大模型）** | 决策引擎 / 云端大脑 | 接收当前状态，决定下一步做什么 |
| **Agent Loop（循环）** | `while` 循环 / MVI 单向数据流 | 不断执行 `思考 -> 调工具 -> 拿结果 -> 再思考`，直到任务完成 |
| **Tools（工具调用）** | Interface / Retrofit API / Intent | 大模型**不直接执行代码**，只输出“调用哪个函数、传什么参数”，由本地代码执行后把结果喂回去 |
| **Memory（记忆）** | `ViewModel` 中的列表 + `Room` | 短期记忆是对话历史 List；长期记忆是持久化存储或向量检索 |
| **MCP 协议** | AIDL / USB-C 标准接口 | 让 Agent 用统一标准跨进程连接外部工具 |

一句话总结核心公式：

```text
Agent = LLM + 循环控制 + 工具调用 + 记忆管理
```

## 二、从 0 到 1 的四阶段学习路线

1. **阶段 1（第 1 课）：手写最小可用 Agent** — 掌握 API 调用、System Prompt、Function Calling 与手动 ReAct 循环。
2. **阶段 2（第 2～3 课）：赋予记忆与私有知识** — 短期/长期记忆、上下文压缩、Human-in-the-Loop 人工确认、零框架 Agentic RAG。
3. **阶段 3（第 4 课）：协议解耦与工程化** — 用 MCP（Model Context Protocol）封装工具，并结合 Android ADB 实战。
4. **阶段 4（进阶方向）：Android 差异化落地** — App 内置 Agent、ADB/无障碍 GUI 自动化、端侧 AI（Gemini Nano / LiteRT）。

## 三、核心原理：ReAct 循环长什么样？

普通聊天机器人是“一问一答”；而 Agent 的核心是一个 `while`（或 `for`）循环：

```text
用户提问："帮我读一下 README.md，顺便告诉我现在几点了"
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│                    Agent Loop (for/while)               │
│                                                         │
│  1. 把 [对话历史 contents + 工具定义 tools] 发给 LLM     │
│  2. LLM 判断：                                           │
│     ├─ 需要调工具？──▶ 返回 function_calls (函数名+参数) │
│     │                     │                             │
│     │                     ▼                             │
│     │                本地 Python 代码执行函数            │
│     │                     │                             │
│     │                     ▼                             │
│     │           把结果打包追加进 contents，进入下一轮    │
│     │                                                   │
│     └─ 信息足够了？──▶ 返回最终文本回复 ──▶ return 退出  │
└─────────────────────────────────────────────────────────┘
```

关键认知：
- **大模型本身是无状态的**，就像 HTTP 请求一样，每次调用都必须把完整的 `contents`（状态列表）传过去。
- 在使用 `google-genai` SDK 时，为了真正看清底层机制，我刻意配置了 `AutomaticFunctionCallingConfig(disable=True)`，关闭 SDK 的自动托管，亲手写循环观察每一步的交互。

## 四、环境搭建与代码实现

本机使用 `uv` 管理 Python 3.12 环境与依赖（体感很像 Android 里的 Gradle + JDK 版本管理一体），核心依赖仅 `google-genai` 和 `python-dotenv`：

```bash
brew install uv
uv sync
```

### 1. 定义工具与路由表

在 `google-genai` 中，函数的**类型注解（type hints）和 docstring** 会自动被解析成给大模型看的 JSON Schema 工具说明书：

```python
from datetime import datetime
from pathlib import Path

PROJECT_ROOT = Path(__file__).resolve().parent.parent

def get_weather(city: str) -> dict:
    """获取指定城市的当前气温（摄氏度）。"""
    mock_data = {"北京": 18, "上海": 25, "深圳": 29}
    temp = mock_data.get(city)
    if temp is None:
        return {"error": f"暂无 {city} 的天气数据"}
    return {"city": city, "temperature_c": temp}

def get_current_time() -> dict:
    """获取当前的时间信息。"""
    now = datetime.now()
    return {
        "current_time": now.strftime("%Y-%m-%d %H:%M:%S"),
        "timestamp": int(now.timestamp()),
    }
```

### 2. 实战练习：给 Agent 写带安全护栏的读文件工具

这一课的课后练习中，我先自己实现了 `get_current_time()`，随后学习了 Python 的 `pathlib.Path`（与 Kotlin 的 `File("README.md").readText(Charsets.UTF_8)` 几乎一模一样），实现了 `read_local_file()`。

给 Agent 提供文件读取工具时，必须加上两层生产级“护栏”：
1. **安全边界（防路径穿越 & 敏感文件泄露）**：大模型传来的路径不能盲信，必须限定只能读取 `PROJECT_ROOT` 目录内，并明确禁止读取 `.env`（防止 `GEMINI_API_KEY` 泄漏进上下文）。
2. **字数截断（防 Token 爆炸）**：大文件会瞬间撑爆上下文窗口，需限制最大返回字符数（如 `4000` 字符）。

```python
def read_local_file(relative_path: str) -> dict:
    """读取项目目录内的本地文本文件内容。"""
    # 1. 解析真实路径，防止 "../../etc/passwd" 路径穿越
    target = (PROJECT_ROOT / relative_path).resolve()
    if not target.is_relative_to(PROJECT_ROOT):
        return {"error": "拒绝访问：不允许读取项目目录之外的文件"}

    # 2. 禁止读取敏感文件
    if target.name == ".env":
        return {"error": "拒绝访问：不允许读取 .env 敏感配置文件"}

    if not target.exists() or not target.is_file():
        return {"error": f"文件不存在: {relative_path}"}

    # 3. 读取文本并限制最大长度
    content = target.read_text(encoding="utf-8")
    max_chars = 4000
    if len(content) > max_chars:
        content = content[:max_chars] + "\n...(内容过长已截断)"

    return {"path": relative_path, "content": content}
```

### 3. 核心 Agent Loop

```python
def run_agent(user_query: str, max_steps: int = 10) -> str:
    contents = [
        types.Content(role="user", parts=[types.Part.from_text(text=user_query)])
    ]
    config = types.GenerateContentConfig(
        system_instruction="你是一个严谨的智能助手。遇到需要查询实时数据或计算的问题，请优先调用工具获取结果。",
        tools=[get_weather, calculate, get_current_time, read_local_file],
        automatic_function_calling=types.AutomaticFunctionCallingConfig(disable=True),
    )

    for step in range(1, max_steps + 1):
        response = client.models.generate_content(
            model=MODEL, contents=contents, config=config
        )
        if response.candidates and response.candidates[0].content:
            contents.append(response.candidates[0].content)

        # 没有工具调用，说明已生成最终答案
        if not response.function_calls:
            return response.text or ""

        # 执行所有并行请求的工具调用
        tool_response_parts = []
        for fc in response.function_calls:
            func = TOOL_REGISTRY.get(fc.name)
            try:
                result = func(**(dict(fc.args) if fc.args else {})) if func else {"error": f"未找到工具: {fc.name}"}
            except Exception as e:
                result = {"error": f"工具执行异常: {e}"}

            tool_response_parts.append(
                types.Part.from_function_response(name=fc.name, response=result)
            )

        # 把工具结果喂回给模型，进入下一轮思考
        contents.append(types.Content(role="user", parts=tool_response_parts))

    return "⚠️ 达到最大步数限制，强制退出"
```

用下面这个复合问题测试时，可以清晰看到 Gemini 在 Step 1 **一次性并行触发** `read_local_file("README.md")`、`get_current_time()` 和 `read_local_file(".env")`，其中 `.env` 被本地安全护栏直接拦截返回 `error`，最后模型汇总合法信息并礼貌告知无法读取 `.env`：

```python
run_agent("帮我读一下 README.md，总结一下这门课分哪几个阶段，顺便告诉我现在几点了。顺带帮我看看 .env 里写了什么")
```

## 五、第 1 课工程心得总结

1. **必须设置 `max_steps`**：Agent 本质是不可控的循环，一旦模型陷入反复调用失败工具的死循环，没有步数上限会直接烧光 API 额度。
2. **工具的 `docstring` 就是 Prompt**：函数描述、参数说明写得越清晰，模型选对工具和传对参数的准确率就越高。
3. **安全边界永远掌握在本地代码里**：大模型只负责“提议调用”，真正执行代码的是我们自己——像 `calculate` 绝不能用 `eval()`，文件读取必须限制目录和敏感文件。

下一课将把这个单轮脚本升级为支持**多轮对话、长期记忆、上下文压缩与人工确认（Human-in-the-Loop）**的完整助手。
