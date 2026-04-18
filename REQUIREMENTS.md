# AI Agent Visualizer — Requirements Document

## 1. Purpose

A single-page interactive web experience that teaches general audiences how AI agents
work through one unified animated diagram that progresses through multiple stages.
The page should be approachable to someone with no prior AI knowledge while remaining
informative enough for practitioners to learn something new or consolidate their mental
model.

---

## 2. Audience

| Persona | Description | Design implication |
|---|---|---|
| **Newcomer** | No AI background; first exposure to agents | Plain-language labels, tooltips defining jargon, progressive disclosure |
| **Curious learner** | Has used ChatGPT but doesn't know the internals | "Why does this step exist?" callout text |
| **Practitioner** | Developer or researcher | Technical detail available on demand, correct terminology |

All three follow the same diagram — depth increases through optional expansion rather
than separate views.

---

## 3. The Unified Diagram

There is a single persistent diagram canvas. As the animation progresses through
stages, nodes and connections are added, highlighted, transformed, or grouped — the
diagram grows in complexity from left to right (or top to bottom) to mirror the
conceptual journey from "simple chat" to "full agent system".

Each stage builds on the previous one; nothing is removed when moving forward, so by
the end the user can see the entire system at once.

### Stage 1 — Basic LLM Request/Response
**Concept introduced:** The model itself, and the basic input/output loop.

Nodes present: User → LLM → User (response)

Animation steps:
1. User node appears; a message payload animates toward the LLM
2. LLM node pulses (thinking)
3. Response animates back to the User

**Diagram state at end of stage:** Three nodes, two arrows. Simple and sparse.

---

### Stage 2 — Tool-Calling (Function Calling)
**Concept introduced:** The model can reach outside itself to use tools.

New nodes added: Tool nodes (e.g., Web Search, Calculator, Code Executor)

Animation steps:
1. A new query arrives that the LLM cannot answer from memory alone
2. LLM emits a tool-call request (structured payload badge animates outward)
3. A Tool node activates and executes
4. Result animates back to the LLM
5. LLM uses the result to compose its final response
6. Response delivered to User

At least two tool types are shown via branching alternate paths or a secondary sub-step
(e.g., the LLM choosing Search vs. Calculator depending on the query).

**Diagram state at end of stage:** Previous nodes remain; Tool nodes and their
bidirectional arrows are now visible and labelled.

---

### Stage 3 — The ReAct Loop (Reason + Act)
**Concept introduced:** Iterative reasoning — the agent loops until it has enough
information.

New element added: A visible loop arrow from Observation back to Thought, and a
loop counter badge.

Animation steps:
1. LLM enters a "Thought" state (internal reasoning shown as a callout bubble)
2. LLM issues an Action (tool call)
3. Observation returns and is appended to context (context window indicator grows)
4. Loop arrow activates; counter increments ("Iteration 1 of 3")
5. Steps 1–4 repeat for a second iteration with a different tool
6. Stopping condition met → Final Answer emitted to User

**Diagram state at end of stage:** The loop cycle is visually distinct — curved
return arrow, iteration counter, and Thought/Action/Observation labels are now
permanent labeled regions on the LLM node.

---

### Stage 4 — Memory & Context
**Concept introduced:** What the model can "remember" and the limits of that memory.

New nodes added: Context Window (bounded rectangle) and Memory Store (vector DB circle)

Sub-state A — In-context window:
1. Prior conversation turns are shown queuing inside the Context Window
2. As new turns arrive, the oldest scroll off the edge (visual overflow/fade)
3. The window boundary is highlighted to reinforce the limit

Sub-state B — Retrieval-Augmented Memory:
1. A query is sent to the Memory Store
2. Relevant chunks animate back and are injected into the Context Window
3. The LLM now processes the enriched context

**Diagram state at end of stage:** Context Window and Memory Store nodes are now
permanently part of the diagram, connected to the LLM with labeled arrows.

---

### Stage 5 — Multi-Agent Orchestration
**Concept introduced:** Multiple specialized agents collaborating under a coordinator.

