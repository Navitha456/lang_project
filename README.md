# Intelligent Student Assistant – LangGraph

A runnable Python/VS Code practical demonstrating:
- LangGraph `StateGraph`
- Nodes and normal edges
- Conditional routing for exam, programming, placement, library and general queries
- Shared state with `add_messages`
- Memory persistence using `MemorySaver` and `thread_id`
- Viewing saved conversation state

## 1. Requirements

- Windows 10/11, macOS or Linux
- Python 3.10 or newer (Python 3.11/3.12 recommended)
- Visual Studio Code
- VS Code Python extension

Check Python in the VS Code terminal:

```powershell
python --version
```

If `python` is not recognised on Windows, install Python from https://www.python.org/downloads/ and select **Add Python to PATH** during installation. Restart VS Code after installation.

## 2. Open the project

1. Extract the ZIP file.
2. Open VS Code.
3. Select **File → Open Folder**.
4. Select the extracted `intelligent_student_assistant` folder.
5. Select **Terminal → New Terminal**.

## 3. Create a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this once in the current terminal:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Then install dependencies:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 4. Run the application

From the project root folder:

```powershell
python src/student_assistant.py
```

Do not run the command from inside `src`; run it from the folder containing `requirements.txt`.

## 5. Try these sample queries

| Query | Expected category |
|---|---|
| When is the examination timetable published? | exam |
| Help me debug my Python program | programming |
| How should I prepare for placement interviews? | placement |
| Can I borrow a library book? | library |
| I need help planning my studies | general |

The application prints a category and a response for each query.

## 6. Demonstrate memory persistence

1. Start the application. The default thread is `student-101`.
2. Enter: `I need help with Python programming`.
3. Enter: `When is the examination?`.
4. Enter `/state`.
5. Observe that the same thread's earlier user and assistant messages are retained.
6. Enter `/new student-202` to switch to a different conversation.
7. Enter `/state`. The new thread should have no messages yet.
8. Ask a new question in `student-202`, then switch back using `/new student-101` and enter `/state`.

**Key concept:** A `thread_id` identifies a conversation. Reusing the same ID loads that thread's checkpointed state; a different ID creates a separate conversation.

## 7. Understand the workflow

```text
START
  |
  v
classify_query
  |
  +---- exam ---------> exam_node -----------+
  +---- programming --> programming_node ----+
  +---- placement ----> placement_node ------+--> END
  +---- library ------> library_node --------+
  +---- general ------> general_node --------+
```

- **State:** `messages` and `category` are shared graph data.
- **Nodes:** Python functions that classify a query or create a response.
- **Edges:** Connect the start, classifier, response nodes and end.
- **Conditional edge:** `route_query` chooses the destination from `category`.
- **Memory:** `MemorySaver` checkpoints state for each `thread_id`.

## 8. Important memory limitation

This project uses `MemorySaver`, which stores checkpoints in the running Python process. It is suitable for a classroom demonstration. The saved state is lost when the application process stops. For durable persistence across restarts, configure a database-backed LangGraph checkpointer such as SQLite or PostgreSQL.

This demo uses rule-based routing and prepared responses; it does not call an external LLM and does not require an API key or internet access after dependencies are installed.

## 9. Troubleshooting

**`python` is not recognised**
- Install Python and enable **Add Python to PATH**.
- Restart VS Code.
- Try `py --version` if the Python launcher is installed, then use `py -m venv .venv` and `py -m pip install -r requirements.txt`.

**`pip` is not recognised**
- Use `python -m pip install -r requirements.txt`.

**Virtual environment activation is blocked**
- Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again.

**`ModuleNotFoundError`**
- Confirm `.venv` is active.
- In VS Code press `Ctrl+Shift+P` → **Python: Select Interpreter** → choose the `.venv` interpreter.
- Run `python -m pip install -r requirements.txt` again.

**No previous messages appear**
- Confirm you reused the exact same `thread_id`.
- Remember that checkpoints are in-memory and do not survive an application restart.

## 10. Student extension tasks

1. Add a `fees` node and route fee-related queries to it.
2. Add a `hostel` node.
3. Add more keywords to each category.
4. Add a response timestamp to the graph state.
5. Compare two different thread IDs and explain the isolation.

## Official documentation

- https://docs.langchain.com/oss/python/langgraph/overview
- https://docs.langchain.com/oss/python/langgraph/graph-api
- https://docs.langchain.com/oss/python/langgraph/persistence
