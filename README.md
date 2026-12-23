# QueryMate AI

**QueryMate AI** is a lightweight, tool-using conversational assistant built with **LangGraph**, **Google Gemini**, and **Gradio**. It can answer questions, search the web for recent information, provide the current time in the Kolkata timezone, and translate text when explicitly requested.

## Features

- **Conversational AI:** Uses Google's Gemini model (`gemini-3.1-flash-lite`) to understand user messages and generate responses.
- **Web search:** Uses DuckDuckGo Search (`ddgs`) to retrieve up to three web results for a query.
- **Current time:** Returns the current date and time in the `Asia/Kolkata` timezone.
- **Text translation:** Uses `deep-translator` to translate text into a requested language.
- **Tool orchestration:** Uses LangGraph's `StateGraph`, `ToolNode`, and `tools_condition` to decide when tools should run and then return their results to the model.
- **Chat interface:** Provides a browser-based chat UI using Gradio.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | LLM and tool integration |
| LangGraph | Agent workflow and tool-calling loop |
| Google Gemini | Language model |
| DuckDuckGo Search (`ddgs`) | Web search |
| `deep-translator` | Text translation |
| Gradio | Chat interface |

## Workflow

```mermaid
flowchart TD
    A[User message] --> B[Gemini model node]
    B --> C{Tool call required?}
    C -- No --> D[Return assistant response]
    C -- Yes --> E[LangGraph ToolNode]
    E --> F[Execute selected tool]
    F --> B
    D --> G[Gradio chat interface]
```

The model receives the conversation messages and the available tool definitions. If it requests a tool, LangGraph executes that tool and sends the tool result back to the model. This cycle continues until the model produces a response without another tool call.

## Available Tools

### 1. `get_current_time()`

Returns the current date and time using the `Asia/Kolkata` timezone.

### 2. `search_tool(query)`

Searches the web with DuckDuckGo and returns up to three results, including each result's title, URL, and summary.

### 3. `translate_text(text, target_language="en")`

Translates text using Google Translator through `deep-translator`. The target language is specified with a two-letter language code, such as:

| Code | Language |
|---|---|
| `en` | English |
| `ta` | Tamil |
| `hi` | Hindi |
| `es` | Spanish |
| `fr` | French |

The translation tool's description instructs the model to use it only when the user asks for a translation.

## Requirements

- Python 3.10 or newer is recommended.
- A Google AI Studio API key with access to the selected Gemini model.
- Internet access for Gemini requests, web search, and translation.

## Installation

### 1. Clone the project

```bash
git clone <your-repository-url>
cd <your-project-directory>
```

If you are using the notebook directly, download or open `first_agent.ipynb` instead.

### 2. Install dependencies

Run the following in a terminal or notebook cell:

```bash
pip install -U langgraph langchain langchain-core langchain-google-genai ddgs deep-translator gradio
```

### 3. Configure your Google API key

Create an API key in [Google AI Studio](https://aistudio.google.com/apikey).

For safer key management, set it as an environment variable rather than writing the real key directly in the notebook.

**Linux/macOS**
```bash
export GOOGLE_API_KEY="your_google_api_key"
```

**Windows PowerShell**
```powershell
$env:GOOGLE_API_KEY="your_google_api_key"
```

Then update the notebook's model setup to read the key from the environment:

```python
import os

api_key = os.getenv("GOOGLE_API_KEY")
if not api_key:
    raise ValueError("Please set the GOOGLE_API_KEY environment variable.")

llm = ChatGoogleGenerativeAI(
    model="gemini-3.1-flash-lite",
    temperature=1.0,
    api_key=api_key
)
```

Do not commit API keys to Git or share them publicly. If a real key has already been committed or exposed, revoke it and create a new one.

## Run the Project

### Run in Jupyter Notebook

1. Start Jupyter Notebook or JupyterLab.
2. Open `first_agent.ipynb`.
3. Install the required packages.
4. Configure your Google API key.
5. Run the notebook cells in order.
6. The final cell launches the Gradio chat interface.

Gradio will print a local URL in the notebook output. Open that URL in your browser to chat with the agent.

### Run as a Python application

The supplied project is currently provided as a Jupyter notebook. To run it as a standalone Python application, move the notebook code into a `.py` file, preserve the cell execution order, and add the dependency and API-key setup described above.

## Example Prompts

- `What is the current time in Kolkata?`
- `Search the web for the latest developments in AI.`
- `Translate "வணக்கம், எப்படி இருக்கிறீர்கள்?" into English.`
- `Translate "Good morning" into Tamil.`
- `When was Muse officially launched in India?`

## Project Structure

```text
.
├── first_agent.ipynb   # Agent implementation and Gradio interface
└── README.md           # Project documentation
```

## Current Scope and Notes

- The web search tool requests a maximum of three DuckDuckGo text results per query.
- Search failures currently return a generic `No results found` message; the exception details are not exposed to the user.
- The notebook does not currently implement persistent conversation memory between separate calls to the agent.
- The notebook uses a simple LangGraph model/tool loop; it is not currently a multi-agent research system.
- Search results are returned as text snippets. The current implementation does not open pages, crawl full websites, extract images, or generate formal citations.
- The Gradio interface is launched from the notebook's final cell.

## Possible Future Improvements

- Add persistent conversation history or checkpointing.
- Improve search error reporting and add retries.
- Add source links and a more structured search-results format.
- Add tests for each tool.
- Move configuration and agent logic into separate Python modules.
- Add support for more tools and languages.

## License

No license is specified in the supplied notebook. Add a license file before distributing the project if you want to define how others may use, modify, or share it.
