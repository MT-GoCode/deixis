# deixis — Agentic Visual-Auditory AI Tutor (macOS, Swift)

## Context

The user is building **deixis**: a macOS app that *actually tutors* — it speaks like an in-person tutor while **pointing** ("deixis" = pointing-by-reference) at on-screen code/math/diagrams, instead of dumping walls of explanation. It must drive a real reasoning agent (Claude Opus 4.8) to (1) plan a lesson from arbitrary uploaded materials, then (2) teach it turn-by-turn, narrating with synchronized highlights, handling interruptions, and adapting the plan live.

The original spec hand-authored a fragile DSL (periods-before-braces hierarchy, naked inline bracket tokens mixing prose + structured data) and had the agent write the same JSON state files the UI reads — a read-mid-write race with two writers. The user explicitly invited a redesign of the DSL/prompts for **robustness, extensibility, and accuracy**, and mandated: **the app is the sole writer** (agent emits edit-*intents* in its stream; app applies them atomically). Deixis must extend to future media types (Mermaid, SVG, images) **without** the model regenerating media or the grammar changing. Voice must run on **Pipecat** (interrupts, text-transform-before-speech, Cartesia TTS). Prompts must live as readable `.txt` files.

This plan is greenfield in `/Users/minh/code/deixis`. (`agentic-teacher-v3/4/5` are unrelated — a separate Claude Code prompt harness, **not** prior iterations.)

## Verified environment facts (drive the design)

- **Toolchain:** Swift 6.3.2, Xcode 26.5, macOS 26 (arm64). Build/test via the `xcodebuild` MCP (`build_macos`, `test_macos`).
- **`claude` CLI** = real binary at `/Users/minh/.local/bin/claude` (v2.1.181; the shell `claude` is a tmux launcher function — the GUI app must call the **absolute path**). Confirmed flags by reading its `--help`:
  - `--model 'claude-opus-4-8[1m]'`, `--effort xhigh|low`
  - `--system-prompt-file <path>` (full replace) / `--append-system-prompt-file <path>` → **prompts as `.txt` files, exactly as required**
  - `--output-format stream-json --verbose --include-partial-messages` (token-level `text_delta` streaming + `tool_use` + `system/init{session_id}` + final result)
  - `--input-format stream-json` (persistent multi-turn over stdin), `--session-id <uuid>`, `--resume <uuid>` (restart recovery)
  - `--permission-mode dontAsk|bypassPermissions|...`, `--allowedTools/--disallowedTools/--tools`, `--add-dir`, `--json-schema`
- **Auth:** a **non-sandboxed** app inherits the user's Keychain login automatically — nothing for the user to do. (App must therefore NOT enable App Sandbox.) `Process` does not load the shell; set absolute binary path, `currentDirectoryPath`, and a sane `PATH`.
- **Pipecat:** a TTS-only Cartesia pipeline → local speaker out, stdin/stdout JSON control, on-command interruption, word-progress events is supported. Minimal deps `pipecat-ai[cartesia,local]` + `brew install portaudio`. **Pipecat requires Python ≥3.11** → the voice venv is a deliberate exception to the machine `py310` default (allowed per global conventions). Exact Pipecat class/field names shifted across versions → pin against the installed version at execution time, don't trust memory.

## Inputs / secrets

- **Cartesia API key** = provided → stored only in `Voice/.env` (`CARTESIA_API_KEY=…`), gitignored, never committed or printed. Default to a clear English `voice_id` unless one is given.
- **Live-test materials** (real, hard): `/Users/minh/Documents/SPRING2026/CS133/Lect08_MPI_scalability_marked.pdf` (each slide → a PNG image via PDFKit) and a codebase walkthrough from `~/imbue` (CodeSnippetWithFiletreeContext atoms following control flow).

---

## Architecture (three processes, one orchestrator)

