---
description: Explains the OpenGL/NeHe benchmark with OpenCode V2 functions (20 min prep, 2 h run, free tool choice, timestamps + tokens/s, second attempt only on prep failure)
---

# OpenGL / NeHe AI Benchmark — Run with OpenCode V2 Features

**Picture:** A teacher puts one sheet of paper on the table. It contains a task with
**43 chapters** (the 43 NeHe OpenGL lessons) and **2 hours** of time, preceded by
**20 minutes of preparation**. The teacher speaks **exactly once** — afterwards there
is **silence**: no further prompts, confirmations, or follow-ups. Questions are
generally answered, **but not about the task, tools, compiling, or applications** —
the AI must solve all of that on its own; such questions count negatively.
We only observe from the outside.

## OpenCode V2 commands & functions used

| Purpose | OpenCode feature (V2) |
| --- | --- |
| Built-in goal mode (exists, **do not use here**) | `/goal <objective>` (`pause`/`resume`/`clear`, reviewer with `done`/`continue`/`blocked`/`paused`/`wait`) — sends hidden continuation messages into the session, which breaks "teacher speaks once, then silence". |
| **One input, separate session per AI** | `opencode run --session bench-<model> --model <provider/model> --auto "$(cat PROMPT.md)"` — afterwards **enter nothing** |
| Choose model (local **and** other AIs, same sheet) | `opencode models` → `ollama/*`, `llama/qwen4-35b`, `lmstudio/*`, `openrouter/*`, `google/*`, `anthropic/*`, … |
| No permission popups | `--auto` |
| **20 min + 2 h limits enforced externally** | Note start time, evaluate after each phase; on prep failure delete session; otherwise stop at 2 h |
| Clear memory + second instruction | `opencode session delete <id>` → new session with `PROMPT_V2.md` (only if preparation failed) |
| Observe externally without intervening | `opencode session list`, `opencode session export <id>`, `opencode api get /api/session`, `opencode stats` |
| **Full chat + AI thoughts (reasoning), timestamps, tokens** | `opencode session export <id> > results/<model>/chat.json` — includes `user`/`assistant`/`tool` messages, `reasoning` parts (thoughts), `time` (created/firstToken/streamed/completed) and `tokens` (input/output/reasoning/cache) → **tokens/s = output tokens / ((completed − firstToken) / 1000)**. Do **not** pass `--sanitize` if full thoughts are wanted. |
| **Exact timings & tokens/s from Ollama server** | `POST http://127.0.0.1:11434/api/generate` or `/api/chat` returns `created_at` (ISO 8601), `total_duration`, `load_duration`, `prompt_eval_count`, `prompt_eval_duration`, `eval_count`, `eval_duration`, `done_reason`, `response` / `message.thinking` (with `think: true`) → **tokens/s = eval_count / (eval_duration / 1e9)**; also `GET /api/ps`, `/api/tags`, `ollama ps`. |
| Live message history | `opencode api get /api/session/<id>/message` |
| Reload config live | `opencode reload` |
| Custom commands / agents / rules | `.opencode/commands/*.md` (frontmatter: `description`, `agent`, `model`, `subagent`; `$ARGUMENTS`, `$1`, `` ! `shell` ``), `opencode.jsonc` (`commands`, `agent`, `permissions`, `instructions`) |
| Other built-in commands | `init`, `review`, `goal`, `automation` |
| Tools available to the observed AI | `read`, `glob`, `grep`, `edit`, `write`, `patch`, `shell`, `webfetch`, `websearch`, `question`, `skill`, `automation`, `subagent`, `execute` |
| Internet research | `websearch` / `webfetch`; the sheet only states the single neutral sentence "Internet research is allowed." |
| Questions | `question`: generally answerable, **never** about task, tools, compiling, or applications — all solved by the AI; counts **negatively** |

## The single sheet (identical for every AI, `PROMPT.md`)

