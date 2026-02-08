# Memory Agent

**Dynamic, Controllable, Reversible Memory Management for AI Coding Agents**

Let coding agents manage their own memory using what they do best — editing files. A task-aware CRUD approach to context management that outperforms traditional summarization.

## The Problem

As development progresses through multiple tasks, conversation history keeps growing:

```
Add Features → History Bloats → Context Fills Up → Agent Degrades
```

Traditional summary-based approaches lose critical details through generalization and cannot adapt to upcoming tasks.

## The Solution

Memory Agent performs intelligent CRUD operations on the memory file **before each task**, keeping context lean and relevant:

1. **Analyze** — Receive the next task and identify required context
2. **Scan** — Tag each section of the memory file by relevance: keep / compress / delete
3. **CRUD** — Create new notes, keep key info, compress verbose sections, delete outdated content
4. **Output** — Produce a refined memory file for the Coding Agent to use as efficient context

The original file is always backed up, making the process fully reversible.

## Interactive Demo

![Memory Agent Interactive Demo](assets/interactive-demo-screenshot.png)

The demo lets you select different task scenarios (Auth, API, UI) and watch how Memory Agent intelligently processes a memory file — color-coded by action (green = keep, purple = compress, red = delete) with a live agent log and before/after comparison.

## Why CRUD Beats Summary

| | Summary Method | Memory Agent CRUD |
|---|---|---|
| **Fidelity** | Generalized summaries lose critical details | Preserves original critical information |
| **Adaptability** | Static compression, cannot adapt to tasks | Dynamically adapts based on the next task |
| **Reversibility** | Irreversible — original information is lost | Fully reversible — original file is kept |
| **Granularity** | Coarse-grained, one-size-fits-all | Fine-grained, line-level CRUD operations |
| **Integration** | Requires custom tool integration | Reuses the agent's existing file-editing abilities |

## Key Insight

> "No new abstraction layers — it reuses the ability coding agents already excel at: **editing files**. The agent manages its own memory using the skills it already has. It is, in essence, an agent's **self-editing**."

## Getting Started

Open `index.html` in your browser to explore the interactive demo:

```bash
open index.html
```

No build tools or dependencies required — it's a single self-contained HTML file.

## License

[MIT](LICENSE)

## Citation

If you find this project useful, please citing it:

```bibtex
@misc{memoryagent2026,
  title   = {Memory Agent: Dynamic, Controllable, Reversible Memory Management for AI Coding Agents},
  author  = {Shijian Ma},
  year    = {2026},
  url     = {https://github.com/IIIIQIIII/memory-agent}
}
```