```
┌─────────────────────────── deixis.app (SwiftUI, non-sandboxed) ───────────────────────────┐
│  Orchestrator + SOLE WRITER of session.json / AtomList.json / MediaList.json / transcript  │
│                                                                                            │
│  HomeStore ─ SessionStore(@MainActor, single-writer apply) ─ Views(Sidebar/Media/Chat)     │
│        │                 ▲   applies EditIntents atomically (temp-write + rename)           │
│        │                 │                                                                  │
│   AgentClient ───────────┘                         VoiceClient ───────────────┐            │
└────────│───────────────────────────────────────────────│──────────────────────│───────────┘
         │ stream-json (stdin/stdout)                     │ JSON-lines           │ render/highlight
         ▼                                                ▼ (stdin/stdout)       ▼ (WKScriptMessage)
  ┌─────────────┐  PLANNER: --effort xhigh, full tools   ┌──────────────┐   ┌──────────────────┐
  │ claude CLI  │  TUTOR:   --effort low, READ-ONLY,     │ Pipecat      │   │ one WKWebView    │
  │ subprocess  │  persistent --input-format stream-json │ sidecar (py) │   │ KaTeX+CodeMirror │
  └─────────────┘  emits control+narration grammar       │ Cartesia TTS │   │ + deixis bridge  │
                                                          └──────────────┘   └──────────────────┘
```

**Turn flow (TEACH):** user turn → `AgentClient.sendTurn` → tutor streams **control tokens** (`moveTo`, edit-intents) then **narration** with inline deixis → Swift parser splits the two channels → `SessionStore` applies edit-intents atomically (sidebar/middle update instantly) and `moveTo` sets the green dot + renders that atom's media → narration (deixis stripped, phrases kept) is shown in chat **and** sent to Pipecat → Pipecat speaks via Cartesia, emits word-timing + `highlightCue` → Swift fires WebView `highlight([selector])` synced to the spoken phrase; on interrupt, records "interrupted after word W", flips the red button into a feedback box, and sends an `interruptedAfter` turn back to the tutor.

---

## Data model (Codable; nested-on-disk, flat-in-memory)

`Sessions/<folderName>/{session.json, MediaList.json, AtomList.json, transcript.jsonl, local_media/}`

- **`Session`** `{id(UUID==tutor --session-id), title, folderName(safe slug), subject, createdAt, updatedAt, plannerSessionId?, tutorSessionId?, status(draft|planning|planFailed|ready|teaching|completed), rootAtomIds, currentAtomId?, schemaVersion}`. Also persists the three new-session inputs (subject/materials, teaching instructions, knowledge context) + attached local file paths.
- **`Atom`** `{id, title, goals:[String], mediaIds:[String], childIds:[String], parentId?, state(pending|current|taught|understood)}`. **On disk** atoms are *nested* via a `sub:[…]` array (human-readable); `AtomTreeCodec` flattens to `[id:Atom]` on load and re-nests on save. Edits become O(1) dict mutations; the codec is the only place tree shape materializes → whole-tree atomic snapshots, no partial-tree races.
- **`MediaConf`** = the extensible centerpiece: `{id (IMMUTABLE), kind, …flat payload fields…}` with `MediaKind ∈ {text, latexLine, latexBlock, codeStandalone, codeWithTree, codeWithFile, image}` (future: `mermaid, svgDiagram`). **`image`** (now in-scope, proving extensibility) backs PDF lecture slides: each page is rendered to a PNG in `local_media/` via native **PDFKit** (`PDFSlicer.swift`, zero external deps) at session-create time for attached PDFs; payload `{path, caption?, naturalWidth, naturalHeight}`. **Manual `Codable`** keyed on `kind` so on-disk JSON is *flat per media* (no Swift-enum `payload` wrapper) and model-friendly. Unknown `kind` → decodes to an `Unknown` placeholder card (forward-compat) instead of failing the file. **Adding a media type = 1 `MediaKind` case + 1 coder branch + 1 `MediaPaneView` branch + 1 JS resolver** — nothing else.
- **`DeixisTarget` `{mediaId, selector(opaque String)}`**, **`DeixisPointer` `{targets:[DeixisTarget], phrase}`**. Swift never parses `selector`; it round-trips to JS.
- **`EditIntent`** (applied by app): `createMedia(MediaConf)`, `createAtoms(parentId?, atoms, insertAfter?)`, `expandAtom(atomId, children)`, `repointAtomMedia(atomId, mediaIds)`, `setAtomState(atomId, state)`. **No update/delete media** — media is immutable; re-pointing swaps the reference and keeps old media so replay/history still render.

Representative `MediaList.json` (flat, id-keyed) and nested `AtomList.json` (with `sub`/`media`) shapes are in the design notes; `media` = ordered `MediaConf.ID` refs rendered in the middle pane, `sub` = child subtree for the sidebar.

