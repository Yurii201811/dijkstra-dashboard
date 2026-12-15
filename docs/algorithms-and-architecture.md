# Algorithms and architecture

The four algorithms run on the same graph and emit steps that the inspector can replay. Choose an algorithm based on what you want the path to minimize.

## Algorithms

| Algorithm | What it optimizes | Requirements |
| --- | --- | --- |
| [Dijkstra](../src/dijkstra_dashboard/core/algorithms/dijkstra.py) | Total edge weight | Non-negative weights |
| [Breadth-first search (BFS)](../src/dijkstra_dashboard/core/algorithms/bfs.py) | Number of edges (hops) | Ignores weights |
| [Bellman–Ford](../src/dijkstra_dashboard/core/algorithms/bellman_ford.py) | Total edge weight, including negative weights | Reports a negative cycle reachable from the start |
| [A*](../src/dijkstra_dashboard/core/algorithms/astar.py) | Total edge weight, guided by node positions | Non-negative weights and a target |

**Dijkstra** settles the unvisited node with the smallest tentative distance and relaxes its outgoing edges. A relaxation replaces the best-known route to a neighbor when the new route costs less. With a target selected, the search stops when it settles that target. Negative edge weights raise an error.

**BFS** explores nodes in first-in, first-out order. On the built-in demo from A to E, BFS takes the direct edge in one hop, with edge weight 11. Dijkstra takes A → C → E, with total weight 8. The two results illustrate what their distance tables measure.

**Bellman–Ford** relaxes every edge for up to `|V| − 1` passes, where `|V|` is the number of nodes. It processes undirected edges in both directions and stops early if a pass changes nothing. If an edge from a reachable node can still improve in the final check, the app reports a negative cycle.

**A\*** orders nodes by `f = g + h`. Here `g` is the known cost from the start, and `h` is the straight-line distance to the target multiplied by a scale factor. The implementation takes the smallest ratio of weight to geometric length among edges with nonzero length. The scaled distance gives a consistent lower bound on remaining cost, so A\* returns an optimal path and can settle fewer nodes. If all edges have zero length or every ratio overflows, A\* uses a scale of zero and searches without geometric guidance.

## Architecture

| Part | How it works |
| --- | --- |
| [Graph and algorithms](../src/dijkstra_dashboard/core/) | The core contains the graph model, algorithms, sample graphs, and random generator. It runs and can be tested without Qt. PyQt6 widgets live in the [UI package](../src/dijkstra_dashboard/ui/). |
| [Step events and results](../src/dijkstra_dashboard/core/algorithms/runner.py) | Each algorithm’s `iter_steps` emits typed `visit`, `relax`, `skip`, and `final` events. `apply_steps` and `result_from_steps` use that stream to reconstruct distances, predecessors, paths, and visit order. |
| [Playback and scrubbing](../src/dijkstra_dashboard/ui/playback_controller.py) | `PlaybackController` owns the trace. Seeking to a position or stepping back replays `steps[:index]` from the beginning. The canvas draws the resulting `RenderFrame`, so reaching the same position produces the same view. |
| [Inspector](../src/dijkstra_dashboard/ui/inspector_panel.py) | Each algorithm defines pseudocode and a `step_line_map` from event kind and reason to highlighted lines. The [narration formatters](../src/dijkstra_dashboard/ui/narration.py) are pure functions with [tests that check the wording](../tests/core/test_narration.py). |
| [Undo and redo](../src/dijkstra_dashboard/ui/undo.py) | Graph edits store before-and-after snapshots on a Qt `QUndoStack`. Restoring a snapshot uses the same `set_graph` path as opening a file. |
| [Theme engine](../src/dijkstra_dashboard/ui/theme.py) | `ThemeManager` builds the Qt palette and stylesheet from immutable `Theme` definitions with per-state node and edge styles. It emits `theme_changed`, remembers the selection in a JSON config, and saves custom themes as JSON files. |

For a compact, commented walkthrough of Dijkstra, read the [teaching implementation](../lessons/shortest_path.py). It is the basis for the pseudocode in the inspector.

[Using the visualizer](usage.md) · [Quick start and screenshots](../README.md)
