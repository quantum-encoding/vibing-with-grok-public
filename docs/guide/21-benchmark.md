# Benchmark

The Benchmark feature lets you run standardized coding tasks across multiple AI models, then compare their performance on pass rate, speed, and cost. It is useful for choosing the right model for your workload or tracking how models improve over time.

> This feature is available on desktop only.

## Benchmark Modes

### Competitive Mode

Tasks are divided across teams using a work-stealing scheduler. Each task is solved by one team. This mode tests throughput -- which team can solve the most tasks fastest.

### Comparison Mode

Every team runs every task. After each task, an AI judge reviews and scores all solutions on a 1-10 scale. This mode provides a direct head-to-head comparison of solution quality.

## Setting Up a Benchmark

1. Navigate to the **Benchmark** page.
2. Choose a **Mode** (Competitive or Comparison).
3. Configure your **Teams** (1-4):
   - Name each team.
   - Select a model for each team.
   - Set worker concurrency (1-5) -- how many tasks a team can run in parallel.
4. If using Comparison mode, select a **Review Judge Model** to score solutions.
5. Adjust **Options**:
   - **Max Retries** -- How many times a failed task can be retried (0-3).
   - **Max Iterations** -- Tool-call loop limit per task (5-30).
   - **Max Tokens** -- Output token limit (4096-65536).
   - **Shuffle task order** -- Randomize which tasks are attempted first (Competitive mode).
6. Optionally filter by **Task Categories**: Data Structures, Algorithms, Concurrency, String Processing, Systems.
7. Click **Start** to begin.

## Task Bank

The benchmark includes a built-in bank of coding tasks organized by category and difficulty (easy, medium, hard). You can manage tasks through the **Task Manager** section on the setup page -- view existing tasks, see their categories and difficulty levels, and filter by category.

## Monitoring Progress

Switch to the **Monitor** tab during a benchmark run. The job board shows:

- Each team as a lane with its active and completed tasks.
- Real-time status updates as tasks are picked up, worked on, and completed.
- A live scoreboard showing pass/fail counts per team.

## Results Dashboard

After the benchmark completes, the **Results** tab shows comprehensive analytics:

### Team Summary Cards

Each team gets a card showing total passed/attempted, pass rate, average time per task, total cost, average iterations, and steal counts (Competitive mode).

### Charts

- **Pass Rate by Category** -- Bar chart comparing teams across task categories.
- **Pass Rate by Difficulty** -- Bar chart broken down by easy, medium, and hard.
- **Task Completion Timeline** -- Line chart showing how quickly each team accumulated passes over time.
- **Average Cost per Task** -- Bar chart of per-task spending by team.
- **Average Time per Task** -- Bar chart of solve time by team.

### Per-Task Results Table

A detailed table listing every task with its category, difficulty, and each team's pass/fail result with solve time.

### AI Reviews (Comparison Mode)

When using Comparison mode, an expandable review section shows the judge's score and summary for each team's solution. You can view solutions side by side with the **View code side-by-side** link.

## Leaderboard

The **Leaderboard** tab tracks results across multiple benchmark runs, letting you see how models perform over time and across different configurations.

## Tips

- Start with 2 teams and a category filter to keep initial runs fast and cheap.
- Comparison mode costs more (every team runs every task, plus judge reviews) but gives much richer data.
- The judge model does not need to be expensive -- Grok 4.1 Non-Reasoning works well as a reviewer.
- Use the category filter to focus on the task types most relevant to your work.