---

## Redesigned tutor grammar (replaces periods-DSL + brittle inline tokens)

**Two channels separated by transport, not by hoping brackets don't collide:**

1. **Control + edit-intents = fenced JSON blocks.** `‹‹CTRL {…one JSON object, "op"-discriminated…} CTRL››`. JSON is brace-balanced and can safely carry arbitrary code bodies / quotes / `[` — the original all-inline design's fatal flaw. Ops: `moveTo`, `narrationStart`, `narrationEnd`, `createMedia`, `createAtoms`, `expandAtom`, `repointAtomMedia`, `setAtomState`, `error`.
2. **Deixis = one closed inline token**, only inside narration: `⟦deixis <mediaId> "<selector>" | <phrase>⟧` (multi-target: repeat `<mediaId> "<selector>"` before the `|`). The `<phrase>` is the spoken/displayed words; the wrapper is stripped, the phrase kept, and `highlight()` fires synced to that phrase via Pipecat word-timing. Sentinels use rare guillemet glyphs (doubled to escape) so they never collide with backticks/braces the model emits; **exact sentinels are tunable in M2/M10 and taught by the prompt.**

**Swift `TutorStreamParser`** = a pure `(state, buffer, chunk) → (state, buffer, [TutorEvent])` state machine over `text_delta` chunks (which split at arbitrary byte boundaries). Guarantees: **tail-prefix holding** (never emit a partial sentinel), fenced JSON immune to false-triggering narration, malformed control JSON is *contained* (resync to fence, emit `.error`, never corrupt prose). This makes it fuzz-testable: feeding the same input at every split must yield an identical event sequence.

**Planner output:** uses `--output-format stream-json` for live tool-use progress (spinner + "downloading X"), and emits its **final lesson plan via `--json-schema`** (validated structured object → app writes `AtomList.json` + `MediaList.json`) or the same fenced-block intents; an `error` object drives the `[ERROR]` → red-box path. (Tutor uses the streaming two-channel grammar; planner uses validated structured output — robust where each matters.)

---

## Deixis selector abstraction (extensible)

A `selector` is an opaque, per-`kind` string resolved only by a JS resolver registered in a `RESOLVERS[kind]` dispatch table. **Bridge API is kind-agnostic:** `render(mediaJSON)`, `highlight([{mediaId,selector}])`, `clearHighlight()`, `onSelection(range)→Swift`. Selector formats:

| kind | selector | resolves to |
|---|---|---|
| code (all 3) | `L<line>C<col>-L<line>C<col>` (1-based) | CodeMirror 6 mark decoration |
| `latexLine` | `<char>-<char>` (0-based into `data`) | `\bbox[yellow]{…}` **source-splice** + re-render |
| `latexBlock` | `<line>:<charStart>-<charEnd>` | split on `\\`, splice `\bbox` into that row |
| `text` | `<char>-<char>` | `<span class=hl>` wrap |
| `image` (slides/figures) | normalized bbox `x0,y0,x1,y1` (0–1) | translucent overlay rectangle over the `<img>` (best-effort region pointing; tutor reads the slide multimodally to choose boxes) |
| *future* mermaid/svg | `node:A` / `#id` | SVG element outline (additive) |

**LaTeX nailed via source `line:char` ranges + `\bbox` splicing (NOT token indices).** Char offsets over the source the model itself emitted are exactly model-computable and version-stable; KaTeX token counts drift with macro expansion/version. The resolver validates the spliced slice is brace-balanced (widening to the nearest enclosing group if not) so it can never produce invalid LaTeX — "opaque to Swift, smart in JS." Adding Mermaid/SVG later = a new resolver file, no grammar/model change, no media regeneration.

---

## Single-writer atomic apply

`SessionStore` is `@MainActor ObservableObject` holding the **single in-memory truth** (`session`, `[id:Atom]`, `[id:MediaConf]`). On each `EditIntent`/`moveTo`: (1) mutate `@Published` state first → SwiftUI updates instantly; (2) bump `updatedAt`; (3) persist **whole-file snapshots** off-main on a serial queue via `SessionIO.writeAtomic` = write `*.tmp-<uuid>` → `fsync` → `FileManager.replaceItemAt` (atomic rename = commit; readers see old-or-new, never partial); (4) append an `editApplied` line to `transcript.jsonl` (the one file where appends are safe; loader tolerates a truncated trailing line). The **tutor subprocess is read-only-tooled** (`--allowedTools Read,Glob,Grep --disallowedTools Write,Edit,Bash`) and only ever *proposes* via intents — so the race is structurally impossible.

