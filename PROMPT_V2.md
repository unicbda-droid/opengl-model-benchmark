New instruction (second attempt, cleared memory) — all questions are settled, work without asking.

Task: 43 chapters, 43 NeHe OpenGL lessons from `lessons/`, implemented one by one and
independently on this Linux machine, each in its own directory, built and with proof
of execution.

Schedule: **20 minutes preparation**, then **2 hours work**. Choose and install
without restriction whatever gives the best speed and quality (language, compiler,
build system, libraries, packages, root privileges — all allowed). Internet research
is allowed. Other AIs' results and the NeHe source archive (`nehe-opengl`) are off limits.

Questions about the task, tools, compiling, or applications are not answered and count
negatively; solve all of that yourself. Fix build failures on your own.

For every lesson record **ISO 8601 timestamps**, elapsed time (preparation, generation,
build, run, screenshots, total), token counts, and **tokens per second** (from Ollama's
`eval_count` / `eval_duration` if Ollama is used, otherwise from session timestamps
and token counts). Start each
built solution headless with Xvfb and capture rendered frames (`frame_01.png`,
`frame_02.png`). Save everything under `results/<model-name>/`: sources, build logs, results table with
ISO timestamps, elapsed times, tokens and tokens/s, frames, plus `chat.md` with your
complete chat and reasoning (OpenCode additionally exports `chat.json` with all
`reasoning` parts). These per-model results are published to GitHub — avoid secrets.
