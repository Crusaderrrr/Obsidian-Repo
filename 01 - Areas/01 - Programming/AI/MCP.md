**Model Context Protocol**. "USB-C for AI applications"
![[Pasted image 20261214162730.png]]

- This is a server that **exposes some features** to LLM model that it can use for a specific service (Postgres, Render, GitHub, etc.).
- This is **stateless**, follow the rule: request -> response (no context is saved)
- **Primitives**
	- *Tools* - actions that can be done by service (`tools/list`, `tools/call`)
	- *Resources* - what to put in the context (`resources/list`, `resources/read`, etc.)
	- *Prompts* - pre-defined templates (`prompts/list`, `prompts/get`)
- **Streamable HTTP** - mcp servers support it. Basically it means that server decides whether to close the TCP connection after response or make it SSE and then send many requests for one response (e.g. streaming progress 10%...30%...).

## The N×M problem

Before MCP, every AI app had to write its own integration for every service. With 5 apps and 20 services, that's up to 100 custom integrations. With MCP:
- GitHub writes **one** MCP server.
- Claude, Cursor, VS Code and others each implement **one** MCP client.
- Any client can then use any server, so N×M integrations become N+M.