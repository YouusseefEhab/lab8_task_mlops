# MLOps Lab 8 — Multi-Agent Code Assistant

A local AI workflow that generates and reviews Python code using LangGraph and Ollama.

## Features

- Developer agent generates code and incorporates feedback.
- Reviewer agent checks the generated code and returns an approval decision.
- A supervisor routes tasks to the appropriate agent.
- SQLite checkpoints preserve execution state.
- Conditional routing allows revisions, with a maximum of three attempts.

## Architecture

```mermaid
flowchart TD
    A([Start]) --> S[Supervisor]
    S -->|Generate or revise| D[Developer]
    D --> S
    S -->|Review needed| R[Reviewer]
    R --> S
    S -->|Approved or retry limit| E([End])
    S -.- M[(SQLite checkpoints)]
```

## Setup

Install Python 3.10+ and [Ollama](https://ollama.com/). Run the following commands in PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
ollama pull qwen2.5-coder:1.5b
ollama pull llama3.2:3b
```

Ensure Ollama is running.

## Usage

```powershell
python main.py
```

Example input: `Write a Python function to calculate factorial.`

To capture a real execution log:

```powershell
python main.py | Tee-Object -FilePath execution_log.txt
```

The output includes the generated code, review feedback, approval status and number of attempts. Model approval is not a substitute for executing unit tests.

## Project files

- `main.py`: agents, state and workflow.
- `requirements.txt`: Python dependencies, including `langgraph-checkpoint-sqlite`.
- `memory.db`: automatically generated checkpoint database.
- `execution_log.txt`: captured execution log.

## References

- [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)
- [ChatOllama](https://docs.langchain.com/oss/python/integrations/chat/ollama)
