# Sentiment Analysis with Gradio and MCP

**[Try the live app](https://nikhil741-mcp-sentiment.hf.space/)** | [View the Hugging Face Space](https://huggingface.co/spaces/nikhil741/mcp-sentiment)

Enter a sentence like "I loved the service, but the food was disappointing." The app uses TextBlob to return a JSON string with three fields:

| Field | Meaning |
| --- | --- |
| `polarity` | How negative (-1) or positive (+1) the text sounds |
| `subjectivity` | How factual (0) or opinion-based (1) the wording sounds |
| `assessment` | Positive, negative, or neutral based on the sign of the polarity score |

![Gradio interface showing a sentiment analysis result](SentiementAnalysisProj/sentiment-analysis-demo.png)

## What I tried

1. **Built a local MCP server.** I wrapped the TextBlob analysis function in a Gradio interface and enabled the Model Context Protocol (MCP) with `demo.launch(mcp_server=True)`. That let me expose the same function through a browser form and as a tool for MCP clients.
2. **Deployed the app to Hugging Face Spaces.** I used the same Python entry point and listed the dependencies in [requirements.txt](requirements.txt). The hosted Space lets anyone try the interface without installing Python or running a local server.

![Sentiment analysis architecture](SentiementAnalysisProj/Architecture.png)

## Run locally

From the repository root, use Python 3.12 in a virtual environment:

```sh
python -m pip install -r requirements.txt
python SentiementAnalysisProj/app.py
```

Open the local URL printed by Gradio to try the browser interface. To use the tool from an MCP client, connect to the MCP server URL printed at startup.
