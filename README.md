# BlendAI Swarm

![Version](https://img.shields.io/badge/version-2.0.0--Beta-blue)
![Blender](https://img.shields.io/badge/Blender-3.0%2B-orange)
![Backend](https://img.shields.io/badge/Backend-FastAPI-009688)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB)
![License](https://img.shields.io/badge/License-MIT-green)

An experimental multi-agent AI assistant for Blender (`3.0+`) that translates natural-language prompts into audited `bpy` Python scripts using a four-agent collaboration loop, scene-state awareness, reusable skill libraries, and a real-time WebSocket assistant UI.

> [!CAUTION]
> **Experimental Beta (`v2.0.0-Beta`)**: BlendAI Swarm is a prototype and has not yet been field-tested in a live production Blender environment. Behavior is currently verified through automated backend test suites using mocked LLM responses. Generated scripts execute inside Blender and can invoke system modules when permitted; review outputs and use at your own risk.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Backend Setup](#1-backend-setup)
  - [2. Frontend Setup](#2-frontend-setup)
  - [3. Blender Add-on Setup](#3-blender-add-on-setup)
- [API Reference](#api-reference)
- [Security and Guardrails](#security-and-guardrails)
- [Testing](#testing)
- [Contributing](#contributing)
- [License and Contact](#license-and-contact)

---

## Features

- **Four-Agent Autonomous Swarm**: Collaborates across `ManagerAgent`, `PlannerAgent`, `ExecutorAgent`, and `CriticAgent` with up to 3 self-correction turns per request.
- **Scene Awareness**: The Blender add-on serializes the active object, scene objects (with types), materials, and collections into a compact context summary sent with each prompt.
- **Reusable Skill Library**: Discovers `.py` and `.txt` skill scripts in `backend/skills/` using mtime-aware caching and supports non-destructive evolutionary versioning (`_v2`, `_v3`, ...) when skills are promoted.
- **Persistent Session Memory**: Stores conversation prompts and generated scripts (never API keys) in human-readable Markdown files under `backend/memory/`.
- **Real-Time Assistant UI**: React + Vite web interface connected over WebSockets to stream per-agent progress (`WAITING`, `IN_PROGRESS`, `DONE`, `FAILED`) and bridge approved code back into Blender.
- **OpenAI-Compatible & Local LLM Support**: Works with OpenAI (`gpt-4o` default) or any OpenAI-compatible endpoint via `API Base URL` (such as Ollama at `http://localhost:11434/v1`).
- **Safety & Approval Controls**: Enforces per-session rate limiting, API key redaction in logs/errors, prompt-injection sanitization, path/command checks, and manual `NEEDS_APPROVAL` confirmation for elevated system actions.

---

## Architecture

```mermaid
flowchart LR
    Blender["Blender Add-on (blender_ai_agent.py)"]
    UI["Web Assistant UI (React + Vite :5173)"]
    API["FastAPI Backend (backend/main.py :8000)"]
    Swarm["SwarmManager (Manager / Planner / Executor / Critic)"]
    LLM["OpenAI-Compatible LLM API"]
    Store["Skills & Markdown Memory (backend/skills, backend/memory)"]

    Blender -- "POST /run (prompt + scene_summary)" --> API
    Blender -- "GET /get_pending_code/{session_id} (1s poll)" --> API
    UI -- "POST /run & POST /submit_execution/{session_id}" --> API
    API -- "WS /ws/progress/{session_id}" --> UI
    API --> Swarm
    Swarm <--> LLM
    Swarm <--> Store
```

### Swarm Workflow

1. **Manager (`ManagerAgent`)**: Inspects the prompt and skill catalog, identifies required specialist roles (including `SystemExpert` for OS/file tasks), selects existing `.py` skills, and detects explicit `SAVE_AS_SKILL` requests.
2. **Planner (`PlannerAgent`)**: Converts the user prompt, sanitized session history, and current scene summary into an ordered technical plan.
3. **Executor (`ExecutorAgent`)**: Writes raw `bpy` Python code (with `os`, `subprocess`, and `pathlib` access when needed), referencing any selected skills.
4. **Critic (`CriticAgent`)**: Reviews generated code for logic, intent alignment, and safety:
   - `OK` — Approved; returns code and persists the turn to session memory (and saves a new skill if marked `[PROMOTABLE: name, description]`).
   - `NEEDS_APPROVAL: [Reason]` — Pauses execution until the user explicitly confirms via **APPROVE & RUN** in the Web UI.
   - `SECURITY_ALERT: [Reason]` — Halts execution immediately and blocks the script.
   - Other feedback — Loops back to `ExecutorAgent` for refinement (up to 3 iterations).

---

## Repository Structure

```text
BlendAI/
├── blender_ai_agent.py           # Blender 3.0+ add-on (Preferences, View3D Sidebar, Polling Bridge)
├── backend/
│   ├── main.py                   # FastAPI server, WebSocket progress manager, rate limiter, execution queue
│   ├── requirements.txt          # Python backend dependencies
│   ├── run_tests.py              # Master unittest orchestrator
│   ├── agents/
│   │   ├── swarm_manager.py      # Iterative 4-agent orchestration loop
│   │   └── specialized_agents.py # System prompts and wrappers for Manager, Planner, Executor, Critic
│   ├── skills/                   # Built-in & promoted Blender skill scripts
│   │   ├── cleanup_orphan_data.py
│   │   ├── geometry_studio_backdrop.py
│   │   ├── library_v1.py
│   │   ├── lighting_studio_pro.py
│   │   ├── material_pbr_setup.py
│   │   ├── scene_physica_setup.py
│   │   └── scene_utils.py
│   ├── utils/
│   │   ├── llm_client.py         # OpenAI-compatible client with timeouts & key redaction
│   │   ├── persistent_memory.py  # Markdown session logs & untrusted history sanitization
│   │   ├── safety_guard.py       # Directory whitelisting & command/code safety checks
│   │   └── skill_manager.py      # MTime-cached skill catalog, sanitization, and _vN versioning
│   └── tests/                    # Automated unit, routing, security, and swarm tests
├── frontend/
│   ├── package.json              # React 19 + Vite 8 application manifest
│   └── src/
│       └── App.jsx               # Chat UI, WebSocket agent status tracker, approval & 3D bridge controls
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

---

## Prerequisites

- **Blender**: `3.0.0` or newer
- **Python**: `3.10+` (for running the backend standalone or via Blender's bundled Python)
- **Node.js & npm**: Required for the React + Vite frontend (`frontend/`)
- **LLM Access**: An OpenAI API key, compatible provider key, or a local server such as Ollama (`http://localhost:11434/v1`)

---

## Getting Started

### 1. Backend Setup

Install the Python dependencies and start the FastAPI server (listens on `http://0.0.0.0:8000`):

```bash
pip install -r backend/requirements.txt
python backend/main.py
```

Verify the server is running:

```bash
curl http://localhost:8000/
# {"message":"BlendAI Swarm is Online"}
```

Backend logs are written to stdout and `backend/blendai_swarm.log`.

### 2. Frontend Setup

In a separate terminal, start the Vite development server (listens on `http://localhost:5173`):

```bash
cd frontend
npm install
npm run dev
```

### 3. Blender Add-on Setup

1. Open Blender and navigate to **Edit > Preferences > Add-ons**.
2. Click **Install...** and select `blender_ai_agent.py` (or install from the cloned repository directory so `backend/main.py` can be resolved by the **Launch AI Backend** button).
3. Enable the **BlendAI Swarm** add-on.
4. Expand the add-on preferences and configure:
   - **API Key**: Your OpenAI-compatible API key.
   - **API Base URL**: Defaults to `https://api.openai.com/v1` (set to e.g. `http://localhost:11434/v1` for Ollama).
   - **Model**: Defaults to `gpt-4o`.
   - **Server URL**: Defaults to `http://localhost:8000`.
5. (Optional) Use **Prepare Environment** to install backend packages into Blender's Python and **Launch AI Backend** to start `backend/main.py` in a background process.
6. Open the 3D Viewport sidebar (`N`), select the **BlendAI** tab, and either:
   - Enter a prompt under **Quick Command** and click **Invoke Swarm**, or
   - Click **Launch AI Copilot** to open `http://localhost:5173` and start the polling bridge.

---

## API Reference

| Method / Protocol | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/` | Health check returning online status. |
| `POST` | `/run` | Executes `SwarmManager.resolve` with `prompt`, `api_key`, `session_id`, `model`, `base_url`, and optional `scene_summary`. |
| `WS` | `/ws/progress/{session_id}` | Streams real-time JSON status events (`agent`, `status`, `state`) to connected UI clients. |
| `POST` | `/submit_execution/{session_id}` | Queues approved Python code from the Web UI for Blender retrieval. |
| `GET` | `/get_pending_code/{session_id}` | Polled by the Blender add-on to fetch and clear queued code. |
| `POST` | `/reset` | Deletes the persisted Markdown history for `session_id`. |

---

## Security and Guardrails

BlendAI Swarm implements defense-in-depth safeguards across the backend:

- **API Key Protection**: Keys are never written to `backend/memory/*.md` session files and are scrubbed (`[REDACTED]` / `[REDACTED_API_KEY]`) if they appear in provider or runtime error messages.
- **Rate Limiting**: `/run` enforces a limit of `10` requests per minute per `session_id` (`HTTP 429` on exceed).
- **Prompt Injection Defense**: Loaded skill snippets and historical turns are filtered with pre-compiled regex rules (`[REDACTED_POTENTIAL_INJECTION]`) and isolated inside `[UNTRUSTED_HISTORY_DATA_*]` and `[UNTRUSTED_SKILL_DATA_*]` delimiters.
- **System Safety Guard (`SafetyGuard`)**: Provides directory whitelisting (`is_path_safe`), destructive command pattern blocking (`rm -rf`, `format `, `mkfs`, `dd `, fork bombs, recursive `del`), and primary code audits for deletion calls (`rmdir`, `remove`, `unlink`).
- **Manual Approval Gate**: Actions flagged with `NEEDS_APPROVAL` by `CriticAgent` are held in the Web UI until explicitly confirmed by the user.

---

## Testing

The backend includes a `unittest`-based test suite under `backend/tests/` covering agent logic, FastAPI routing, session persistence, skill versioning, prompt-injection resistance, concurrency, and Blender add-on registration structure.

Run the full test orchestrator after installing `backend/requirements.txt` (and `httpx` if not pulled transitively):

```bash
python backend/run_tests.py
```

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, agent prompt guidelines, and pull request requirements, and [CHANGELOG.md](CHANGELOG.md) for release history.

---

## License and Contact

- **License**: [MIT License](LICENSE) — Copyright (c) 2026 Ashley Immanuel
- **Author**: Ashley Immanuel
- **Email**: [immanuelashley77@gmail.com](mailto:immanuelashley77@gmail.com)
- **LinkedIn**: [Ashley Immanuel](https://www.linkedin.com/in/ashley-immanuel-81609731b/)
