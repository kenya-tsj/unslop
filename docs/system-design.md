# unslop — System Design (sample)

A short system design write-up of this repository: what the system is, its parts, how data flows through them, and the trade-offs behind them. It is a sample that shows how to describe a small, prompt-driven tool the same way you would describe a service.

---

## 1. Problem and goals

**Problem.** AI-generated ("vibecoded") interfaces share the same tells: purple gradients, glows, emoji labels, shouty copy, spacing that drifts. Fixing them by hand is a design review done one screen at a time.

**Goal.** Give a coding agent (Claude Code, Codex, Antigravity) a repeatable process that audits a screen, agrees on a direction with the user, and rewrites the screen in its own stack. Optionally it records a short "before → after" video.

| Functional requirements | Non-functional requirements |
| --- | --- |
| Audit a screen and list every slop sign with its location | Works in any stack (React, Vue, Svelte, Tailwind, plain HTML) |
| Propose a direction and **wait for approval** before editing | No server, no account, no runtime dependency for the core flow |
| Apply nine ordered passes (spacing → motion) | Optional tools (Playwright, ffmpeg) fail with one clear install hint |
| Work from code, a live URL, or a screenshot | Local file serving is safe against path traversal |
| Render a ≤10 s story video on request | Portable across agent hosts via one `SKILL.md` |

Out of scope: hosting, user accounts, storing designs, changing what the product does.

---

## 2. High-level architecture

The "system" runs entirely inside the user's agent session. The agent is the compute; the repo supplies the **instructions** (Markdown), the **knowledge base** (references), and two **CLI tools** (Node scripts).

```mermaid
flowchart LR
    U[User] -->|"/unslop this dashboard"| A[Coding agent<br/>Claude Code · Codex · Antigravity]

    subgraph Repo["unslop repo (distributed as a plugin / skill)"]
        direction TB
        M[".claude-plugin/<br/>marketplace.json · plugin.json"]
        S["skills/unslop/SKILL.md<br/>(orchestration: run steps, passes, checklist)"]
        R["references/*.md<br/>signs · tokens · visuals · effects · rtl · cjk"]
        X["scripts/<br/>snapshot.mjs · story.mjs · story-path.mjs"]
        O["agents/openai.yaml<br/>(Codex display metadata)"]
    end

    M -. install .-> A
    O -. install .-> A
    A -->|loads| S
    S -->|reads on demand| R
    A -->|runs| X

    X -->|Playwright / Chromium| W[(Live site or<br/>local HTML)]
    X -->|ffmpeg| V[[story.mp4]]
    A -->|edits| P[(User's project files)]
    A -. optional, asks first .-> I[Image service via MCP<br/>fal · Replicate · OpenAI · Higgsfield]
```

### Components

| Component | Role | Analogy in a classic service |
| --- | --- | --- |
| `.claude-plugin/*.json` | Package and marketplace manifest | Deployment descriptor |
| `skills/unslop/SKILL.md` | The process: when to trigger, run steps, passes, rules, checklist | Controller / orchestrator |
| `references/*.md` | Detailed rules loaded only when a step needs them | Config + knowledge store, lazily loaded |
| `scripts/snapshot.mjs` | Freeze a live page into one self-contained HTML + screenshot | Ingestion adapter |
| `scripts/story.mjs` | Turn a step-annotated HTML file into a video | Rendering worker |
| `scripts/story-path.mjs` | Safe URL decoding and file resolution for the story server | Security layer |
| `test/*.test.mjs` | `node:test` checks for the scripts | Test suite |
| `examples/*.html` | Deliberately sloppy screens to try it on | Fixtures |

---

## 3. Main flow (request lifecycle)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent
    participant Skill as SKILL.md + references
    participant Snap as snapshot.mjs
    participant Code as Project files

    User->>Agent: /unslop <screen | URL | screenshot>
    Agent->>Skill: load process
    alt only a URL
        Agent->>Snap: node snapshot.mjs <url> unslop/original.html
        Snap-->>Agent: original.html + original.live.png
    else only a screenshot
        Agent->>Code: rebuild as one static HTML
    end
    Agent->>Skill: read references/signs.md
    Agent-->>User: Audit + Direction (5 lines)
    User->>Agent: approve / steer
    loop 9 passes, each across the whole screen
        Agent->>Skill: read references/tokens.md values
        Agent->>Code: spacing → color → icons → copy → type → layout → details → visuals → motion
    end
    Agent->>Agent: checklist + re-render (≤ 3 renders)
    Agent-->>User: Report (direction, changes per pass, image prompts)
