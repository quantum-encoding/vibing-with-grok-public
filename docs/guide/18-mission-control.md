# Mission Control

Multi-agent workflow orchestration for complex projects. Define a high-level goal, and Mission Control breaks it down into tasks, assigns worker agents, and coordinates their execution with dependency management and parallel processing.

> This feature is desktop only. It requires a sandbox path to be configured.

## Overview

Mission Control is designed for tasks too large for a single agent session. Instead of one agent doing everything sequentially, Mission Control creates a structured plan (a directed acyclic graph of tasks), then dispatches multiple worker agents to execute tasks in parallel where possible, respecting dependency ordering.

Each worker agent gets its own isolated context, has access to the full Agent toolkit (file operations, shell commands, code search, etc.), and reports back with a summary and list of artifacts when complete.

## How It Works

A mission goes through these phases:

1. **Planning** -- an architect agent analyzes your goal and the project codebase, then creates a task plan.
2. **Execution** -- worker agents execute tasks, with parallel tasks running simultaneously up to a configurable limit.
3. **Completion** -- all tasks finish (or fail), and you can review the results.

## Creating a Mission

### Architect Mode (Recommended)

1. **Navigate to Mission Control** in the sidebar.
2. **Describe your goal** in the text area. Be specific about what you want accomplished. For example: "Add user authentication with JWT tokens, a login page, and protected API routes."
3. **Select a model** for the architect and workers. Available models include Grok and Claude variants.
4. **Set parallelism** -- the maximum number of worker agents that can run simultaneously (default: 2).
5. **Set cost limits** (optional) -- cap the total mission cost or per-task cost to prevent runaway spending.
6. **Click Create Mission**.

The architect agent then:

- Explores your project using `read_file`, `list_directory`, and `search_code`.
- Creates tasks (typically 3 to 15) with clear instructions, each scoped to modify 1 to 3 files.
- Sets dependency relationships between tasks so they execute in the right order.
- Writes shared context that all workers can reference for project-wide conventions and decisions.
- Finalizes the plan with a title and summary.

You can watch the architect's thinking process stream in real time.

### Direct Mode

If you already know exactly what tasks you need, use Direct mode to define them yourself:

1. Switch to the **Direct** tab in the creation form.
2. **Load a task file** (CSV or JSON) or define tasks manually.
3. Each task needs: an ID, a title, detailed instructions, and optional dependency IDs.

**CSV format:**

```
id,title,instructions,depends_on,model
setup,Project Setup,Initialize the project structure and install dependencies,,
api,API Routes,Create REST API endpoints for user management,setup,
ui,Frontend UI,Build the login and dashboard pages,setup,
tests,Integration Tests,Write tests for API and UI,api;ui,
```

The `depends_on` column uses semicolons to separate multiple dependency IDs. The `model` column is optional and overrides the mission default for that task.

**JSON format:**

```json
[
  {
    "id": "setup",
    "title": "Project Setup",
    "instructions": "Initialize the project...",
    "dependsOn": []
  },
  {
    "id": "api",
    "title": "API Routes",
    "instructions": "Create REST API endpoints...",
    "dependsOn": ["setup"]
  }
]
```

## Viewing Missions

Mission Control offers two view modes:

### Card View

Tasks are displayed as cards arranged by dependency level. Cards at the same level can run in parallel. Each card shows:

- Task title and status (pending, running, completed, failed)
- Dependency links
- Cost incurred
- Result summary when complete

### Canvas View

A visual DAG (directed acyclic graph) where tasks are nodes and dependencies are edges. This gives you a bird's-eye view of the workflow structure and how tasks relate to each other. Drag to pan, scroll to zoom.

## Execution

Click **Execute** on a planned mission to start running it. Mission Control:

1. Identifies tasks with no unmet dependencies (level 0) and starts them first.
2. As tasks complete, it checks which downstream tasks are now unblocked and starts them.
3. Up to `max_parallel` tasks run simultaneously.
4. If a task fails, dependent tasks are skipped.

### Monitoring

While a mission runs, task cards update in real time:

- **Pending** -- waiting for dependencies to complete.
- **Ready** -- dependencies met, queued to start.
- **Running** -- a worker agent is actively executing this task.
- **Completed** -- finished successfully, with a result summary.
- **Failed** -- encountered an error, with an error message.

A summary bar at the top shows overall progress: total tasks, completed, failed, running, and accumulated cost.

### Controls

- **Pause** a running mission to stop launching new tasks (already-running tasks continue to completion).
- **Cancel** a mission to abort all remaining work.
- **Remove** a completed or cancelled mission from the list.

## Mission Workspace

Each mission creates a workspace on disk at your sandbox path:

- `workspace/` -- where worker agents create and modify files.
- `.plan/context.md` -- shared context written by the architect, read by all workers.
- `.plan/notes/` -- additional planning artifacts.
- `.logs/worker-{task-id}.jsonl` -- per-task JSONL logs of every tool call and result.
- `.vibing/missions/{id}.json` -- persisted mission state.

Missions persist to disk, so you can close the app and come back later to review past missions.

## Git Integration

Missions use a global git mutex to prevent parallel workers from creating conflicting commits. Each worker's file changes are tracked, and the overall mission can be associated with a git branch.

## Cost Management

Set cost limits when creating a mission to prevent unexpected spending:

- **Max total cost** -- caps the total spend across all tasks. Execution pauses if the limit is reached.
- **Max task cost** -- caps spending per individual task.

The summary bar shows a running total of costs across all workers.

> Tip: Start with a small mission (3 to 5 tasks) to get a feel for how the architect plans work before tackling larger goals. Review the architect's plan before executing to make sure the task breakdown makes sense.
