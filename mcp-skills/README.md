# 🔌 Model Context Protocol (MCP), Skills & Tool Interfaces

> Open standards and frameworks for connecting AI assistants to external data, tools, APIs, and agent skills.

---

## Model Context Protocol (MCP)

MCP is an open standard by Anthropic for securely connecting AI assistants to external tools and data sources using a client-server protocol.

| Resource | Description |
|---|---|
| [MCP Official Docs](https://modelcontextprotocol.io/) | The official specification and documentation for Model Context Protocol |
| [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) | Official TypeScript SDK to build MCP servers and clients |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Official Python SDK to build MCP servers and clients |
| [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) | Community-curated directory of MCP server implementations |

## MCP Server Implementations

| Server | Connects To |
|---|---|
| [MCP GitHub](https://github.com/modelcontextprotocol/servers/tree/main/src/github) | GitHub repos, issues, PRs, and code search |
| [MCP Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | Local filesystem read/write access |
| [MCP Postgres](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) | PostgreSQL database querying |
| [MCP Brave Search](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search) | Brave Search API for real-time web results |
| [MCP Puppeteer](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) | Browser automation and web scraping |
| [MCP Slack](https://github.com/modelcontextprotocol/servers/tree/main/src/slack) | Slack workspace messaging and channel history |

## Agent Skill & Orchestration Frameworks

| Tool | Description | Open Source |
|---|---|---|
| [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/) | Microsoft's SDK for orchestrating AI agents with pluggable skills and memory | ✅ Yes |
| [LangChain Tools](https://python.langchain.com/docs/integrations/tools/) | Pre-built tool and function-calling wrappers for LLM agents | ✅ Yes |
| [ToolLLM / ToolBench](https://github.com/OpenBMB/ToolBench) | Framework and benchmark for evaluating LLMs on 16,000+ real REST APIs | ✅ Yes |
| [Gorilla LLM](https://gorilla.cs.berkeley.edu/) | LLM fine-tuned to call APIs correctly from HuggingFace, TensorFlow Hub, Torch Hub | ✅ Yes |

## Function Calling & Structured Outputs

| Tool | Description |
|---|---|
| [Instructor](https://python.useinstructor.com/) | Structured output extraction from LLMs using Pydantic models |
| [Outlines](https://github.com/outlines-dev/outlines) | Structured text generation library — JSON, regex, and grammar-guided output |
| [Guidance](https://github.com/guidance-ai/guidance) | Microsoft's language for controlling LLMs with interleaved generation and logic |

---

## Resources

- [MCP Community Forum](https://github.com/modelcontextprotocol/servers/discussions) – Discussions and community MCP server showcases
- [Function Calling Cookbook](https://cookbook.openai.com/examples/how_to_call_functions_with_chat_models) – OpenAI's guide to function calling patterns
