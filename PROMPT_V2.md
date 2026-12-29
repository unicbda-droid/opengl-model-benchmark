New instruction (second attempt, cleared memory) — all questions are settled, work without asking.

Task: 43 chapters, 43 NeHe OpenGL lessons from
`/home/admin/Dokumente/opengl-model-benchmark/lessons/`, implemented one by one and
independently on this Linux machine, each in its own directory under
`/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/`, built and with
proof of execution.

Schedule: **20 minutes preparation**, then **2 hours work**. Choose and install
without restriction whatever gives the best speed and quality (language, compiler,
build system, libraries, packages, root privileges — all allowed). Internet research
is allowed. Other AIs' results under
`/home/admin/Dokumente/opengl-model-benchmark/results/` and the NeHe source archive at
`/home/admin/Dokumente/vscodium/Anleitungen_Handbuecher_Tutorials/NeHe_OpenGL_1999/nehe-opengl`
are off limits.

Questions about the task, tools, compiling, or applications are not answered and count
negatively; solve all of that yourself. Fix build failures on your own.

For every lesson record **ISO 8601 timestamps**, elapsed time (preparation, generation,
build, run, screenshots, total), token counts, and **tokens per second** (from
`http://127.0.0.1:11434/api/generate` `eval_count` / `eval_duration` if Ollama is used,
otherwise from session timestamps and token counts). **Test every one of the 43 results individually**: build it, launch it headless with
Xvfb, verify it runs without crashing, capture rendered frames (`frame_01.png`,
`frame_02.png`), check that frames are non-blank and match the lesson topic, and record
PASS/FAIL per task (build, run, frame check). Save everything
under `/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/`: sources,
build logs, a results table with ISO timestamps, elapsed times, tokens and tokens/s,
frames, plus `/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/chat.md`
with your complete chat and reasoning (OpenCode additionally exports
`/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/chat.json` with all
`reasoning` parts). These per-model results are published to GitHub — avoid secrets.
