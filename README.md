# Example MCP Math Server

A math MCP server built with FastMCP, with a LangGraph command-line client and a Streamlit chat interface.

The server exposes `add`, `multiply`, `divide`, `square_root`, and `factorial` tools over Streamable HTTP at `http://127.0.0.1:8002/mcp`.

## Requirements

- Python 3.11
- Pipenv (recommended) or pip
- An OpenAI API key to use either client

## Setup

Install the project dependencies with Pipenv:

```powershell
pipenv install
```

Or create a virtual environment and install from `requirements.txt`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a `.env` file in the project directory and add your API key:

```text
OPENAI_API_KEY=your-api-key
```

## Run

Start the MCP server in one terminal:

```powershell
pipenv run python custom_mcp_server.py
```

The server listens on `127.0.0.1:8002`. Keep this process running while using a client.

In another terminal, run the LangGraph command-line example:

```powershell
pipenv run python mcp_client_langgraph.py
```

Or launch the Streamlit chat:

```powershell
pipenv run streamlit run web_app.py
```

Open the local URL printed by Streamlit in your browser. The app connects to the MCP server at `http://127.0.0.1:8002/mcp`.