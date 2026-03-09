# Worktree Arena

The Worktree Arena lets you run multiple AI agents in parallel, each working in its own isolated git worktree. Give the same task to different models and compare their solutions side by side, or run different tasks simultaneously without conflicts.

> This feature is available on desktop only.

## Key Concepts

- **Arena** -- A session containing 2-6 agents working in parallel.
- **Worktree** -- Each agent gets a full, isolated copy of your repository via git worktrees. Changes in one agent's worktree do not affect another.
- **Race mode** -- All agents receive the same prompt. Compare how different models solve the same problem.
- **Isolation mode** -- Each agent gets its own prompt. Run unrelated tasks in parallel on the same codebase.

## Creating an Arena

1. Navigate to the **Worktree Arena** page and click **+ New Arena**.
2. Enter a **Title** for the arena.
3. Choose a **Mode**:
   - **Race** -- Same prompt, different models compete.
   - **Isolation** -- Different prompts, parallel work.
4. Select a **Source Repository** by browsing to a local git repo.
5. Set a **Max Duration** per agent (2m, 5m, 10m, or 30m).
6. Configure your **Agents** (2-6). For each agent, set a label and choose a model. In Isolation mode, each agent also gets its own prompt.
7. Click **Launch Agent**.

> Each agent gets a full working copy of the repo, including build artifacts like `node_modules` or `target/`. Large repos will use more disk space.

## Race Presets

In Race mode, quick presets help you get started:

- **Grok vs Claude** -- Two agents with Grok 4.1 Fast Reasoning and Claude Sonnet 4.6.
- **Triple Threat** -- Three agents adding GPT-5 to the mix.

You can customize agents after applying a preset.

## Advanced Settings

Expand the **Advanced Settings** section for fine-grained control:

- **Max Iterations** -- How many tool-call loops each agent can run (10-100).
- **Test Verification** -- Automatically run tests after the agent finishes. If tests fail, the agent is forced to fix its work. Set the number of verification retries (0-10).
- **Post-Completion Review** -- Optionally select a model to review each agent's output after completion, providing an independent quality assessment.

## Monitoring an Arena

Click an arena in the list to see its detail view. Each agent is displayed as a card showing:

- Status (running, completed, failed, cancelled)
- The model being used
- Running cost

You can **Cancel** a running arena at any time.

## Comparing Results

Once agents finish, click **Compare Diffs** to see what each agent changed:

- A side-by-side diff view shows files changed, lines added, and lines removed for each agent.
- Expand the full diff to see exactly what code was written.
- Click **Accept This** on the winner to merge that agent's changes back into your source branch.
- Choose between a **squash merge** (single commit) or a full merge.

The accepted winner is marked with a trophy badge.

## Cleanup

After you have reviewed and merged (or discarded) results, click **Cleanup Worktrees** to delete the temporary worktree directories and free disk space. This requires confirmation.

## Tips

- Race mode is great for evaluating which model handles your specific coding tasks best.
- Isolation mode works well for parallelizing independent feature work across your codebase.
- Keep max duration reasonable -- 5 minutes is usually enough for focused tasks, while 30 minutes suits larger features.
- Always review diffs carefully before accepting a winner, especially for non-trivial changes.
