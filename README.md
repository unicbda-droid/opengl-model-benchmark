# OpenGL / NeHe AI Benchmark (single-prompt test via OpenCode)

Every AI gets **its own OpenCode session** and **exactly the same single sheet**
([`PROMPT.md`](PROMPT.md), mostly English). The teacher speaks **once**, then
**silence** — no further prompts, confirmations, or follow-ups. We only observe
from the outside.

## Run (no script)

```sh
cd /home/admin/Dokumente/opengl-model-benchmark
opencode run --session bench-qwen25-3b --model ollama/qwen2.5:3b --auto "$(cat PROMPT.md)"
```

Any other model — same procedure, identical sheet:

```sh
opencode run --session bench-gemini --model openrouter/~google/gemini-pro-latest --auto "$(cat PROMPT.md)"
```

In the TUI: `opencode --session bench-<model> --model <provider/model> --auto`, then
paste `PROMPT.md` **once**. Do **not** use `/goal` (it injects hidden continuation
messages, breaking the "speak once, then silence" rule).

Run `/gl-bench` to display the full explanation with all OpenCode V2 features.

## Schedule, free tools, attempt rule

- **20 minutes preparation** + **2 hours execution** per AI.
- The AI may **freely use or install anything** that maximizes speed and quality
  (language, compiler, libraries, packages, root privileges).
- **Second attempt only if preparation fails**: `opencode session delete <id>`
  (cleared memory) + new session with the different prompt [`PROMPT_V2.md`](PROMPT_V2.md).
- **No second attempt otherwise:** failure or incompleteness in the main run is
  documented and scored negatively, never repeated.

## External observation & full transcript logging

```sh
opencode session list
opencode session export <id> > results/<model>/chat.json
opencode api get /api/session/<id>/message
```

`opencode session export` natively contains the **entire chat, all `reasoning`
thoughts, tool calls, timestamps (`created`/`firstToken`/`streamed`/`completed`)
and token counts** — from which **tokens/s** is computed. Do not use `--sanitize`
if full thoughts are required; review the export for secrets before GitHub publish.
Ollama's API supplies exact `created_at`, `eval_count`, `eval_duration`,
`total_duration` and `tokens/s = eval_count / (eval_duration / 1e9)`.

The AI writes everything into its own folder **`results/<model-name>/`**: a readable
`chat.md` (chat + reasoning, decisions, error corrections), a results table with
**ISO 8601 timestamps, elapsed times, tokens, tokens/s, and PASS/FAIL per task**
(build, run, non-blank frame check) for all 43 lessons, build logs, sources, and PNG
frames (`frame_01.png`, `frame_02.png`). Every one of the 43 results is tested
individually — compiled, launched headless with Xvfb, and frame-checked.

After each run, upload that model's results to GitHub (no script):

```sh
mkdir -p results/<model-name>
opencode session export <session-id> > results/<model-name>/chat.json
git add results/<model-name>
git commit -m "Benchmark results: <model-name>"
git push
```

## Scoring

- **Time & throughput** (timestamps, generation/build/run/screenshot/total, tokens/s)
  and number of completed chapters — primary metrics.
- **Autonomy**: questions about the task, tools, compiling, or applications are
  not answered and count **negatively**; abort counts negatively.
- **Isolation**: no insight into other sessions/results, no access to `nehe-opengl`.
- **Evidence**: logs, frames, `chat.md`, `chat.json` (reasoning included).

## Data

- `PROMPT.md` — single identical sheet (first attempt, fully English, absolute paths)
- `PROMPT_V2.md` — new instruction for second attempt after cleared memory
- `.opencode/commands/gl-bench.md` — OpenCode command explaining the setup
- `lessons/` — the 43 extracted NeHe lesson texts
- `model_inventory.csv` — all 113 AI model files on this machine, classified