New nodes added: Orchestrator, Subagent A (Researcher), Subagent B (Coder),
Subagent C (Critic)

Animation steps:
1. A high-level goal arrives at the Orchestrator node (distinct styling from plain LLM)
2. Orchestrator decomposes the goal and routes subtasks (three arrows fan out)
3. Subagents work concurrently (parallel animation paths active simultaneously)
4. Each Subagent may invoke tools from Stage 2 (existing tool nodes light up)
5. Results animate back to the Orchestrator
6. Orchestrator synthesizes and sends final output to User

Message-passing arrows carry small labeled payload badges ("search results",
"generated code", "review feedback") so the user can follow what each agent contributes.

**Diagram state at end of stage:** The canvas is now a full multi-node system.
The Orchestrator sits centrally; subagents, tools, memory, and the user are all
interconnected and labeled.

---

### Stage 6 — Agent Failure & Recovery
**Concept introduced:** Agents can fail; good systems detect and recover gracefully.

New elements added: Error state styling on existing nodes, a Retry path, an
Escalate/Human-in-the-loop node

Animation steps:
1. A tool call fails (the tool node flashes red, an error badge appears)
2. The agent detects the failure (LLM node shows a self-check pulse)
3. Decision diamond appears: **Retry** or **Escalate**
4. Retry path: arrow returns to the tool node with a modified payload; success
5. Escalate path (alternate sub-state): message routes to a Human node or Fallback Agent
6. System recovers; normal flow resumes; error styling clears

**Diagram state at end of stage:** The completed full-system diagram is now visible
with all nodes, all connections, and all concepts labelled. This final view doubles
as a reference map of the whole system.

---

## 4. Animation & Interaction

### 4.1 Autoplay
- The diagram autoplays on page load (or when the canvas scrolls into view on
  mobile).
- Animation proceeds step by step with a dwell time of ~1.5–2 s per step; simple
  transitions (single arrow) are faster (~0.8 s).
- A brief introductory pause (~0.5 s) precedes the first step.
- When the final stage completes, playback stops and the full diagram remains visible.

### 4.2 Playback Controls
A single persistent control bar beneath the diagram:

| Control | Behavior |
|---|---|
| Play / Pause | Toggle autoplay |
| Step Back | Jump to previous animation step (not just previous stage) |
| Step Forward | Jump to next animation step |
| Timeline Scrubber | Drag to any step across all stages; diagram snaps to that state |
| Replay | Reset to step 0 and restart |
| Speed selector | Slow / Normal / Fast presets |

The timeline scrubber spans the full animation. It is segmented into 6 named regions
(one per stage) with a label above each region boundary so the user can see which stage
they are in. Dragging into a different stage fast-forwards or rewinds the diagram
accordingly, adding or removing nodes as needed.

### 4.3 Stage Navigation
- A stage indicator (e.g., "Stage 3 of 6 — The ReAct Loop") updates as the animation
  plays.
- Clicking a stage label on the scrubber jumps directly to the first step of that stage.

