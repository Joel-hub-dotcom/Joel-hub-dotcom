### Hi, I'm Joel, founder of [Xpenvo](https://xpenvo.com)

I build tools that keep spending under control.

**[Xpenvo Agents](https://agents.xpenvo.com)**: hard spending limits for AI agents. Every model call is checked against a budget *before* it runs, so a stuck loop or a runaway agent stops at the limit instead of at the bill. Budgets per agent, per run and per end customer, plus loop detection, human approvals, a kill switch and fallback models, across OpenAI, Anthropic, Google Gemini, Mistral, OpenRouter, Azure OpenAI and Amazon Bedrock. Free to start.

**[Xpenvo Finance](https://app.xpenvo.com)**: a money app for personal and business spending, with Zara, an AI money coach.

#### Open source

| Package | What it does |
| --- | --- |
| [`xpenvo`](https://www.npmjs.com/package/xpenvo) (npm) and [`xpenvo`](https://pypi.org/project/xpenvo/) (PyPI) | SDKs for JavaScript and Python |
| [`langchain-xpenvo`](https://pypi.org/project/langchain-xpenvo/) | LangChain / LangGraph middleware: per-run and per-customer limits |
| [`n8n-nodes-xpenvo`](https://github.com/Joel-hub-dotcom/n8n-nodes-xpenvo) | n8n community node |
| [`xpenvo-mcp`](https://www.npmjs.com/package/xpenvo-mcp) | MCP server for Claude Code, Cursor and other coding tools |

Code: [xpenvo-agents-sdk](https://github.com/Joel-hub-dotcom/xpenvo-agents-sdk) and [n8n-nodes-xpenvo](https://github.com/Joel-hub-dotcom/n8n-nodes-xpenvo), all MIT, published with provenance.

Reach me at agents@xpenvo.com.
