# Code Graph

A codebase analysis tool that indexes your project into a searchable, navigable graph of functions, classes, and their relationships. Understand code structure, trace call chains, and search semantically across your codebase.

> This feature is desktop only. It requires a SurrealDB instance for storage.

## Overview

Code Graph parses your source code and builds a structured graph where each node is a function, method, or class, and each edge represents a call relationship (function A calls function B). Once indexed, you can search for any symbol by name, explore its callers and callees, and visually navigate the dependency graph.

This is useful for understanding unfamiliar codebases, tracing how data flows through a system, and identifying which functions are most central or most connected.

## Setting Up

### Prerequisites

Code Graph stores its data in SurrealDB. Make sure you have a SurrealDB instance running and connected (configure this in Settings under the Database section).

### Indexing a Project

1. **Navigate to Code Graph** in the sidebar.
2. **Select or create a project namespace** -- each indexed project gets its own namespace so you can switch between multiple codebases.
3. **Choose a directory** to ingest by clicking the folder icon and selecting your project root.
4. **Click Ingest** to start indexing. Progress events stream in real time, showing which files are being parsed and how many functions and relationships are being extracted.

Ingestion parses source files, extracts function definitions and call sites, and writes them to the graph database. The time depends on project size -- a small project takes seconds, a large one may take a minute or two.

> Tip: You can re-ingest at any time to pick up new changes. Clear the graph first if you want a fresh index rather than an incremental update.

## Searching

Use the search bar to find functions by name. Results appear as you type with debounced search. Each result shows the function name, file path, and the project namespace it belongs to.

Click a search result to add it to the visual graph and center the view on it. If the function is already in the graph, clicking it selects and pans to the existing node.

### Cross-Project Search

Switch to the "All Projects" view to search across every indexed project at once. Results include a project label so you can tell which codebase each function belongs to.

## Exploring the Graph

### Expanding Nodes

Click a function node to select it. Expand it to reveal the functions it calls (callees) and the functions that call it (callers). You can expand multiple hops deep to trace a call chain through your codebase.

### Context View

Select a function to see its full context: the function body (if stored during ingestion), its file path, and lists of callers and callees with hop counts.

### Callers and Callees

- **Callers** -- which functions invoke this function? Useful for understanding impact: if you change this function, what else might break?
- **Callees** -- which functions does this function call? Useful for understanding what a function depends on.

## Graph Statistics

The management panel shows statistics for the current namespace:

- Total number of functions indexed
- Total number of call relationships (edges)
- Number of files parsed
- Storage size

## Embeddings

For semantic search capabilities, you can generate vector embeddings for your indexed functions. This allows searching by meaning rather than exact name matches.

- **Generate embeddings** -- processes function signatures and bodies through an embedding model and stores the vectors.
- **Import embeddings** -- load pre-computed embedding files if available.

Embedding generation requires a local embedding server running on port 8585.

## Cloud Sync

If you have SurrealDB Cloud configured, you can sync your code graph data between devices. This is useful for indexing a project on one machine and searching it from another.

## Managing Projects

- **Switch namespaces** using the dropdown to move between indexed projects.
- **Clear** a project's graph data to remove all indexed functions and relationships.
- **Re-ingest** to update the graph after code changes.

> Tip: The Agent also has access to Code Graph through its tools. It can search the graph, expand call chains, and use the structural information to make better decisions about code changes.
