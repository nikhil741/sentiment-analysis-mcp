# Sentiment Analysis with Gradio and MCP

**[Try the live app](https://nikhil741-mcp-sentiment.hf.space/)** | [Hugging Face Space](https://huggingface.co/spaces/nikhil741/mcp-sentiment) | [GitHub repository](https://github.com/nikhil741/sentiment-analysis-mcp)

An end-to-end Model Context Protocol (MCP) learning project built as part of the [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction). A Python sentiment analysis function is exposed as both an interactive Gradio web application and a remotely callable MCP tool. The server is deployed to Hugging Face Spaces and consumed by Claude Code using its built-in MCP client, with two connection options: the `mcp-remote` bridge used in this project, or a native Streamable HTTP connection.

## Features

- Analyze English text using TextBlob and return polarity, subjectivity and sentiment classification as JSON.
- Expose the same function through a browser UI and an MCP server using Gradio.
- Deploy the server remotely on Hugging Face Spaces.
- Connect Claude Code through a local STDIO-to-Streamable-HTTP bridge (`mcp-remote`) or directly over Streamable HTTP, and combine external tool results with LLM interpretation.

![Gradio interface showing a sentiment analysis result](SentiementAnalysisProj/sentiment-analysis-demo.png)

## Live URLs and endpoints

| Resource | URL |
| --- | --- |
| Hugging Face Space | [huggingface.co/spaces/nikhil741/mcp-sentiment](https://huggingface.co/spaces/nikhil741/mcp-sentiment) |
| Hosted Gradio web application | [nikhil741-mcp-sentiment.hf.space](https://nikhil741-mcp-sentiment.hf.space/) |
| Remote MCP server (Streamable HTTP) | `https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/` |
| MCP tool schema | [View schema](https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/schema) |
| Legacy SSE endpoint (if supported) | `https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/sse` |
| Local web interface (default port) | `http://localhost:7860/` |
| Local MCP server (default port) | `http://localhost:7860/gradio_api/mcp/` |
| Local MCP schema | `http://localhost:7860/gradio_api/mcp/schema` |

The Space page is the project listing; the `hf.space` URL serves the actual application; the `/gradio_api/mcp/` URL is the protocol endpoint for MCP clients. Confirm the exact endpoint and tool schema via **View API → MCP** in the web application. The protocol endpoint is intended for MCP clients rather than normal browser use.

## Technology stack

| Component | Technology | Responsibility |
| --- | --- | --- |
| Language | Python | Application implementation |
| Sentiment engine | TextBlob | Lexicon-based sentiment scoring |
| Web UI and MCP server | Gradio (`gradio[mcp]`) | UI, tool exposure and protocol handling |
| Hosting | Hugging Face Spaces | Remote deployment |
| MCP host | Claude Code | LLM orchestration and tool invocation |
| MCP bridge (optional) | `mcp-remote` (Node.js, launched via `npx`) | Bridges the local STDIO connection to the remote HTTP endpoint |
| Transport | STDIO + Streamable HTTP, or native Streamable HTTP | Proxy-based or direct remote MCP communication |
| Output | JSON | Structured sentiment results |

## Architecture

Both options use the same Claude Code host, remote Gradio MCP server and TextBlob tool. The only architectural difference is the transport between the built-in MCP client and Gradio. The diagrams expand the host to show its user interface, orchestration, model integration and MCP client; the Claude model itself normally runs on a remote inference service, not on the local Windows machine.

### Option 1 — via mcp-remote (project setup)

```mermaid
flowchart TD
    U[User] <--> CLI
    U <--> B[Web browser]
    subgraph LOCAL[Local machine]
        subgraph HOST[Claude Code — MCP host]
            CLI[Claude Code terminal UI] <--> O[Host orchestration and context management]
            O <-->|Prompts, tool schemas and results| M[Claude model integration]
            O <-->|Tool discovery and invocation| C[Built-in MCP client]
        end
        C <-->|MCP over STDIO| P[mcp-remote proxy via npx]
    end
    M <-->|Model API over HTTPS| LLM[Claude LLM — remote inference]
    subgraph CLOUD[Hugging Face Spaces]
        S[Gradio MCP server]
        UI[Gradio web interface]
        S --> T[sentiment_analysis tool]
        UI --> T
        T --> TB[TextBlob sentiment engine]
    end
    P <-->|MCP over Streamable HTTP / HTTPS| S
    B <-->|Web application HTTPS| UI
```

Claude Code launches `npx mcp-remote` as a local child process. The built-in client communicates with the proxy through standard input and output (STDIO); the proxy forwards MCP messages to and from the hosted Gradio server over HTTPS. Gradio invokes the Python tool and returns its result. The host sends that result back to the model, which produces the final explanation.

### Option 2 — native Streamable HTTP (alternative)

```mermaid
flowchart TD
    U[User] <--> CLI
    U <--> B[Web browser]
    subgraph LOCAL[Local machine]
        subgraph HOST[Claude Code — MCP host]
            CLI[Claude Code terminal UI] <--> O[Host orchestration and context management]
            O <-->|Prompts, tool schemas and results| M[Claude model integration]
            O <-->|Tool discovery and invocation| C[Built-in MCP client]
        end
    end
    M <-->|Model API over HTTPS| LLM[Claude LLM — remote inference]
    subgraph CLOUD[Hugging Face Spaces]
        S[Gradio MCP server]
        UI[Gradio web interface]
        S --> T[sentiment_analysis tool]
        UI --> T
        T --> TB[TextBlob sentiment engine]
    end
    C <-->|MCP over Streamable HTTP / HTTPS| S
    B <-->|Web application HTTPS| UI
```

Claude Code's built-in MCP client connects directly to the Gradio server using its native HTTP transport. There is no local proxy or STDIO hop. The host's orchestration, model interaction, tool execution and response generation remain the same as Option 1.

### Inside the MCP host — common to both options

| Component | Responsibility |
| --- | --- |
| Claude Code terminal UI | Receives user prompts and displays the final response. |
| Host orchestration | Manages conversation context, permissions, tool discovery and the model/tool execution loop. |
| Claude model integration | Sends prompts, available tool definitions and tool results to the model; receives model responses and tool-use requests. |
| Claude LLM | Interprets intent, selects an appropriate tool and arguments, and reasons over the returned result. Inference is normally remote. |
| Built-in MCP client | Initializes the MCP session, discovers tools with `tools/list`, invokes tools with `tools/call`, and returns protocol results to the host. |
| mcp-remote (Option 1 only) | Bridges local STDIO to the remote MCP HTTP endpoint; it does not perform sentiment analysis or LLM reasoning. |
| Gradio MCP server | Exposes the Python tool, handles MCP requests and executes the selected function. |
| TextBlob | Calculates sentiment scores without requiring an LLM. |

The host is the application coordinating the model and MCP client; the LLM is not itself the MCP client. A web browser can also use the Gradio application independently, without MCP.

### Original project architecture

![Original sentiment analysis architecture](SentiementAnalysisProj/Architecture.png)

## Step 1 — Implement the sentiment analysis tool

The implementation is in [`SentiementAnalysisProj/app.py`](SentiementAnalysisProj/app.py). The core logic is:

```python
import json
from textblob import TextBlob

def sentiment_analysis(text: str) -> str:
    """Analyze the sentiment of the given text."""
    sentiment = TextBlob(text).sentiment
    result = {
        "polarity": round(sentiment.polarity, 2),
        "subjectivity": round(sentiment.subjectivity, 2),
        "assessment": (
            "positive" if sentiment.polarity > 0
            else "negative" if sentiment.polarity < 0
            else "neutral"
        ),
    }
    return json.dumps(result)
```

| Field | Range / values | Interpretation |
| --- | --- | --- |
| `polarity` | -1 to +1 | Negative to positive sentiment; 0 is neutral |
| `subjectivity` | 0 to 1 | More objective wording to more subjective wording |
| `assessment` | positive, negative, neutral | Classification based on the sign of polarity |

The scores are rounded to two decimal places, while assessment uses the original polarity. Scores are heuristic estimates, not confidence probabilities or proof that a statement is factual.

## Step 2 — Create the Gradio interface and MCP server

```python
import gradio as gr

demo = gr.Interface(
    fn=sentiment_analysis,
    inputs=gr.Textbox(placeholder="Enter text to analyze..."),
    outputs=gr.Textbox(),
    title="Text Sentiment Analysis",
    description="Analyze the sentiment of text using TextBlob",
)

if __name__ == "__main__":
    demo.launch(mcp_server=True)
```

`gr.Interface()` creates the interactive UI and registers the function as a Gradio API endpoint. The `mcp_server=True` flag enables MCP support. Gradio exposes the endpoint as a tool, builds its schema from interface and function metadata, and manages tool discovery, invocation and protocol communication.

No explicit FastMCP server or custom MCP client is required in this application code. Claude Code supplies the client separately.

The current source also uses `import spaces` and `@spaces.GPU` for Hugging Face ZeroGPU. The decorator is unrelated to MCP. TextBlob itself runs on CPU, so CPU hosting without the decorator is a possible future simplification. The existing application code has not been changed.

## Step 3 — Run locally

From Git Bash on Windows (Python 3.12 is suggested by the original project documentation):

```bash
git clone https://github.com/nikhil741/sentiment-analysis-mcp.git
cd sentiment-analysis-mcp
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python SentiementAnalysisProj/app.py
```

On Linux/macOS, use `source .venv/bin/activate` instead.

Open the URL printed by Gradio, typically `http://localhost:7860/`. The MCP endpoint is exposed at the corresponding `/gradio_api/mcp/` URL. If the ZeroGPU decorator causes issues outside Spaces, remove `@spaces.GPU` and `import spaces` from a local CPU-only copy.

## Step 4 — Deploy to Hugging Face Spaces

1. Create a Gradio Space on [Hugging Face](https://huggingface.co/spaces).
2. Upload the Python application as `app.py` (or configure its entry point) and [requirements.txt](requirements.txt).
3. Ensure dependencies include `gradio[mcp]`, `textblob` and `spaces` for the current implementation.
4. Launch the Space and verify the browser UI.
5. Open **View API → MCP** to obtain the remote MCP endpoint and tool schema.

The deployed project is [nikhil741/mcp-sentiment](https://huggingface.co/spaces/nikhil741/mcp-sentiment). The remote deployment means that clients do not require the Python server to be running locally.

## Step 5 — Install Claude Code and register the MCP server

Claude Code already contains an MCP client, so no custom Python client is needed for this integration.

### Install Claude Code on Windows

In Windows PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Alternatively, from Git Bash:

```bash
powershell.exe -NoProfile -Command "irm https://claude.ai/install.ps1 | iex"
```

Restart your terminal and verify installation:

```bash
claude --version
claude
```

Authenticate when prompted. The Unix `install.sh` installer does not support native Windows Git Bash; use the Windows installer instead. Claude model usage requires appropriate authentication and plan/API access.

### Option 1 — register via mcp-remote (configuration used in this project)

The following entry was added to Claude Code's `mcpServers` configuration for this project. It uses `mcp-remote` as a local bridge to the hosted Gradio MCP server.

```json
{
  "mcpServers": {
    "gradio": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/"
      ]
    }
  }
}
```

Merge the `gradio` entry into the existing `mcpServers` object rather than replacing unrelated settings. Claude Code stores local/user-scoped MCP configuration in `~/.claude.json`; a project-scoped configuration can be placed in `.mcp.json`. The exact scope used in the original setup is not specified here.

| Configuration | Meaning |
| --- | --- |
| `gradio` | Name of the MCP server entry in Claude Code |
| `command: npx` | Launches an npm package using the local Node.js environment |
| `mcp-remote` | Local MCP proxy bridging STDIO to a remote HTTP MCP server |
| `https://.../gradio_api/mcp/` | Hosted Gradio MCP endpoint |

Install Node.js if necessary ([nodejs.org](https://nodejs.org/)) and check that `node --version` and `npx --version` work. Claude Code starts the proxy process locally; the proxy forwards MCP requests and responses to and from the hosted Gradio server. The actual sentiment analysis runs on Hugging Face, not inside the proxy.

An equivalent CLI registration (optional, user scope shown) is:

```bash
claude mcp add --transport stdio --scope user gradio -- npx mcp-remote https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/
```

If npm prompts for installation, use `npx -y mcp-remote ...` to accept automatically. If launching `npx` directly fails on native Windows, use `cmd /c npx` (in JSON, `"command": "cmd"` and arguments starting with `"/c", "npx"`). These are troubleshooting alternatives, not changes to the original configuration.

### Option 2 — register directly using Streamable HTTP

Claude Code supports native HTTP transport for remote MCP servers, so a separate proxy is not required. This is a supported alternative according to the [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp) and [Gradio MCP guide](https://www.gradio.app/guides/building-mcp-server-with-gradio). It has not been independently tested against this particular Space in the recorded sample.

**JSON configuration**

```json
{
  "mcpServers": {
    "gradio-http": {
      "type": "http",
      "url": "https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/"
    }
  }
}
```

**Equivalent CLI command** (user scope):

```bash
claude mcp add --transport http --scope user gradio-http https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/
```

The `type: http` entry tells Claude Code to communicate directly with the hosted MCP server. No Node.js, `npx` or `mcp-remote` process is required for this method.

### Compare the two configurations

| | Option 1: mcp-remote | Option 2: native HTTP |
| --- | --- | --- |
| Server name | `gradio` | `gradio-http` |
| Communication | STDIO to proxy, then HTTPS | Direct Streamable HTTP over HTTPS |
| Extra dependencies | Node.js, `npx`, `mcp-remote` | None for the MCP transport |
| When to use | Compatibility with STDIO clients; reproduce the original project setup | Simpler setup with a host supporting native HTTP |
| Project status | Configuration used for the reported sample | Documented alternative; live invocation not verified |

Use either configuration for normal operation. Both may be registered under their distinct names for comparison, but this exposes the same sentiment tool twice. Do not commit API keys or access tokens.

### Verify either connection

```bash
claude mcp list
# For Option 1:
claude mcp get gradio
# For Option 2:
claude mcp get gradio-http
claude
```

Inside Claude Code, enter `/mcp` to inspect the selected server's status and available tools. Run the sample prompt in Step 6, explicitly selecting the registered server if both are configured. Confirm the actual tool invocation in the expanded transcript (`Ctrl+O`).

If ZeroGPU quota or authentication is required, consult the Space's generated MCP configuration. Where required, use the `X-HF-Authorization` header with a Hugging Face token kept outside version control.

## Step 6 — Sample execution with Claude Code

The following records the prompt and response reported during the project's Claude Code integration test using Option 1 (`mcp-remote`). The same prompt can be used to test Option 2 separately.

**User prompt**

> Help me analyse the text. "I am feeling very positive and energetic today"

**Expected structured tool result (reconstructed from the reported scores and implementation)**

```json
{
  "polarity": 0.4,
  "subjectivity": 0.6,
  "assessment": "positive"
}
```

**Claude Code response (observed sample)**

> The sentence is positive in tone. The sentiment tool gave these scores:
>
> Polarity: 0.4 on a scale from -1 (very negative) to +1 (very positive). This is moderately positive.
>
> Subjectivity: 0.6 on a scale from 0 (factual) to 1 (opinion or feeling). It leans towards personal expression.
>
> In my own reading, the statement is more strongly positive than 0.4 suggests. "Positive" and "energetic" both describe an upbeat state, and "very" intensifies at least the first of them. Automated scorers often rely on word-level values, so they can understate or miss this kind of nuance.
>
> As for structure, "I am feeling" is in the present continuous, which presents this as a current state, and "today" limits it to the present day. The speaker is describing how they feel now, not claiming they're always like this.

### Understanding the result

The MCP server returns sentiment scores and classification. The language model interprets those values, explains linguistic nuances and generates the final natural-language response. It can disagree with the heuristic score without changing the original tool output.

The reported response indicates tool use. For definitive verification, inspect the Claude Code tool-call transcript (expand with `Ctrl+O`) and locate the sentiment tool invocation and raw response. The raw protocol transcript was not captured here.

## How MCP works behind the scenes

```mermaid
sequenceDiagram
    actor User
    participant Host as Claude Code (host / LLM)
    participant Client as MCP client
    participant Proxy as mcp-remote proxy
    participant Server as Gradio MCP server
    participant Tool as TextBlob tool
    Client->>Proxy: initialize (STDIO)
    Proxy->>Server: initialize (HTTP)
    Server-->>Proxy: Protocol version and capabilities
    Proxy-->>Client: Initialization result
    Client->>Proxy: notifications/initialized
    Proxy->>Server: Forward notification
    Client->>Proxy: tools/list
    Proxy->>Server: tools/list
    Server-->>Proxy: Tool names, descriptions and schemas
    Proxy-->>Client: Available tools and schemas
    Client-->>Host: Available tools
    User->>Host: Analyze sentiment of text
    Host->>Client: Request selected tool
    Client->>Proxy: tools/call with text argument (STDIO)
    Proxy->>Server: tools/call (HTTP)
    Server->>Tool: sentiment_analysis(text)
    Tool-->>Server: JSON result
    Server-->>Proxy: MCP tool result
    Proxy-->>Client: MCP tool result
    Client-->>Host: Tool output
    Host-->>User: Natural-language interpretation
```

This is the conceptual lifecycle through the proxy; exact session behavior and ordering depend on the host, bridge and transport. MCP uses JSON-RPC messages for operations such as initialization, discovery and invocation. The model selects the tool, while the client and server manage communication and execution. With native HTTP (Option 2), the same logical MCP operations flow directly between the client and Gradio server, without the proxy.

## MCP concepts learned

| Concept | Application in this project |
| --- | --- |
| MCP host | Claude Code coordinates the model and client |
| MCP client | Built into Claude Code; connects via the proxy or directly over HTTP |
| MCP proxy | Optional `mcp-remote` bridge from STDIO to remote HTTP |
| MCP server | Gradio exposes the remote tool endpoint |
| Tool | `sentiment_analysis(text)` executes the business logic |
| Tool schema | Describes a tool and its accepted parameters |
| Transport | STDIO + Streamable HTTP via proxy, or direct Streamable HTTP |
| LLM orchestration | Combines tool outputs with reasoning and explanation |

**Gradio vs FastMCP:** Both can be used to implement MCP servers. Gradio is particularly useful when a project also needs a browser UI and automatically exposes API endpoints as tools. FastMCP offers a more explicit framework for dedicated MCP servers. Neither is the protocol itself, and neither requires an LLM to execute the underlying Python function.

## Optional next steps — implement a custom MCP client

These examples are learning extensions, not additional implemented files in this repository. Claude Code integration does not depend on them.

### Direct Python client (without an LLM)

Use a separate environment with the MCP 1.x SDK for this example:

```bash
python -m pip install "mcp>=1.9,<2"
```

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

URL = "https://nikhil741-mcp-sentiment.hf.space/gradio_api/mcp/"

async def main():
    async with streamablehttp_client(URL) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            for tool in tools.tools:
                print(tool.name, tool.inputSchema)
            # Confirm the actual tool name and input schema above.
            result = await session.call_tool(
                "sentiment_analysis",
                arguments={"text": "I am feeling very positive and energetic today"},
            )
            print(result.content)

asyncio.run(main())
```

This demonstrates initialization, discovery and invocation without an LLM. If authentication is required, supply the appropriate headers to the transport client.

### LangChain agent integration

A custom agent can use `langchain-mcp-adapters` and `MultiServerMCPClient` to discover tools from the same URL using the `streamable_http` transport. Pass the discovered tools to `langchain.agents.create_agent` with an authenticated LLM for automatic tool selection. This is a possible next project, rather than a completed part of this repository.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `claude: command not found` | Install Claude Code, restart the terminal and check PATH. |
| Unix installer reports Windows is unsupported | Use the native Windows PowerShell installer. |
| MCP server does not connect | Confirm the Space is running and verify the endpoint in View API. |
| `npx` not found or proxy fails to start | Install Node.js, check PATH, and on native Windows try `cmd /c npx` if needed. |
| Tool name or input mismatch | Inspect the MCP schema or use `tools/list`. |
| ZeroGPU quota or authentication error | Follow Hugging Face authentication instructions or use CPU hosting. |
| `mcp.server.fastmcp` import failure in older course exercises | These may require MCP SDK 1.x. Use a compatible environment instead of modifying the Gradio implementation. |

## Repository structure

```text
sentiment-analysis-mcp/
├── README.md
├── requirements.txt
└── SentiementAnalysisProj/
    ├── app.py
    ├── Architecture.png
    └── sentiment-analysis-demo.png
```

## References

- [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction)
- [Gradio: Building an MCP server](https://www.gradio.app/guides/building-mcp-server-with-gradio)
- [Model Context Protocol documentation](https://modelcontextprotocol.io/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [Claude Code installation](https://code.claude.com/docs/en/setup)
- [Claude Code MCP integration](https://code.claude.com/docs/en/mcp)
- [mcp-remote proxy documentation](https://github.com/geelen/mcp-remote)
- [TextBlob sentiment documentation](https://textblob.readthedocs.io/en/dev/quickstart.html#sentiment-analysis)
