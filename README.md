### Create virtual environment and activate it:
uv venv
.venv/bin/activate

### Install dependencies:
uv add mcp arxiv anthropic

### Run the MCP inspector
npx @modelcontextprotocol/inspector uv run research_server.py