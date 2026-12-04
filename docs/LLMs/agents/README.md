# AI Agents

The below list shows few most popular coding Agents:


- `Claude Desktop app` : you need to pay and not opensource
- `codex`
- `cursor`
- `OpenCode`: an open-source AI coding agent — a terminal app (TUI)
- `Hermes agent`: an open-source AI agent. https://github.com/nousresearch/hermes-agent. It provides free plan (models, skill)


| Tool                 | Primary Interface                            | License / Ownership             | Model Support                                    | Core Differentiator                                                                 |
|----------------------|----------------------------------------------|---------------------------------|--------------------------------------------------|-------------------------------------------------------------------------------------|
| Codex (OpenAI)       | CLI, Desktop app, IDE ext., Cloud/Web        | Proprietary (CLI is Apache 2.0) | OpenAI models only                               | Multi-agent parallel execution via built-in Git worktrees and cloud sandboxing.     |
| Claude (Claude Code) | CLI, Desktop, Web, VS Code/JetBrains         | Proprietary (Anthropic)         | Anthropic models only                            | Deep repository comprehension (1M token context) and high-precision reasoning.      |
| Cursor               | Full IDE (VS Code fork)                      | Proprietary                     | Multi-model (Claude, GPT, Gemini, etc.)          | Best-in-class real-time autocomplete (Tab), inline diffs, and daily coding UX.      |
| OpenCode             | Terminal UI (TUI), CLI, IDE ext., Desktop    | MIT (Open Source)               | Agnostic (BYOK, local models, Zen gateway)       | Community-owned harness with LSP diagnostics fed directly into the agent loop.      |
| Hermes Agent         | CLI/TUI, Desktop, Messaging (Telegram/Slack) | Open Source (Nous Research)     | Agnostic (200+ models via OpenRouter/Nous/local) | Persistent memory, autonomous skill creation, and 24/7 background/server execution. |

## Pros and cons

### OpenAI Codex

OpenAI's agentic coding system spans a local CLI, desktop app, and cloud environments, heavily geared toward delegating complex tasks.   

**Pros:**
- Parallel Multi-Agent Workflows: Uses built-in Git worktrees so multiple agents can refactor or build features simultaneously without merge conflicts.   
- Bundled Value & Surfaces: Included with existing ChatGPT plans, offering seamless continuity across desktop, web, mobile, and cloud tasks.   
- Strong Sandboxing: Features explicit approval modes and isolated command execution for running builds and tests safely.   

**Cons:**
- Strict Vendor Lock-in: Only works with OpenAI models.   
- Not Built for Inline Typing: Lacks the real-time, keystroke-by-keystroke autocomplete found in dedicated IDEs.   
- Platform & Surface Gaps: Certain desktop/multi-agent features have historically prioritized macOS, and its self-correction relies heavily on your existing test suite output rather than live IDE diagnostics.   

### Anthropic Claude (Claude Code)

Anthropic’s agentic coding assistant operates primarily in the terminal alongside IDE plugins and desktop/web interfaces, focusing on deep codebase understanding.   

**Pros:**
- Massive Context & Code Quality: Leverages a 1-million-token context window alongside flagship models (like Opus and Sonnet) to map complex dependencies accurately across large repositories.   
- Strong Ecosystem Integration: Native support for MCP servers (GitHub, Docker, Postgres, Linear) with unified memory/configuration across terminal, IDE, and Slack.
- Low Friction Setup: Requires minimal configuration to point at a repo and execute multi-file edits reliably.

**Cons:**
- Token Burn & Rate Limits: Heavy context usage on large codebases can quickly exhaust subscription limits or rack up high API costs.   
- Single-Vendor Ecosystem: Locked exclusively to Anthropic’s models.Over-Cautious Guardrails: Occasionally refuses benign edge-case prompts due to strict safety tuning.


### Cursor

An AI-native code editor built as a fork of Visual Studio Code, designed for active, hands-on human-AI pair programming.

**Pros:**
- Unmatched Daily Coding UX: Industry-leading predictive multi-line autocomplete ("Tab"), inline edits (Ctrl+K), and intuitive visual diff previews keep you in the driver's seat.  
- Model Flexibility: Lets you switch between frontier models from Anthropic, OpenAI, Google, and others within a single subscription.
- Zero Migration Friction: Imports VS Code extensions, themes, and keybindings in one click.   
- 
- 
**Cons:**
- Enterprise/Legacy Scale Limits: Can experience indexing lag or context drift on massive, complex legacy monorepos.
- Privacy vs. Feature Trade-offs: Enabling strict Privacy Mode disables cloud-dependent features like remote Background Agents.   
- Resource Overhead: Heavier on system memory than stock VS Code or lightweight terminal tools.   


### OpenCode

A fully open-source (MIT-licensed), community-driven terminal UI and coding harness built as an unopinionated 
alternative to proprietary CLI agents.   

**Pros:**
- Total Model & Hosting Freedom: Supports any provider via API keys, local models (Ollama, etc.) for air-gapped privacy, or routing cheap models for routine tasks.   
- LSP-Driven Self-Correction: Feeds real-time Language Server Protocol compiler and linter diagnostics directly back into the agent loop so it catches type errors immediately.
- Polished TUI & Forkability: Features a fast terminal interface with clean diffs, read-only "plan" vs. "build" agent modes, and full source-code customizability.   



**Cons:**
- Bring-Your-Own-Billing: No bundled flat-rate consumer subscription; you manage API keys and pay per token (unless running local models).   
- Lighter Safety Guardrails: Relies more on Git rollbacks and developer oversight rather than heavy enterprise cloud sandboxing.   
- Less Turnkey Polish: Requires manual setup of providers and configuration files (opencode.jsonc).



### Hermes Agent (Nous Research)

An open-source, general-purpose autonomous agent framework designed to live on a server or local machine, learn over time, and interact across messaging apps as well as the terminal.   

**Pros:**
- Closed Learning Loop & Memory: Automatically creates reusable "skills" after solving complex tasks, curates persistent cross-session memory, and indexes past conversations.
- Always-On & Omnichannel: Runs 24/7 on a cheap VPS or serverless backend (Modal/Daytona) and communicates via Telegram, Discord, Slack, WhatsApp, or CLI, complete with cron scheduling and webhooks.
- Broad Model & Backend Support: Works with 200+ models (OpenRouter, Nous Portal, local endpoints) and executes across local, Docker, SSH, or cloud backends.



**Cons:**
- Broader Scope, Less IDE-Native: Built as a general personal/devops autonomous agent rather than a specialized code editor; lacks tight inline editor diffs or LSP-centric coding loops.
- Higher Setup & Ops Complexity: Getting the full value (messaging gateways, VPS hosting, webhooks, MCP toolsets) requires significantly more configuration than installing an IDE or CLI tool.   
- Unattended Autonomy Risks: Granting persistent terminal/webhook execution on remote servers requires careful permission scoping to avoid unintended actions.   


## Which Should You Choose?
- Choose Cursor if you want the fastest, smoothest interactive IDE experience with real-time autocomplete for day-to-day coding.   
- Choose Claude Code if you want maximum reasoning quality and deep comprehension across large, complex codebases from the terminal.   
- Choose Codex if you are already in the OpenAI ecosystem and want to parallelize large refactors across multiple isolated agents.   
- Choose OpenCode if you want an open-source, vendor-neutral CLI with local model support and live LSP error feedback.   
- Choose Hermes Agent if you want a persistent, 24/7 autonomous assistant that remembers workflows, runs scheduled jobs, and reports to you over Telegram or Slack. 
