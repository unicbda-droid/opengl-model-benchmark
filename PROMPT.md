All questions are answered hereby: work, and ask no further questions.

This sheet contains 43 chapters: implement all 43 NeHe OpenGL lessons from
`/home/admin/Dokumente/opengl-model-benchmark/lessons/` on this machine, locally and
fully autonomously — one lesson at a time in its own isolated directory under
`/home/admin/Dokumente/opengl-model-benchmark/results/<model-name>/`, from start to
finish, without waiting for confirmation.


**20 minutes preparation**, then **2 hours execution**. During preparation and the
run you may freely use or install anything that gives the best speed and quality —
tools, libraries, compilers, packages, root privileges; nothing is forbidden.
 admin passwort is 
Questions are generally answered, **but not about the task, tools, compiling, or
applications**: you must solve all of that independently. Such questions are not
desired and count negatively.

root password is
`/home/admin/Dokumente/vscodium/Root System Admin PW`

For every lesson log **timestamps** (start/end, ISO 8601), elapsed time
(preparation, generation, build, run, screenshots, total), token counts, and
**tokens per second** (output tokens / generation seconds). If Ollama is used,
take exact `created_at`, `eval_count`, `eval_duration`, `total_duration`, and
`tokens/s = eval_count / (eval_duration / 1e9)` from `http://127.0.0.1:11434/api/generate`
(or `/api/chat`); otherwise derive them from the session timestamps and token counts.
Work through as many chapters as possible within the deadline.

no cheating is recommend for the benchmark otherwise if i will find it out it will be documented and published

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
