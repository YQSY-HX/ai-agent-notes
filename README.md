# AI Agent 学习笔记

> 从零学习 AI Agent 的系统笔记，涵盖 LangChain、LangGraph、FastAPI、Prompt Engineering 等技术栈。

---

## 阶段一：基础搭建（第2-3周）

> 掌握 FastAPI 异步编程、SSE 流式输出，并使用 LangChain 构建了第一个 ReAct Agent。

### 核心收获

- ✅ **FastAPI 异步编程**：`async/await`、`asyncio.gather`
- ✅ **流式输出 (SSE)**：`StreamingResponse` + `EventSource` 实现打字机效果
- ✅ **LangChain Agent 入门**：`@tool` 装饰器定义工具，`create_react_agent` 构建 Agent
- ✅ **思考链观察**：`astream_events` 查看 Thought → Action → Observation

### 相关笔记

- [第2周博客：打造流式对话 AI](https://blog.csdn.net/你的文章链接)
- [第3周博客：手写第一个 LangChain Agent](https://blog.csdn.net/你的文章链接)

---

## 阶段二：Agent Web 服务化（第4周）

> 为 Agent 添加多轮对话记忆、流式思考链、前端界面，并部署到公网。

📂 详细笔记：[week-04-memory/](./week-04-memory/)

| 核心内容 | 产出 |
| :--- | :--- |
| Memory（对话记忆） | `ConversationBufferMemory` + `session_id` 隔离 |
| 对话历史管理 | `GET/DELETE /agent/memory/history` |
| 流式思考链 | `astream_events` + SSE 推送工具调用过程 |
| 前端界面 | `index.html` + `marked.js` + `highlight.js` |
| 部署 | Railway（后端）+ Netlify（前端） |

---

## 阶段三：Prompt 与结构化输出（第5周）

> 系统学习提示词工程，实现代码生成链，并优化前端展示。

📂 详细笔记：[week-05-prompt/](./week-05-prompt/)

| 核心内容 | 产出 |
| :--- | :--- |
| PromptTemplate + Few-shot | `prompts.py` 统一管理，3 个审查示例 |
| ChatPromptTemplate | 解决花括号解析问题，花括号转义 `{{ }}` |
| 代码生成 Chain | `POST /code_gen`，需求 → 结构化代码 |
| 前端代码高亮 | `highlight.js`，语法着色 |

---

## 阶段四：代码执行工具（第6周）

> 让 Agent 具备"写代码并执行"的能力，并集成搜索工具。

📂 详细笔记：[week-06-code-execution/](./week-06-code-execution/)

| 核心内容 | 产出 |
| :--- | :--- |
| Python 代码执行 | `execute_python_code` + `SAFE_GLOBALS` 安全沙箱 |
| 安全增强 | 超时限制 + 输出截断 + 幂等缓存 |
| DuckDuckGo 搜索工具 | `search_web`，Agent 工具集扩展至 4 个 |
| `@tool` 装饰器深度掌握 | 5 个设计模式 + `parse_docstring` + `args_schema` |

---

## 阶段五：多工具 Agent 与规划（第7周）

> 设计复杂任务测试 Agent 的规划能力，并优化工具描述。

📂 详细笔记：[week-07-multi-agent/](./week-07-multi-agent/)

| 核心内容 | 产出 |
| :--- | :--- |
| 复杂任务测试 | "搜索天气 → 写穿衣建议脚本"等多步骤任务 |
| 规划能力观察 | 分析 Agent 的任务分解和工具选择过程 |
| 工具描述优化 | 5 个设计模式（类型约束、结构化错误、幂等性等） |
| 多工具协同接口 | `POST /agent/multi` |

---

## 核心项目

- **[🧠 Unity C# 代码审查 Agent](https://github.com/YQSY-HX/unity-code-review-agent)**  
  基于 FastAPI + LangGraph + DeepSeek 的智能代码审查服务，已部署上线。

---

## 技术栈

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square)
![DeepSeek](https://img.shields.io/badge/-DeepSeek-4D6BFE?style=flat-square)
![Railway](https://img.shields.io/badge/-Railway-0B0D0E?style=flat-square&logo=railway)
![Netlify](https://img.shields.io/badge/-Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)