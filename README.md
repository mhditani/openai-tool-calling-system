# OpenAI Tool Calling Weather Assistant

A Python project demonstrating **OpenAI function calling / tool calling** using `gpt-4o-mini` and an external weather API.

This project shows how an AI model can decide when to call a real function, pass structured arguments, retrieve external data, and use the result to generate a final natural-language response.

---

## Project Overview

This application asks the model a weather question, allows it to call a custom Python function, retrieves live weather data from the **Open-Meteo API**, and then sends the tool result back to the model to produce a final answer.

The example question used in the project is:

```text
What is the weather like in Beirut today?
```

The model identifies that it needs weather data, calls the `get_weather` tool with coordinates, receives the current temperature, and responds with a user-friendly answer.

---

## Key Features

- OpenAI tool calling with `gpt-4o-mini`
- Custom Python function exposed as a model tool
- Structured JSON schema for tool arguments
- External API integration using Open-Meteo
- Multi-step LLM workflow
- Tool result passed back to the model
- Environment variable support with `.env`

---

## Tech Stack

- Python
- OpenAI Python SDK
- Requests
- python-dotenv
- Open-Meteo API
- JSON tool schemas

---

## Project Structure

```text
openai-tool-calling-system/
│
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

---

## How It Works

### 1. Load Environment Variables

```python
from dotenv import load_dotenv

load_dotenv()
```

The project loads the OpenAI API key from a local `.env` file.

---

### 2. Initialize OpenAI Client

```python
from openai import OpenAI

client = OpenAI()
```

---

### 3. Define a Weather Function

```python
def get_weather(latitude, longitude):
```

This function calls the Open-Meteo API and returns the current temperature for the provided coordinates.

---

### 4. Register the Function as a Tool

The weather function is exposed to the model using a structured tool schema:

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get current temperature for provided coordinates in celsius",
            "parameters": {
                "type": "object",
                "properties": {
                    "latitude": {"type": "number"},
                    "longitude": {"type": "number"}
                },
                "required": ["latitude", "longitude"],
                "additionalProperties": False
            },
            "strict": True
        }
    }
]
```

This allows the model to call the function with valid structured arguments.

---

### 5. Model Chooses the Tool

The model receives the user question:

```python
messages = [
    {
        "role": "user",
        "content": "What is the weather like in Beirut today?"
    }
]
```

Then it decides whether to call the registered tool.

---

### 6. Execute the Tool Call

The project extracts tool arguments from the model response:

```python
tool_call = completion.choices[0].message.tool_calls[0]
args = json.loads(tool_call.function.arguments)
```

Then executes the Python function:

```python
result = get_weather(args["latitude"], args["longitude"])
```

---

### 7. Send Tool Result Back to the Model

The weather result is appended to the conversation as a tool message:

```python
messages.append({
    "role": "tool",
    "tool_call_id": tool_call.id,
    "content": str(result)
})
```

The model then generates the final answer using the retrieved data.

---

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

The `.env` file is ignored by Git and should never be uploaded to GitHub.

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/mhditani/openai-tool-calling-system.git
cd openai-tool-calling-system
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add your OpenAI API key

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

### 4. Run the script

```bash
python main.py
```

---

## Example Output

The script prints:

- The initial model response
- The tool execution result
- The final model-generated answer

Example final answer:

```text
The current temperature in Beirut is around 24°C.
```

---

## What I Learned

Through this project, I practiced:

- Building OpenAI tool-calling workflows
- Creating structured function schemas
- Parsing model-generated tool arguments
- Connecting LLMs to external APIs
- Managing multi-step AI interactions
- Passing tool outputs back into model conversations
- Using environment variables for API keys

---

## Why This Project Matters

Tool calling is a core capability in modern AI applications. It allows language models to go beyond text generation and interact with real systems, APIs, databases, and functions.

This project demonstrates a practical AI engineering workflow used in:

- AI agents
- Assistants
- Automation systems
- Data retrieval tools
- API-connected LLM applications

---

## Future Improvements

Potential improvements include:

- Add support for multiple cities
- Convert city names to coordinates automatically
- Add humidity and wind speed to the final answer
- Build a Gradio or Streamlit interface
- Add error handling for failed API calls
- Support multiple tools
- Add logging and testing
- Deploy as a web application

---

## Author

Created by Mohammad Itani