```

Key design decisions in the flow:

1. **Human gate before writes.** The direction is the most expensive thing to change later, so the agent stops after the audit and waits.
2. **Severity routing.** Heavy slop → full redesign; light slop → polish only; no slop → say so and suggest at most three tweaks.
3. **Ordered passes.** Spacing first (rhythm changes how everything else reads), copy before type (headline length decides its size), visuals and motion last.
4. **Bounded cost.** At most three render checks per run; a long image generation runs in parallel with the first passes.

---

## 4. Tool design

### 4.1 `snapshot.mjs` — ingestion

```
node snapshot.mjs <url|file> <out.html> [label] [--dark|--light] [--width 1440] [--height 810]
```

```mermaid
flowchart LR
    A[Validate args<br/>file on disk or URL with scheme] --> B[Launch Chromium<br/>viewport + color scheme]
    B --> C[Scroll page<br/>trigger lazy content]
    C --> D[Inline styles, images,<br/>fonts as data URIs]
    D --> E[Write out.html]
    D --> F[Screenshot → out.live.png]
```

- Input validation turns Playwright's vague protocol errors into a clear message.
- Playwright is resolved from the user's project (`playwright` or `playwright-core`), so the repo itself ships no dependencies.
- Output is a single file, so the agent can edit it and diff it like any source file.

### 4.2 `story.mjs` — rendering

```
node story.mjs <story.html> <out.mp4> [--wide]   |   node story.mjs <story.html> --play
```

The story file is a small **declarative contract** written into the HTML:

| Contract | Meaning |
| --- | --- |
| `<meta name="unslop-steps" content="Spacing, Color, …">` | Ordered steps (3–5) |
| `<meta name="unslop-frame" content="x y width">` | Camera crop in page pixels |
| `.s1`, `.s2`, … CSS classes | Cumulative per-step overrides; values change, structure does not, so the browser tweens them |
| `.swap[data-at]`, `[data-in]`, `[data-out]` | Text roll, fade in, collapse |
| `[data-gap]`, `[data-radius]`, `[data-slop]` | Redline annotations |

```mermaid
flowchart LR
    H[story.html] --> P[Parse + validate meta<br/>lint: 9999px pills, 100vh]
    P --> S[Local HTTP server<br/>story-path.mjs guards paths]
    S --> B[Chromium loads page in iframe<br/>1080² or 1920×1080]
    B --> F[Step through .s1…sN<br/>capture frames]
    F --> E[ffmpeg encode → mp4]
    B -.->|--play| L[Loop in a window]
```

### 4.3 `story-path.mjs` — security boundary

The story server serves files from the story's folder only. `resolveStoryFile` resolves both root and target with `realpath`, then rejects:

- sibling folders with a shared prefix (`/a/site` vs `/a/site-private`),
- symlinks that point outside the root,
- directories (including the root itself).

`decodeStoryPath` returns `null` instead of throwing on bad escapes such as `50%off.png`, so one bad request cannot crash a render.

---

## 5. Data model

There is no database. State lives in plain files the user can read:

| Artifact | Producer | Consumer |
| --- | --- | --- |
| `unslop/original.html`, `original.live.png` | snapshot.mjs | Agent (audit, comparison) |
| Edited project files | Agent | User / their stack |
| `unslop-story/story.html` | Agent | story.mjs |
| `unslop-story.mp4` | story.mjs + ffmpeg | User (to post) |

`.gitignore` excludes run outputs (`runs/`, `.story-frames/`, generated examples).

---

## 6. Trade-offs

| Decision | Why | Cost |
| --- | --- | --- |
| Instructions in Markdown, not code | Portable across agent hosts; easy to review and change | Behavior depends on how well the model follows the text |
| Lazy-loaded references | Keeps the always-loaded context small | The agent must remember to open the right file |
| Optional heavy tools (Playwright, ffmpeg) | Core flow needs nothing installed | Snapshot and video fail until installed (with a one-line fix) |
| CSS-only steps in the story | Browser tweens every value, so it morphs instead of cutting | Gradients and text changes need workarounds (layers, swaps) |
| Approval gate after the direction | Avoids redoing all passes | One extra round-trip with the user |

---

## 7. Testing and quality

- `node --test test/*.test.mjs` runs unit tests for the scripts: argument validation, meta parsing in `story.mjs`, and path safety in `story-path.mjs`.
- Tests that need a browser pass either way: they only assert that the script got past validation.
- The skill has a built-in **checklist** (end of `SKILL.md`) that acts as an acceptance test for every run, ending with the template check: "Would this screen still fit if you swapped in another product's name?"

---

## 8. How it could grow

- **More hosts:** add another metadata file next to `agents/openai.yaml`; `SKILL.md` stays the same.
- **More languages:** add a reference file like `rtl.md` / `cjk.md` and one line in the audit step.
- **CI:** run `node --test` on pull requests; add a Playwright job to render the examples and compare screenshots.
- **Batch mode:** run the audit over every route in an app and produce one report before any edits.
