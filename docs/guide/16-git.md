# Git Dashboard

A full version control interface built into the app. View repository status, browse commits, manage branches, stage and commit changes, push and pull, and inspect diffs -- all without touching the command line.

> This feature is desktop only.

## Getting Started

1. **Navigate to Git** in the sidebar.
2. **Add a repository** by clicking the **+** button in the repo sidebar and selecting a folder that contains a git repository. Your current sandbox path is offered as a quick-add option if it is a git repo.
3. **Select a repository** from the sidebar to load its data.

You can add multiple repositories and switch between them using the sidebar.

## Tabs

The Git Dashboard is organized into tabs across the top:

### Status

The main working area. Shows your current branch, upstream tracking info, and ahead/behind counts. Files are grouped into three sections:

- **Staged** -- files ready to be committed. Click a file to unstage it.
- **Unstaged** -- modified files not yet staged. Click a file to stage it.
- **Untracked** -- new files not tracked by git.

If a merge or rebase is in progress, a status banner appears at the top with the current operation details and conflict information.

From the Status tab you can:

- **Stage/unstage** individual files or all files at once.
- **Commit** staged changes with a commit message.
- **Push** commits to the remote.
- **Pull** changes from the remote.

### Commits

A scrollable list of commits on the current branch. Each entry shows the short SHA, commit message, author, and date. Click a commit to view its full details and the files it changed.

### Graph

A visual commit graph (DAG) showing the branching and merging history of the repository. Commits are displayed as nodes with lines connecting parent and child commits. Branch and tag labels are shown inline.

### Branches

Lists all local and remote branches. The current branch is highlighted. From here you can:

- **Switch** to a different branch.
- **Create** a new branch.
- **Delete** a branch.

### Changes

A diff viewer for inspecting file changes. Select a file to see a side-by-side or unified diff showing additions, deletions, and modifications with line numbers.

### Sync

Shows the sync status between your local branch and its remote tracking branch. Displays:

- How many commits you are ahead or behind.
- A list of local commits not yet pushed.
- A list of remote commits not yet pulled.
- The time of the last fetch.

Use this tab to understand what will happen when you push or pull.

### Tags

Lists all tags in the repository with their associated commit SHA, date, and message. Create and manage tags from this view.

### Stash

Manage your git stash. View stashed changes, apply or drop individual stash entries.

### Checkpoints

If you are using the Agent, this tab shows git checkpoints -- automatic commits the Agent creates after modifying files. Each checkpoint records what the Agent changed, giving you a full audit trail. You can revert to any checkpoint to undo Agent changes.

## Merge Conflict Resolution

When a merge or rebase results in conflicts, the Status tab shows a banner indicating the operation in progress and lists the conflicted files. Resolve conflicts in the Code Editor, then stage the resolved files and continue the operation.

## Rebase

Access the rebase panel to reorganize your commit history. The rebase interface lets you reorder, squash, or edit commits before pushing.

> Tip: The Git Dashboard auto-refreshes when you switch to it, but you can also click the refresh button to manually update the status after making changes outside the app.