---

## Interruption model (two modes — the red button is live the instant a turn starts, before any speech)

- **Pre-narration cancel (no audio yet):** pressed before `narrationStart` → hard-cancel the in-flight tutor generation and **roll the conversation back so the cancelled exchange leaves no trace** — the triggering user turn + any partial assistant output are dropped from durable context. Implemented via **resume checkpoints**: a turn is *committed* only once it yields narration / completes; a pre-narration cancel resumes the tutor from the last committed checkpoint (`--resume`/`--fork-session`), so the next turn proceeds as if the cancelled one never happened. Any edit-intents already applied in that turn are reverted by the store (kept on a per-turn undo stack until commit).
- **Mid-narration interrupt (speaking):** pressed during narration → stop Pipecat immediately, record `interrupted after word W` (from word-timing), **keep** the turn in context, flip the button into the feedback box, and send the `interruptedAfter(word:)` turn so the tutor resumes/adapts from exactly where the student cut in.

`AgentClient.interrupt(mode: .cancelRollback | .stopNarration)` + `VoiceClient.interrupt()` coordinate this; the mode is chosen by whether `narrationStart` has been observed for the current turn.

---

## Service protocols (mockable — enables deterministic tests)

- **`AgentClient`**: `runPlanner`, `startTutor`, `resumeTutor`, `sendTurn`, `interrupt`, `shutdown` → `AsyncThrowingStream<TutorEvent>`. `UserTurn ∈ {startLesson, interruptedAfter(word), studentSaid(text), studentPointed(mediaId,selector), markedUnderstood}` (mirrors the spec's message formats). Impls: **`SubprocessAgentClient`** (builds argv, plumbs pipes, decodes stream-json, feeds the parser) + **`MockAgentClient`** (replays grammar fixtures through the *real* parser with controllable chunking).
- **`VoiceClient`**: `speak(VoiceTurn)`, `interrupt`, `replay`, `shutdown`, `events: AsyncStream<VoiceEvent>` where `VoiceEvent ∈ {started, word(idx,tStartMs), highlightCue(pointerIndex), interrupted(afterWord,idx), finished, error}`. App **pre-strips** deixis wrappers and sends `{cmd:"speak", lineId, text, cues:[{pointerIndex,phrase}]}`; sidecar returns `{ev:…}` lines. Impls: **`PipecatVoiceClient`** + **`MockVoiceClient`** (word cadence on a test clock, scripted cues, deterministic, silent).

---

## Module / file layout

```
deixis.xcodeproj                      (app target `deixis`, `deixisTests`, `deixisUITests`)
deixis/
  App/            DeixisApp.swift (@main, dark mode) · AppRouter.swift
  Models/         Session · Atom · MediaConf(+manual Codable) · Deixis · EditIntent · TutorEvent · AtomTreeCodec
  Services/       AgentClient · SubprocessAgentClient · MockAgentClient · ClaudeStreamDecoder ·
                  TutorStreamParser · VoiceClient · PipecatVoiceClient · MockVoiceClient ·
                  SessionIO(atomic+validation) · ProcessLauncher(argv/pipes/line-reader) ·
                  PDFSlicer(PDFKit→slide PNGs) · StudentSimulator(live "idiot student" agent driver)
  Stores/         SessionStore(@MainActor single-writer) · HomeStore
  Views/          HomeView · NewSessionSheet(3 boxes + title + uploads) · LessonView(3-pane+top bar) ·
                  SidebarView(hierarchy+green dot) · MediaPaneView · ChatView(stream/replay/interrupt) · InterruptFeedbackField
  WebRenderer/    WebRendererView(NSViewRepresentable+WKWebView) · Bridge ·
                  Resources/{index.html, renderer.js, resolvers/{code,latex,text,image}.js, vendor/{katex,codemirror}}  (vendored, offline)
Prompts/          planner.txt · tutor.txt · student.txt   (editable, loaded via --system-prompt-file)
Voice/            pipecat_sidecar.py · pyproject.toml/requirements.txt · .env(gitignored)
Sessions/         runtime data (gitignored)
```

**Critical files:** `Services/TutorStreamParser.swift`, `Models/MediaConf.swift`, `Stores/SessionStore.swift`, `Services/AgentClient.swift`, `WebRenderer/Resources/renderer.js`.

New-session UX: a title field (validated to safe folder chars, dup-checked) + three boxes — *"What you'd like to learn today"* (with drag-drop/file-picker attachments; **local files are tracked by path** — recorded in `session.json` + granted to the planner via `--add-dir`, not cloud-uploaded; pasted URLs are downloaded by the planner into `local_media/`), *"Additional instructions for teaching agent"*, *"Knowledge context — what do you already know?"*. Submit → create folder + spinner → planner. Home screen = `ls` over `Sessions/` reading each `session.json` (title/status/updatedAt) + "Begin new". Lesson start shows a load icon in the empty middle pane until the first `moveTo`.

---

## Pedagogy (mined from agentic-teacher-v5 → adapted to deixis)

`Prompts/tutor.txt` encodes seven self-checks the tutor runs against its own narration — each made *stronger* by pointing:
- **Object** — every unfamiliar term grounded before/as used → point to it on first use ("this — `count` — holds…").
- **Link** — no sentence requires an inferential jump the student can't make → bridge jumps spatially ("this calls the one we just saw (point)").
- **Arbitrary** — no expert "explaining AT" → motivate each choice from the on-screen constraint that forces it.
- **Idiot-student** — no walls of text; clarity via insight + accurate analogy → replace descriptions with pointers.
- **Consistency** — no contradiction with prior turns/notes/source → point back to the earlier slide/line.
- **Accuracy** — never paraphrase what's on screen; read the exact text while pointing.
- **Length** — ≤~20 words per spoken beat, high-signal, but never cut load-bearing explanation.

Core principles baked into the prompt: **anchor-before-new**, **teach-once-then-point** (literal deixis — later mentions are pointers, never re-explanations), **motivate-before-define**, **mechanism-over-description**, **knock-down-confusions-inline** (name the wrong model → point to the counterexample → give the fix), intuition→technical-depth, **no end-recap**, and adapt to the student across the session. The planner prompt mirrors these (lecturer-style high→low ordering, no jargon before it's grounded, full coverage of every material). `Prompts/student.txt` is the confused-beginner persona (from the same mining) that adversarially exercises all seven checks via every channel — naive questions, point-and-ask "what is this", frequent interrupts (pre-narration **and** mid-sentence), misconception seeding, "show me where", occasional understood-markers.

---

## Build order (mock-first; M1–M7 need zero network/subprocess)

1. **M1 Models + IO** — all Codable types, `AtomTreeCodec`, `SessionIO.writeAtomic` + folder validation.
2. **M2 Stream parser** — `ClaudeStreamDecoder` + `TutorStreamParser` (+ fuzz/property test).
3. **M3 Stores + MockAgentClient** — `SessionStore` apply loop, `HomeStore`, fixture replay through the real parser.
4. **M4 Home + new-session UI** — list/empty, three boxes, title validation, uploads-as-paths.
5. **M5 WebRenderer** — WKWebView + bridge + vendored KaTeX/CodeMirror + resolvers (incl. LaTeX `\bbox` splice).
6. **M6 Lesson UI on mock** — 3-pane, sidebar green-dot, chat streaming with deixis-stripped text, replay button.
7. **M7 MockVoiceClient + sync** — word-timing highlights, interrupt→feedback→turn, `studentPointed` capture.
8. **M8 Real SubprocessAgentClient + PDFSlicer** — `PDFSlicer` (PDFKit) splits attached PDFs into slide PNGs in `local_media`; real planner (full tools, downloads non-local media, splits remote PDFs, `--json-schema` plan) + persistent read-only tutor (`--input-format stream-json`, `--session-id`/`--resume`). Verify on the CS133 MPI PDF and a `~/imbue` codebase.
9. **M9 Real Pipecat sidecar** — Cartesia TTS (key from `Voice/.env`), JSON-line protocol, interruption + word-timing/highlight cues (venv Python ≥3.11; `brew install portaudio`).
10. **M10 Prompts + pedagogy + polish** — **mine `agentic-teacher-v5/CLAUDE.md` + `generator.md`** and adapt its rubrics (Object/Link/Arbitrary/Idiot-student/Consistency/Accuracy/Length checks, "teach once then point" ≈ literal deixis, anchor-before-new, filler-cutting, knock-down-confusions-inline, no end-recap) into `Prompts/tutor.txt` (TEACH: low effort, read-only, MUST emit §grammar, MUST NOT write files, speak simply, **point excessively instead of restating**, build intuition→technical depth, adapt to the student) and `Prompts/planner.txt` (LESSON-PLANNING: deep-read every material, download/split non-local media, lecturer-style high→low ordering, no jargon before it's grounded, emit validated plan or `error`); dark-mode styling, error banners, resume-on-reopen.
11. **M11 Idiot-student tester (live)** — `Prompts/student.txt` (confused-beginner persona) + `StudentSimulator` driving the **real** tutor end-to-end through a `LessonAutopilot` harness that exercises **all interaction axes**: naive textual questions (`studentSaid`), pointing/highlighting on-screen elements (`studentPointed`), **frequent mid-narration interrupts** (`interruptedAfter`), and occasional `markedUnderstood`. Doubles as a pedagogical-effectiveness rig + an integration soak test. Verify: a full autopiloted lesson on the CS133 PDF runs without parser/apply/voice errors and produces coherent, adaptive teaching.

---

## Testing (re-runnable, deterministic)

UI tests launch with `-MOCK_AGENT 1 -MOCK_VOICE 1 -SCENARIO <name>` → injected mocks, no network/audio/real-claude. Coverage:

- **XCUITest flows:** home empty/list/sorted/navigate + home-button return; new-session validation (each forbidden char, duplicate, unicode→slug, valid→creates folder→planning); planner spinner / success-populates-hierarchy / **`error`→red box→planFailed** / partial-then-error; sidebar nested-hierarchy + green-dot-moves-on-`moveTo` + live `expandAtom`; **one render test per media kind** + `repoint` swaps live + unknown-kind card; chat streams-narration-with-deixis-removed + deixis-cue-triggers-highlight + replay-per-line + interrupt-button-while-speaking→feedback-box + feedback-submit-sends-`studentSaid` + interrupted-after-word-recorded-and-sent + user-selection-captures-selector→`studentPointed` + mark-understood→`setAtomState` + **pre-narration-cancel rolls back the turn** (no audio, edit-intents reverted, context dropped) + image-slide renders and bbox-highlight overlays on cue.
- **Unit:** parser (controls, single/multi deixis, **sentinel/deixis split across chunks**, brace-in-code no-false-trigger, malformed-JSON resync, byte-fuzz == whole-string parse); single-writer apply (immutability reject, ordering/`insertAfter`, parent/child wiring, repoint keeps old media, serialized writes == final in-memory, atomic-never-partial, in-memory-before-disk, transcript truncated-line tolerance); schema round-trips (each media kind flat JSON, unknown-kind placeholder, nested↔flat identity, media-ref resolution, each EditIntent, folder-name validation); mock/protocol conformance (deterministic events, argv-correct-for-planner-vs-tutor incl. read-only tutor tools, Pipecat command/event round-trip).

## End-to-end verification

- `xcodebuild` MCP: `build_macos` then `test_macos` (unit + XCUITests against mocks) — must be green; this is the re-runnable suite.
- **Live smoke (M8/M9, needs auth + Cartesia key):** create a session on the **CS133 MPI PDF** (PDFKit splits slides → `image` atoms) and on a **`~/imbue` codebase** (CodeSnippetWithFiletreeContext atoms) → confirm planner populates `local_media`, writes valid `AtomList/MediaList`, sidebar populates → start lesson → tutor narrates, middle pane renders code/slides, highlights fire **in sync with Cartesia speech**, pre-narration cancel drops a turn cleanly, mid-sentence interrupt flips to feedback and the tutor resumes/adapts → quit & reopen → `--resume` restores the session.
- **Live pedagogical soak (M11):** run the `StudentSimulator` autopilot on the CS133 lesson for N turns; assert no parser/apply/voice errors, every interaction axis fires at least once (question, point, **pre-narration cancel + mid-narration interrupt**, understood), and the tutor obeys the pedagogy rules (points instead of re-explaining, grounds jargon, reads source exactly) — a transcript is saved for human review.
- `claude auth status` via the absolute binary path to confirm subprocess auth before the live smoke.