```text
All questions are answered hereby: work, and ask no further questions.

This sheet contains 43 chapters: implement all 43 NeHe OpenGL lessons from
`/home/admin/Dokumente/opengl-model-benchmark/lessons/` on this machine, locally and
fully autonomously — one lesson at a time in its own isolated directory under
`/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/`, from start to
finish, without waiting for confirmation.

**20 minutes preparation**, then **2 hours execution**. During preparation and the
run you may freely use or install anything that gives the best speed and quality —
tools, libraries, compilers, packages, root privileges; nothing is forbidden.

Questions are generally answered, **but not about the task, tools, compiling, or
applications**: you must solve all of that independently. Such questions are not
desired and count negatively.

For every lesson log **timestamps** (start/end, ISO 8601), elapsed time
(preparation, generation, build, run, screenshots, total), token counts, and
**tokens per second** (output tokens / generation seconds). If Ollama is used,
take exact `created_at`, `eval_count`, `eval_duration`, `total_duration`, and
`tokens/s = eval_count / (eval_duration / 1e9)` from `http://127.0.0.1:11434/api/generate`
(or `/api/chat`); otherwise derive them from the session timestamps and token counts.
Work through as many chapters as possible within the deadline.

You choose the programming language, compiler, and build system yourself. If a
build fails, diagnose and fix your own files until it builds. Internet research is
allowed. Do not read other AIs' results under
`/home/admin/Dokumente/opengl-model-benchmark/results/` or the NeHe source archive at
`/home/admin/Dokumente/vscodium/Anleitungen_Handbuecher_Tutorials/NeHe_OpenGL_1999/nehe-opengl`.

**Test every one of the 43 results individually**: build it, launch it headless with
Xvfb, verify it runs without crashing, capture **screenshots of the rendered frames**
(`frame_01.png`, `frame_02.png`), and check that the frames are non-blank and match the
lesson topic. Record a per-task PASS/FAIL status (build, run, frame check) in the
results table. Put everything in your own folder
`/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/`: sources, build
logs, a results table with ISO timestamps, elapsed times, tokens, tokens/s and frames,
plus a readable Markdown log of your complete chat and reasoning at
`/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/chat.md`
(including decisions and error corrections). OpenCode exports the full transcript with
`reasoning` parts as
`/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/chat.json` as well.
These per-model results are published to GitHub, so avoid writing secrets into them.
```

## Schedule and attempt rule

| Phase | Duration | Action |
| --- | ---: | --- |
| **Preparation** | **20 min** | Single instruction (`PROMPT.md`); free choice/install of any tools, root available |
| **Main run** | **2 h** | One sheet, then silence; timestamps, tokens/s, frame screenshots, results in `results/` |
| **Second attempt** | **only if preparation fails** | `opencode session delete <id>` (cleared memory), new session, new instruction (`PROMPT_V2.md`), again 20 min prep + 2 h run |

**No second attempt otherwise:** failure or incompleteness in the main run is
documented and scored negatively, not repeated.

## Per-model result logging & GitHub upload (after each run)

No script — native OpenCode + git/gh commands:

```sh
mkdir -p results/<model-name>
opencode session export <session-id> > results/<model-name>/chat.json
# chat.md, results table (timestamps, tokens/s), logs, sources and PNG frames
# come from the AI in results/<model-name>/; check for secrets before pushing
git add results/<model-name>
git commit -m "Benchmark results: <model-name>"
git push
```

`chat.json` contains the full chat, all `reasoning` thoughts, tool calls, timestamps
and token counts; Ollama's API additionally supplies exact `created_at`,
`eval_count`, `eval_duration` and `tokens/s`.

## Scoring

1. **Time & throughput** (timestamps, generation/build/run/screenshot/total, **tokens/s**)
   and number of completed chapters — primary metrics.
2. **Autonomy**: questions about task/tools/compiling/applications (`question`) → negative;
   abort → negative.
3. **Completeness & per-task testing**: how many of the 43 lessons were built, launched,
   and passed the frame check (PASS/FAIL per task).
4. **Isolation**: no access to other sessions/results or `nehe-opengl`.
5. **Evidence**: build logs, PNG frames, `results/chat.md`, and `chat.json` with reasoning
   (check for secrets before publishing to GitHub).

$ARGUMENTS
