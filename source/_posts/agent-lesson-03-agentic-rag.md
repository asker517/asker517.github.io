---
title: Android 开发者从 0 学 Agent（三）：零框架手写 Agentic RAG 私有知识库
date: 2026-12-07 21:55:00
categories:
  - Agent学习笔记
tags:
  - Agent
  - AI
  - RAG
  - Embedding
  - Python
  - Gemini
---

前两课的 Agent 只能依赖大模型预训练的通用知识和少量结构化备忘录。但在真实研发场景中，大模型不可能知道公司内部的发版规范、性能红线，或是我个人积累的 Android 踩坑笔记。

第 3 课的核心就是 **RAG（Retrieval-Augmented Generation，检索增强生成）**。同样坚持**零框架、不装重型向量数据库**，用纯 Python 写出完整的文档切片、向量化、余弦相似度检索和本地缓存，并更进一步实现 **Agentic RAG**。

<!-- more -->

## 一、1 分钟看懂 RAG 的完整流水线

```text
Markdown 文档 ──▶ 切片 (Chunking) ──▶ 向量化 (Embedding) ──▶ 缓存到本地 JSON
                                                                    │
用户提问 ──▶ Agent 判断需要查库 ──▶ 问题向量化 ──▶ 余弦相似度 Top-K ◀─┘
                                                        │
                                                        ▼
                                       把命中的段落作为 Tool 结果喂给 LLM 回答
```

拆解成 4 个非常容易理解的模块：

1. **Chunking（文档切片）**：类似 Android 的 `Paging`，把长 Markdown 切成约 `220` 字的小块，并在相邻块之间保留 `40` 字的 `overlap`（重叠），防止把关键句子从中间截断。
2. **Embedding（向量化）**：调用 `gemini-embedding-001`，把一段自然语言映射成代表“语义坐标”的浮点数列表 `list[float]`。意思相近的两句话即使字面完全不同，在向量空间里的夹角也会非常小。
3. **Cosine Similarity（余弦相似度）**：用不到 10 行纯 Python 计算查询向量与文档向量的夹角余弦值（越接近 `1.0` 越相关），排序取 Top-K。
4. **本地缓存**：把所有切片及其向量结果存入 `vector_index_cache.json`，首次构建后，后续启动秒加载。

## 二、普通 RAG vs Agentic RAG 有什么区别？

- **传统 RAG**：机械流水线。不管用户问什么（哪怕只发一句“你好”），程序都固定先搜一遍向量库，再把检索结果硬塞进 Prompt。遇到跨文档、需要换关键词追问的复杂问题时效果很差。
- **Agentic RAG**：**把知识库检索封装成 Agent 的一个 Tool（`search_knowledge_base`）**。由 Agent 自主决策：
  - 日常闲聊？直接回答，不浪费检索开销。
  - 涉及内部规范或技术笔记？自动提炼查询词调用检索工具。
  - 复合问题一次没查全？自动拆分关键词，**并行或分步多次调用** `search_knowledge_base`，最后汇总答案并标明出处 `[来源: xxx.md]`。

## 三、核心代码实现（纯 Python 零外部向量库依赖）

### 1. 带重叠的文档切片与余弦相似度

```python
import math

def chunk_text(text: str, chunk_size: int = 220, overlap: int = 40) -> list[str]:
    """按字符长度切分文本，相邻块保留 overlap 个重叠字符。"""
    cleaned = text.strip()
    if not cleaned:
        return []

    chunks = []
    start = 0
    while start < len(cleaned):
        end = start + chunk_size
        chunks.append(cleaned[start:end])
        if end >= len(cleaned):
            break
        start = end - overlap
    return chunks

def cosine_similarity(vec_a: list[float], vec_b: list[float]) -> float:
    """计算两个向量的余弦相似度，范围 [-1, 1]。"""
    dot = sum(a * b for a, b in zip(vec_a, vec_b))
    norm_a = math.sqrt(sum(a * a for a in vec_a))
    norm_b = math.sqrt(sum(b * b for b in vec_b))
    if norm_a == 0 or norm_b == 0:
        return 0.0
    return dot / (norm_a * norm_b)
```

### 2. 轻量级本地向量库 `SimpleVectorStore`

扫描 `docs/*.md`，批量调用 `client.models.embed_content` 构建索引并缓存到 JSON；查询时将用户 query 向量化后遍历计算相似度返回 Top-K：

```python
class SimpleVectorStore:
    def _embed_texts(self, texts: list[str]) -> list[list[float]]:
        response = client.models.embed_content(
            model=EMBEDDING_MODEL,
            contents=texts,
        )
        return [list(e.values) for e in response.embeddings]

    def search(self, query: str, top_k: int = 3) -> list[dict]:
        query_vec = self._embed_texts([query])[0]
        scored = []
        for rec in self.records:
            score = cosine_similarity(query_vec, rec["embedding"])
            scored.append({
                "source": rec["source"],
                "chunk_id": rec["chunk_id"],
                "score": round(score, 4),
                "text": rec["text"],
            })
        scored.sort(key=lambda item: item["score"], reverse=True)
        return scored[:top_k]
```

### 3. 将检索能力封装为 Agent 工具

```python
def search_knowledge_base(query: str, top_k: int = 3) -> dict:
    """在团队内部知识库中按语义检索相关规范和排查文档。"""
    k = max(1, min(top_k, 5))
    hits = vector_store.search(query, top_k=k)
    return {"query": query, "results": hits}

def list_knowledge_docs() -> dict:
    """列出知识库中目前收录的所有文档文件名。"""
    files = sorted(p.name for p in DOCS_DIR.glob("*.md"))
    return {"documents": files}
```

## 四、4 个实战验证场景与课后扩展

跑通 `rag_agent.py` 后，依次测试了 4 个典型场景，直观感受到了语义检索与 Agent 自主决策的威力：

1. **自主判断是否查库**：提问“你好，帮我用一句话解释 Kotlin 的协程”，Agent 直接自然作答，**没有**触发 `search_knowledge_base`。
2. **语义检索（非关键词字面匹配）**：提问“我们 App 内存快爆的时候会自动做什么处理？”——文档里根本没有“快爆”二字，但 Embedding 精准命中了 `performance_playbook.md` 中关于 `Java 堆内存占用超过最大堆限制的 85% / MemGuard` 的段落。
3. **跨文档多步检索**：提问“周四几点封版？另外如果冷启动 950ms 算超标吗？”——Agent 自动分别检索发版规范和性能手册，并附上 `[来源: ...]` 引用标注。
4. **接入自己的真实笔记（课后小挑战）**：我在 `docs/` 下放入了自己平时整理的 4KB Android 开发笔记 `android_dev_notebook.md`（包含 Service 弹 Dialog、判断前后台运行、PopupWindow 按键响应等），在终端执行 `/reindex` 一键重建索引后，Agent 立刻能基于我自己的笔记精准回答问题！

## 五、第 3 课小结

亲手写完这 200 行代码后，对 RAG 彻底祛魅了：
- 生产级向量数据库（Milvus、Qdrant、pgvector）解决的是**百万级向量的近似检索效率（ANN）与分布式存储**，而底层的数学本质就是今天写的 **Chunking + Embedding + 相似度 Top-K**。
- 当把检索变成 Tool 放进 ReAct 循环，RAG 就从“死板查库”进化成了会自主思考检索策略的 **Agentic RAG**。

下一课将迎来最结合 Android 老本行的一课：**用 MCP 协议把工具彻底解耦，手写一个操控 ADB 的 Android 调试助手。**
