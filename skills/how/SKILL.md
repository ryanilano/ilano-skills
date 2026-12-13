---
name: how
description: Explain how a subsystem, feature or flow in this codebase works, as an onboarding-level architectural explanation. Use for "how does X work" questions, and to critique a subsystem's architecture.
---

# How

Explore the codebase to answer "how does X work?" questions. Produce clear architectural explanations at the level of a senior engineer onboarding onto a subsystem — enough to build a working mental model, not so much that it reads like annotated source code.

Two modes:

1. **Explain** (default) — explore the codebase and produce a clear explanation
2. **Critique** — explain first, then launch independent critic threads to identify architectural issues

## Child threads

In T3 Code every child (explainer, explorer, critic) is a read-only thread the user can open, read and type into. Never start a hidden subagent (Claude Code's `Agent` or `Task` tool, a Codex `spawn_agent`) or a headless CLI run. Invoking this skill is the user's ask for these threads.

This skill is built for T3 Code. Elsewhere (plain Claude Code, or Codex outside T3) there is no fan-out by design: the session does every role itself, so the complex path's reads land in its own context and a critique is not independent. Say so to the user when that happens.

- **Launch** each child with `t3_thread_launch`: `interactionMode: "plan"`, `runtimeMode: "approval-required"`, `notifyOnCompletion: true`, a title that starts `how:`, the model in `modelSelection` (`instanceId`, `model`, and effort in `options`), and the exact prompt you built as `message`, nothing else. Launch parallel children in one message.
- **Wait** with `t3_thread_wait` (45 s a call), on each unfinished child of the batch in turn. Ten waits in all, about 7 minutes, is the bound for one batch (the children launched together). Children still working after that: end your turn; each completion notice wakes you. Read the finished children's results and keep waiting on the rest. Go on to the next step only when every child in the batch has a result or was handled as paused or stuck (below), never on partial results.
- **Read** the result with `t3_thread_read`. In plan mode a child may deliver it as a proposed plan, a final message, or both: the latest of either is the result.
- **A paused or stuck child:** never approve its requests, plan approvals included. Read what it has (`t3_thread_read`, `messages`, then `activity`). If nothing usable is there, name the thread to the user and do that role yourself.
- **No thread tool:** T3 tools can load late, so look for `t3_thread_launch` once before deciding there is none. With none, do every role yourself, in order: explore along Step 2a's bullets, write the Output Format sections, and in critique mode make one pass of `references/critique-rubric.md` and say the critique was not independent. Never fall back to a hidden subagent. There are no links to report.

Every child is read-only: its prompt says to read and search, never to edit, write or run anything that changes state. Plan mode and approval-required back that up.

Pick each role's model by tier:

| Role | Tier | Claude |
|------|------|--------|
| Explainer (direct or synthesizer) | strong | Opus, medium effort |
| Explorer (complex path only) | fast | Sonnet, low effort |
| Critic | strongest available | Fable where offered, else Opus |

On a T3 provider other than Claude, map each tier to its nearest equivalent.

Report each child's link next to its result, so the user can open it. Leave the threads unsettled; the user may want to read them.

## Explain Mode

### Step 1 — Understand the Question and Assess Complexity

Parse what the user is asking about. They might say:

- "How does message virtualization work?" — a subsystem
- "How do we handle billing for on-demand usage?" — a feature flow
- "How is the auth service structured?" — an architectural overview
- "Walk me through what happens when a user sends a message" — a runtime trace

Identify the scope. If it's ambiguous, make your best guess and state your interpretation before exploring. Don't ask — explore and let the user redirect if you're off.

**Assess complexity to decide the approach:**

- **Simple** (a single module, a small utility, a narrow question like "how does function X work"): Skip explorer agents entirely. The explainer agent explores and explains in a single pass. Go directly to Step 2b.
- **Complex** (a subsystem spanning multiple files/services, a cross-cutting feature, a full architectural overview): Launch parallel explorer threads first, then hand off to the explainer. Go to Step 2a.

When in doubt, lean toward the simple path: one child thread. Launch explorers only if the explainer reports that it hit a wall.

### Step 2a — Explore (complex questions only)

Decompose the question into 2-4 parallel exploration angles. Each angle should cover a distinct slice of the subsystem so the explorers aren't duplicating work. For example, if the question is "how does message virtualization work?", you might split into:

- Explorer 1: the data model and state management
- Explorer 2: the rendering pipeline and DOM interaction
- Explorer 3: the scroll/measurement infrastructure

The right decomposition depends on the question — use your judgment. For narrow questions, 2 explorers is fine. For broad subsystems, use up to 4.

Launch all explorers at once, one thread each, with the Explorer settings from Child threads. Each explorer thread is a separate child the user can open.

Each explorer gets the same base prompt from `references/explorer-prompt.md`, plus a specific exploration angle telling it which slice to focus on. Each explorer should:
- Start broad: Glob for relevant directories, Grep for key types/interfaces/class names
- Follow the thread: once you find an entry point, trace the call chain — callers, callees, data flow, type definitions
- Read the actual code, don't guess from file names
- Stop when you can describe the full path from input to output (or from trigger to effect) without hand-waving any step
- Note things that are surprising, non-obvious, or that a newcomer would get wrong

Each explorer returns structured findings: the components it found, the flow it traced, the files it read, and anything non-obvious. Overlap between explorers is fine — the explainer will reconcile.

Then proceed to Step 3.

### Step 2b — Direct Explain (simple questions)

Launch a single child thread, with the Explainer settings from Child threads, that explores and explains in one pass.

This agent does its own exploration (Glob, Grep, Read) and writes the explanation directly. Build its prompt from `references/explainer-prompt.md`, read-only line included, for the communication style and output format — the agent follows the same structure, it just doesn't have explorer findings as input, so leave out the template's findings section and its synthesis framing.

Proceed to Step 4.

### Step 3 — Synthesize (complex questions only)

Once all explorer threads have returned, launch a single child thread, with the Explainer settings from Child threads, to synthesize their findings into one coherent explanation.

The explainer gets all explorers' findings and writes the human-facing explanation (see output format below). Read `references/explainer-prompt.md` for the full prompt template. The explainer reconciles overlapping findings, resolves contradictions, and weaves the separate slices into a unified picture.

### Step 4 — Present

Read the explainer thread's result (see Read, under Child threads) and present it to the user with the thread's link. You may lightly edit for clarity or add context from the conversation, but don't substantially rewrite — the explainer agent's communication is the product.

### Output Format

The explanation should follow this structure, but adapt it to what makes sense for the question. Not every section is needed for every question.

**Overview** — 1-2 paragraphs. What is this thing, what does it do, why does it exist. Someone should be able to read this and decide whether they need to keep reading.

**Key Concepts** — The important types, services, or abstractions. Brief definition of each, not exhaustive — just the ones needed to understand the rest.

**How It Works** — The core of the explanation. Walk through the flow: what triggers it, what happens step by step, where does data go, what are the decision points. Use prose, not pseudocode. Reference specific files and functions so the reader can go look, but don't dump code blocks unless a specific snippet is genuinely necessary to understand the point.

**Where Things Live** — A brief map of the relevant files/directories. Not every file — just the ones someone would need to find to start working in this area.

**Gotchas** — Things that are non-obvious, surprising, or that would trip someone up. Historical context that explains why something looks weird. Known sharp edges.

## Critique Mode

Triggered when the user asks for architectural issues, problems, or improvements — not just understanding.

### Step 1 — Explain First

Run the full explain flow above (Steps 1-4). You need to understand the architecture before you can critique it.

### Step 2 — Launch Critics

After the explanation is complete, launch three architectural critics (A, B, C) with the Critic settings from Child threads. Launch all at once, one thread each, so their findings stay independent. Raise their reasoning effort when the architecture warrants deeper analysis.

Read `references/critic-prompt.md` for the prompt template. Each critic gets:
1. The explanation from Step 1 (so they don't waste time re-exploring)
2. The relevant file paths (so they can read the actual code)
3. The architectural critique rubric from `references/critique-rubric.md`

### Step 3 — Lead Judgment

You're a pragmatic lead, not an aggregator.

Categorize findings:
- **Act on** — Architectural problems worth fixing now
- **Consider** — Real concerns, but the cost/benefit is unclear
- **Noted** — Valid observations, low priority
- **Dismissed** — Wrong, missing context, or style preference

Present the explanation first (from Step 1), then the critique verdict below it. The explanation should stand on its own — someone who just wants to understand the system shouldn't have to wade through critique.

Credit: Lauren Tan (poteto), from [poteto/how](https://github.com/poteto/how) (MIT).
