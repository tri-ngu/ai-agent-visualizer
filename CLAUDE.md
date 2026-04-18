# AI Agent Visualizer — Project Brief

## What this is

A single-page interactive web experience that teaches general audiences how AI agents
work through one unified animated diagram that grows in complexity across 6 stages.
No live API calls. No build tools. Single self-contained HTML file.

## Audience

Three personas, same diagram — depth increases through "Go deeper" sections:
- **Newcomer** — no AI background; plain-language labels and tooltips
- **Curious learner** — has used ChatGPT but doesn't know the internals
- **Practitioner** — developer or researcher; technical detail on demand

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire application — SVG diagram, CSS, JS, all in one file |
| `REQUIREMENTS.md` | Full product requirements document |

## The diagram

One persistent SVG canvas (`viewBox="0 0 880 480"`). Nodes are pre-positioned and
hidden; they fade in as stages progress. Nothing is ever removed — later stages
build on earlier ones. By Stage 6 the full system is visible as a reference map.

### 6 stages, 23 steps total

| Stage | Steps | Concept | Key nodes added |
|---|---|---|---|
| 1 | 0–2  | Basic LLM Request | User, LLM |
| 2 | 3–6  | Tool Calling | Web Search (hex), Code Runner (hex) |
| 3 | 7–11 | ReAct Loop | Loop arrow, iteration counter badge |
| 4 | 12–14 | Memory & Context | Memory Store (circle) |
| 5 | 15–18 | Multi-Agent Orchestration | Researcher, Coder, Critic agents; LLM relabelled "Orchestrator" |
| 6 | 19–22 | Failure & Recovery | Error badge, Decision diamond, Human node |

### Node shape language

| Shape | Meaning | Color |
|---|---|---|
| Rounded rect (large) | LLM / Orchestrator | Indigo `#6366f1` |
| Rounded rect (small) | Subagent | Indigo `#6366f1` |
| Hexagon | External tool / API | Amber `#f59e0b` |
| Circle | Memory / data store | Teal `#14b8a6` |
| Diamond | Decision point | Red `#ef4444` |
| Circle (person) | User / Human-in-loop | Slate `#475569` |
| Small red circle | Error badge | Red `#ef4444` |

### SVG node positions (centers)

| Node ID | Position |
|---|---|
| `n-user` | rect (30,228) 86×44 |
| `n-llm` | rect (172,215) 162×70 |
| `n-search` | hex center (460,165) |
| `n-code` | hex center (460,335) |
| `n-mem` | circle center (253,90) r=40 |
| `n-agentA` | rect (573,143) 160×44 |
| `n-agentB` | rect (573,228) 160×44 |
| `n-agentC` | rect (573,313) 160×44 |
| `n-err` | circle (483,141) r=11 |
| `n-dec` | diamond center (460,430) |
| `n-human` | circle center (610,430) r=30 |

## Interaction model

- **Autoplay** — starts on load, steps through all 23 steps at configurable speed
- **Play/Pause** — button or `Space`
- **Step back/forward** — buttons or `←`/`→`
- **Scrubber** — drag to any of the 23 steps; stage labels are clickable jump points
- **Speed** — Slow (2400ms) / Normal (1600ms) / Fast (800ms)
- **Number keys 1–6** — jump to the start of any stage
- **Dot animation** — a colored circle travels along the active arrow path via `getPointAtLength` + `requestAnimationFrame`
- **Glow pulse** — CSS `drop-shadow` animation on active nodes
- **Info panel** — updates each step: stage badge, title, step counter, description, "Go deeper" section

## Key JS data structures

```js
// Each step definition
{
  stage: 0,          // 0-indexed stage number
  show: ['n-user'],  // IDs to add to cumulative visible set
  glow: ['n-llm'],   // IDs to pulse-glow this step
  dot: 'p-ul',       // SVG path ID for dot animation (null = no dot)
  reactIter: 1,      // Optional: sets the ReAct iteration counter
  title: '...',      // Info panel title
  badge: 'Stage 1 of 6',
  desc: '...',       // Plain-English description
  deeper: '...',     // Technical detail for practitioners
}

// Stage start indices (for keyboard shortcuts + marker clicks)
const STAGE_STARTS = [0, 3, 7, 12, 15, 19];
```

Show/hide is **cumulative** — `applyStep(idx)` walks all steps 0..idx and unions
their `show` arrays. This means scrubbing backward correctly removes nodes that
hadn't been introduced yet.

## Design decisions

- **Single HTML file** — no build step, no dependencies, opens directly in browser
- **SVG for diagram** — crisp at any resolution, easy to animate with CSS/JS
- **Dark theme** — background `#080b12`, text `#e2e8f0`
- **No tooltips in prototype** — info panel handles all explanation for now
- **No zoom/pan in prototype** — deferred to full implementation
- **`prefers-reduced-motion`** — CSS disables transitions and glow animations

## What's next (full implementation)

- Hover tooltips on nodes/arrows (plain-English + technical toggle)
- Click-to-expand sidebar with deeper node detail
- Zoom + pan on the canvas
- Zoomable "fit to view" button
- Mobile layout (bottom control bar, pan-only)
- Full-system summary view after Stage 6 completes
- Possible: additional tool types shown in Stage 2
