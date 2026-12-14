---
title: Android 开发者从 0 学 Agent（二）：多轮对话记忆、上下文压缩与人工确认
date: 2026-12-03 22:45:00
categories:
  - Agent学习笔记
tags:
  - Agent
  - AI
  - Python
  - Gemini
  - Memory
---

在第 1 课跑通了单轮 ReAct Agent 后，第 2 课聚焦于**从“玩具脚本”迈向“可连续交互的实用助手”**所必须解决的四个工程问题：多轮对话状态持有、短期与长期记忆分离、上下文窗口压缩，以及高风险写操作的人工确认机制。

<!-- more -->

## 一、第 2 课升级的 4 个核心能力

继续用 Android 开发的视角来类比这一课的架构演进：

| 新能力 | Android 类比 | 设计目的 |
| :--- | :--- | :--- |
| **1. `MemoryAgent` 类 + REPL 循环** | `ViewModel` 持久持有 `UiState` | 跨轮次保留 `contents` 历史与累计 Token 统计 |
| **2. 短期记忆 vs 长期记忆** | 内存 `List` vs `SharedPreferences / Room` | 短期记忆存当前会话；长期记忆通过工具持久化到 `memory_notes.json` |
| **3. 上下文窗口压缩** | `LruCache` + 摘要归档 | 防止对话越来越长导致 Token 爆炸或超窗 |
| **4. 人工确认 + 错误自愈** | 敏感权限弹窗 + 优雅降级 | 写操作执行前需用户 `[y/N]` 授权；工具报错时把错误喂回模型自我修正 |

## 二、长期记忆：让 Agent 跨会话“记住你”

在内存中维护 `self.contents` 只是**短期记忆**，一旦重启进程或 `/clear` 就会丢失。

为了让信息跨会话留存，我们把本地 JSON 文件（`memory_notes.json`）封装成 3 个工具暴露给 Agent：
- `save_note(key, value)`：保存偏好、身份或待办（写操作）
- `list_notes()`：读取所有已保存的长期记忆（只读操作）
- `delete_note(key)`：删除指定记忆（写操作）

当用户清空短期记忆后再问“你知道我是做什么的吗？”，Agent 会主动调用 `list_notes()` 从磁盘找回信息。

## 三、关键踩坑点：上下文压缩为什么不能直接列表切片？

这是第 2 课收获最大的一个实战细节。

很多人做历史消息裁剪时，容易顺手写一句：

```python
self.contents = self.contents[-6:]  # ❌ 危险写法！
```

在普通纯文本聊天中这样写没问题，但在 **Agent** 里会直接引发 API 报错！原因在于 Agent 的对话历史里夹杂着成对出现的消息：
- `model` 发出的 `function_call`
- `user` 回传的 `function_response`

如果按固定条数粗暴切片，极有可能把一对 `function_call` 和 `function_response` 从中间拦腰截断，导致协议结构非法。

### 正确做法：按“真实用户轮次”裁剪 + 摘要折叠

先通过 `_is_real_user_turn()` 区分**真正的用户输入**和**工具返回结果**：

```python
def _is_real_user_turn(self, content: types.Content) -> bool:
    """判断一条 Content 是真正的用户输入，还是工具返回结果。"""
    if content.role != "user" or not content.parts:
        return False
    return all(p.function_response is None for p in content.parts)
```

当真实轮数超过 `max_turns` 时，保留最近完整轮次，把更早的轮次交给模型压缩成简明摘要 `self.summary`，并在后续请求中拼进 `system_instruction`：

```python
def _compress_if_needed(self) -> None:
    turn_indices = [
        i for i, c in enumerate(self.contents) if self._is_real_user_turn(c)
    ]
    if len(turn_indices) <= self.max_turns:
        return

    keep_from = turn_indices[-(self.max_turns - 2)]
    old_contents = self.contents[:keep_from]
    self.contents = self.contents[keep_from:]

    # 提取旧对话文本并交给 LLM 合并压缩进 self.summary
    ...
```

## 四、人工确认（Human-in-the-Loop）与错误自愈

### 1. 高风险工具拦截

对只读工具（`list_notes`）可以直接放行，但对会修改磁盘状态的写工具，定义一个白名单/高危集合：

```python
TOOLS_REQUIRING_CONFIRMATION = {"save_note", "delete_note"}
```

在 Agent Loop 执行工具前进行拦截询问：

```python
if func_name in TOOLS_REQUIRING_CONFIRMATION:
    if not self._confirm_with_user(func_name, func_args):
        result = {"status": "rejected_by_user", "message": "用户拒绝了本次操作"}
        tool_parts.append(
            types.Part.from_function_response(name=func_name, response=result)
        )
        continue
```

关键点在于：**即使用户拒绝了，也必须把拒绝原因作为 `function_response` 返回给模型**，这样模型才能理解用户的意图并礼貌调整，而不是陷入死循环重试。

### 2. 错误自愈（Self-Correction）

当 `delete_note("身高")` 找不到对应键名时，工具并不是直接抛出未捕获异常崩溃，而是返回带有引导信息的 JSON：

```python
return {"error": f"未找到名为 '{key}' 的记忆，请先调用 list_notes 查看已有键名"}
```

实测中，模型收到这个报错后，会自己紧接着调用 `list_notes()` 核对已有键名，再回复用户“目前记忆里没有‘身高’，只有……”——这就是 Agent 的**错误自愈能力**。

## 五、可观测性与课后挑战

为了直观观察上下文压缩和 Token 消耗，我在 REPL 中实现了几个不消耗 Token 的本地指令：
- `/status`：查看当前短期记忆轮数、消息条数、累计消耗 Token 及是否已生成摘要。
- `/clear`：仅清空短期记忆，用于测试跨会话记忆召回。
- `/notes`：课后挑战中我新增的本地命令，直接打印 `memory_notes.json` 文件内容。

同时我将 `MemoryAgent(max_turns=3)` 调小，连续对话 4 轮后成功亲眼观察到 `🧹 [上下文压缩]` 触发，`/status` 显示 `已有摘要: 有`。

> **小工程习惯复盘**：在 `/notes` 中读取文件时，优先使用基于 `__file__` 计算出来的绝对路径常量 `NOTES_FILE`（并加上 `NOTES_FILE.exists()` 判空），避免在不同工作目录运行脚本时出现相对路径 `FileNotFoundError`。

下一课进入 **Agentic RAG**——用纯 Python 零依赖手写微型向量库，让 Agent 能够精准检索我们自己的私有文档。
