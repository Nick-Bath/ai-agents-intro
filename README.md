Intro to local AI agents

Google ADK  →  LiteLLM  →  Ollama  →  Local model

## Prerequisities
- python 3.10 or later
- [Ollama](https://ollama.com)

## Setup
1. Clone the repository 
    ```
    git clone https://github.com/Nick-Bath/ai-agents-intro
    cd ai-agents-intro
    ```

2. Create and activate a virtual environment:
    ```
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3. Install Python dependenices:
    ```
    pip install -r requirements.txt
    ```

4. Pull a local model:
    ```
    ollama pull gemma3
    ```

5. Copy the example environment file and fill in your values:
    ```
    cp .env.example .env
    ```


