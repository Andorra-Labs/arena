# angelX 0.2.87-pre.9 on meta/muse-spark-open

- Harness name: angelX
- Version: 0.2.87-pre.9
- Model: meta/muse-spark-open
- Public Harbor link: https://hub.harborframework.com/jobs/44e9650a-3d84-448e-8273-fa09dea7d678

## Notes

Native Rust coding agent harness (`angelX`, https://github.com/newjordan/angelX) evaluated on `frontier-harness-eval/frontier-harness-eval-lite@v1.0.0` via Runta (`-e runta --override-storage-mb 32768 -k 4 -n 8`, `reasoning_effort=max`, `max_output_tokens=131072`).

100% general-purpose configuration (zero task-specific logic, rules, hints, or web/delegation tools):
- **Agent binary:** Unmodified official prebuilt Linux x86_64 release [`angelX v0.2.87-pre.9`](https://github.com/newjordan/angelX/releases/tag/v0.2.87-pre.9) (`angelX-linux-x86_64.tar.gz`, SHA256 `2e12ed01413b4c72be4003da421f21a62b4c2d955fed692d74b3900250113442`).
- **Pinned Harbor agent revision:** https://gist.github.com/newjordan/04151ec9e65f9d10e60189efc4b376aa/4daba3ea789fb0c9ea3f5180e7e75ef075822c26
- **Model & provider settings:** OpenRouter Chat Completions (`https://openrouter.ai/api/v1`, `meta/muse-spark-open`, BaseTen-first provider ordering `baseten,fireworks,nebius,together,modal`, `reasoning_effort=max`, `max_output_tokens=131072`, verbatim `reasoning_content` replay across assistant tool-call turns, native `["text","image"]` multimodal `vision_look` via `meta/muse-spark-open` itself — single-model purity).
- **General-purpose harness configuration in `0.2.87-pre.9`:** Lean 16-tool upfront surface, `task_pace=rapid`, `compact_prompt=1`, `coding_discipline=0`, `treebeard=off`, `task_recon=off`, `task_preread=0`, `task_call_timeout_secs=240`, `tool_idle_secs=180`, persistent services (`ANGEL_PROC_PERSISTENT_SERVICES=1`), tool-free stateless `vision_look` sidecar, raw `--yolo` container exit-127 shell diagnostics, 180s `--yolo` `proc_wait` (returning immediately on process exit) with live-job `loops.same-batch` exemption, and Chat Completions `reasoning_content` replay + `max` effort ladder for Muse Spark Open.
- **Verified summary:** **88/100 scored (88.0% Pass@1), 90.0% Pass@2, 92.0% Pass@4 (23/25 tasks solved, 21/25 tasks 4/4 perfect)** · **$0.2626/pass** ($0.2311/task, $23.11 list total across all 100 trials) · **348s/pass** (306s/task) · **92.3% prompt cache hit** · **50,668 uncached input tokens/task** · **0 infrastructure errors / 0 non-timeout exceptions**.
