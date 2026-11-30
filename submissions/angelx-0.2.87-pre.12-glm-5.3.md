# angelX 0.2.87-pre.12 on zai/glm-5.3

- Harness name: angelX
- Version: 0.2.87-pre.12
- Model: zai/glm-5.3
- Public Harbor link: https://hub.harborframework.com/jobs/399cc954-b2fa-4f75-96c1-dc5c37fd40aa

## Notes

Native Rust coding agent harness (`angelX`, https://github.com/newjordan/angelX) evaluated on `frontier-harness-eval/frontier-harness-eval-lite@v1.0.0` via Runta (`-e runta --override-storage-mb 32768 -k 4 -n 8`, `reasoning_effort=max`, `max_output_tokens=131072`).

100% general-purpose configuration (zero task-specific logic, rules, hints, or web/delegation tools):
- **Agent binary:** Unmodified official prebuilt Linux x86_64 release [`angelX v0.2.87-pre.12`](https://github.com/newjordan/angelX/releases/tag/v0.2.87-pre.12) (`angelX-linux-x86_64.tar.gz`, SHA256 `b447f5944f6df86344981b87f491fd21bd1c8f3f9089b02a84f377b77603974d`).
- **Pinned Harbor agent revision:** https://gist.github.com/newjordan/04151ec9e65f9d10e60189efc4b376aa/58a8c2a471417d580dae8c9a6fcdbefe91617e8b
- **Model & provider settings:** Direct Z.ai Coding API (`https://api.z.ai/api/coding/paas/v4`, `glm-5.3`, default temperature, `reasoning_effort=max`, `max_output_tokens=131072`, preserved thinking `ANGEL_GLM_PRESERVED_THINKING=1`, strictly text-only single-model purity — zero external vision sidecar or delegation).
- **General-purpose harness improvements in `0.2.87-pre.12`:**
  - Enabled concise reasoning/response brevity (`ANGEL_SOTA_CAVEMAN=1`, `ANGEL_SOTA_CAVEMAN_LEVEL=full`) + bounded tool output (`ANGEL_TOOL_OUTPUT_MAX_BYTES=8192`), eliminating double-billing of verbose reasoning chains across preserved-thinking hops while cutting total cost by 16.7% vs `0.2.87-pre.10` (`$0.3230 -> $0.2692/pass`).
  - Enabled `angelX`'s built-in background handoff (`ANGEL_TOOL_HANDOFF_SECS=45`) and bounded `proc_wait` heartbeat intervals (`ANGEL_PROC_WAIT_DEFAULT_SECS=30`, `ANGEL_PROC_WAIT_MAX_SECS=45`) in headless task mode so long-running builds/training jobs keep provider KV caches alive and report live progress instead of blocking blind.
  - Full built-in `angelX` engineering prompt & tool schemas (`compact_prompt=0`, `coding_discipline=1`, `engineering_contract=1`, `tool_profile=full`) on an explicit 34-tool pure-local allowlist (zero web/delegation tools), plus general per-hop runaway reasoning guards (`ANGEL_GLM_HOP1_THINK_ABORT_SECS=60`, `ANGEL_GLM_HOP_THINK_ABORT_SECS=120`, `ANGEL_GLM_REASONING_LOOP_GUARD=1`), `task_pace=rapid`, `task_call_timeout_secs=240`, `tool_idle_secs=180`, and persistent services (`ANGEL_PROC_PERSISTENT_SERVICES=1`).
- **Verified summary:** **87/100 scored (87.0% Pass@1 — #1/23, 93.3% Pass@2, 96.0% Pass@4 — 24/25 tasks solved on a text-only model, 18/25 tasks 4/4)** · **$0.2692/pass (#1/23)** ($0.2342/task, $23.42 total across all 100 trials) · **780s/pass (#1/23)** (679s/task) · **95.63% prompt cache hit (#1/23)** · **31,317 uncached input tokens/task** · **0 infrastructure errors / 0 non-timeout exceptions**.
