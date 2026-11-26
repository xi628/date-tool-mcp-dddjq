# MCP 日期查询项目

一个极简的 **Model Context Protocol (MCP)** 学习示例：实现一个"查询今日日期"的 MCP Tool，并演示两种传输协议（stdio / streamable-http）以及如何通过 LangChain 客户端调用。

> 本项目对应日期 **2026‑11‑26** 的 MCP 技术调研与实作。

---

## 目录结构

```
1126mcp/
├── mcp_server_stdio.py        # MCP 服务端：stdio 传输
├── mcp_server_streamable.py   # MCP 服务端：Streamable HTTP 传输
├── 开发服务server.py           # 同上（stdio 版别名）
├── mcp_client.py              # LangChain 客户端，演示如何调用 MCP 工具
├── requirements.txt           # Python 依赖
├── .env                       # LLM API Key（⚠️ 勿提交到公开仓库）
└── README.md
```

## 依赖安装

```bash
pip install -r requirements.txt
# 客户端额外依赖
pip install langchain langchain-mcp-adapters python-dotenv
```

Python 版本建议 ≥ 3.10（FastMCP 要求）。

---

## 运行服务端

### 方式一：stdio 传输（推荐本地开发）

stdio 模式下，MCP Server 作为子进程由客户端拉起，通过标准输入/输出通信，**无需监听端口**。

```bash
python mcp_server_stdio.py
```

直接运行会阻塞等待 JSON‑RPC 消息，生产中一般由客户端自动启动，无需手动常驻。

### 方式二：Streamable HTTP 传输（推荐多客户端 / 远程）

服务端常驻监听 `http://127.0.0.1:8000/mcp`，支持多个客户端同时连接。

```bash
python mcp_server_streamable.py
```

客户端连接 URL：`http://127.0.0.1:8000/mcp`。

> 本项目也保留了 SSE 协议的注释入口（`/sse`），FastMCP 同样支持，只需将客户端 `transport` 改为 `sse` 并填入对应 URL。

---

## 运行客户端

客户端基于 `langchain-mcp-adapters` 的 `MultiServerMCPClient`，自动从 MCP Server 拉取工具并转成 LangChain Tool，再交给 Agent 通过自然语言触发调用。

```bash
python mcp_client.py
```

### 使用前注意

1. **修改 Python 路径**：[mcp_client.py](mcp_client.py#L15-L16) 中 `command` 和 `args` 硬编码了作者本机路径，请替换为你自己的解释器与 `mcp_server_stdio.py` 绝对路径。
2. **配置 API Key**：`.env` 中的 `DASHSCOPE_API_KEY` 用于初始化通义千问模型（可换成任意支持 OpenAI 兼容协议的模型，如 DeepSeek、GPT）。
3. **如需用 HTTP 服务端**：把客户端配置里的 `stdio` 条目替换为注释掉的 `streamable_http`（或 `sse`）条目，同时去掉 `command/args`，改用 `url`。

### 预期输出

客户端会打印 Agent 的思考轨迹：是否发起了 tool_call、传了什么参数、MCP 返回了什么，以及最终回答。正确执行时你会看到类似：

```
--- [1] AIMessage ---
工具调用: get_today {} id: call_xxx
--- [2] ToolMessage ---
工具返回: get_today call_xxx -> 2026-11-26

最终回答: 今天是 2026 年 11 月 26 日。
```

---

## 扩展自己的工具

在任意 `mcp_server_*.py` 中追加一个 `@mcp.tool()` 函数即可。示例：

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("my-tools")

@mcp.tool()
def days_until_new_year() -> int:
    """返回距离明年元旦还有多少天。"""
    from datetime import date
    today = date.today()
    new_year = date(today.year + 1, 1, 1)
    return (new_year - today).days

mcp.run()
```

Agent 会自动读取 docstring 作为工具描述，无需额外注册。

---

## 安全提示

- `.env` 中包含真实 API Key，**切勿推送到 Git**，建议加入 `.gitignore`。
- 将本项目分享给他人时，请先清空 `.env` 或替换为占位符。
- stdio 模式的 `command/args` 暴露了本机绝对路径，发布到公共仓库前请改写成相对路径示例。

---

## 相关参考

- [MCP 官方协议规范](https://modelcontextprotocol.io/specification)
- [FastMCP (Python) 文档](https://github.com/modelcontextprotocol/python-sdk)
- [langchain-mcp-adapters](https://github.com/langchain-ai/langchain-mcp-adapters)