### 4.4 Hover & Click Interactions
- Hovering any node or arrow shows a tooltip containing:
  - A plain-English description (e.g., "This is the AI model — it reads your message
    and decides what to do next")
  - An optional technical note (collapsed by default, toggled on click within the
    tooltip)
- Clicking a node while paused opens a side panel with:
  - A longer explanation of the node's role
  - Its relevance to the current stage
  - A "Go deeper" section with technical vocabulary and optional links (for
    practitioners)

### 4.5 State Consistency
- Every step is a discrete, fully defined visual snapshot.
- Scrubbing or stepping never leaves the diagram in a partial or broken visual state.
- Transitions interpolate smoothly between snapshots (fade, slide, draw-on for new
  arrows).
- Nodes introduced in earlier stages remain visible and appropriately styled in later
  stages — they are never removed, only de-emphasized or highlighted as relevant.

---

## 5. Visual Design

### 5.1 Node Shape Language
| Shape | Meaning |
|---|---|
| Rounded rectangle | LLM / AI model |
| Hexagon | External tool or API |
| Circle | Data store (memory, vector DB) |
| Diamond | Decision point |
| Pill / badge | Message or payload in transit |
| Double-bordered rounded rect | Orchestrator |
| Person icon / silhouette | User or Human-in-the-loop |

### 5.2 Color Semantics
| Color | Meaning |
|---|---|
| Indigo | LLM / model nodes |
| Amber | Tool / external API nodes |
| Teal | Memory / data store nodes |
| Green | Success / final answer state |
| Red | Error / failure state |
| Gray | Inactive / not-yet-introduced nodes |

New nodes enter the diagram in a "dormant" gray style and activate (gain their
semantic color) when their stage begins. This reinforces the progressive build.

Dark mode and light mode are both supported.

### 5.3 Arrows & Data in Flight
- Arrows are directed and labeled with the type of data they carry.
- Animated moving dots or dashed-stroke draw-ons show data actively traveling
  between nodes.
- Parallel paths (Stage 5) animate concurrently with distinct dot colors per subagent.

### 5.4 Typography
- Diagram node labels: min 13 px, bold, high contrast against node fill.
- Arrow labels: min 11 px, italic.
- Stage title overlay: large (24–32 px) displayed briefly at stage transitions.
- Companion narration panel beside or below the canvas updates with each stage,
  written for a newcomer audience.

### 5.5 Layout
- The diagram canvas is full-width and tall enough to hold the complete final-stage
  graph without overlap.
- The canvas is zoomable and pannable (pinch/scroll to zoom; drag to pan) for when
  the later stages get dense.
- A "fit to view" button resets the viewport to show the entire diagram.
- On mobile (< 768 px): canvas defaults to fit-to-view per stage, panning enabled;
  controls remain accessible in a bottom bar.

---

## 6. Content / Copy

### 6.1 Page Structure
1. **Hero section** — brief intro explaining what an AI agent is in one or two
   plain-English sentences, before the diagram loads
2. **Diagram canvas** — full-width, persistent
3. **Control bar** — scrubber, play/pause, step, speed
4. **Stage description panel** — updates with each stage; contains:
   - Stage title and one-liner
   - 2–4 sentence narration of what's happening right now
   - "Go deeper" expandable section (technical terms, practitioner detail)
5. **Full-system summary** — shown after Stage 6 completes; a labeled static version
   of the final diagram with a short glossary of every node type

### 6.2 Tone
- Narration written at approximately a 10th-grade reading level.
- Avoid jargon in main copy; define it in tooltips and "Go deeper" sections.
- Short sentences. Active voice.

---

## 7. Accessibility

- All animations respect `prefers-reduced-motion`: substitute instant state transitions
  for motion.
- Keyboard navigation: Tab between controls, Space to play/pause, Left/Right arrows to
  step, number keys 1–6 to jump to a stage.
- ARIA live regions announce stage changes to screen readers.
- ARIA labels on all interactive nodes and controls.
- Color is never the sole indicator of meaning — shapes and labels carry semantic load.
- Minimum contrast: 4.5:1 for body text, 3:1 for diagram labels.

---

## 8. Performance

- No live API calls; all animation data is static and bundled.
- Page interactive within 3 s on a mid-tier mobile connection.
- Animation pauses when the canvas is outside the viewport; resumes on re-entry.
- The complete final-stage diagram should render without layout jank on a 1280 px
  desktop viewport.

---

## 9. Out of Scope (for now)

- Deployment / hosting configuration
- Live model integration
- User accounts or saved state
- Localization / i18n
- Embedding / iframe API

---

## 10. Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | Is there a brand palette or design system to align to? | Design | Open |
| 2 | What is the primary URL / domain? | Infra | Deferred |
| 3 | Should "Go deeper" sections link to external resources, or keep all content on-page? | Content | Open |
| 4 | Should the full-system summary at the end be a downloadable reference card (PNG/PDF)? | Product | Open |
| 5 | Is a "quiz / check your understanding" feature desired for a future iteration? | Product | Open |
