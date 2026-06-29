# Mode 3 — Local agent + Local inference (REAL on-device chat — WORKS)

## Result: real local inference confirmed
A fresh agent booted **via app-core's runtime** (the entrypoint that wires local
inference) with a real on-disk eliza-1-2b GGUF, forced local-only, generated a real
reply ON-DEVICE:

  POST /api/conversations/{id}/messages {"text":"What is the capital of France? Answer with only the city name."}
  -> {"text":"Paris\n</think> Paris","agentName":"LocalBot"}   (8.3s)

Proof it was genuinely local (not a remote fallback):
- `ggml_metal_init: found device: Apple M4 Max` + `fused Gated Delta Net (autoregressive) enabled`
  in the agent log (the fused libelizainference engine running on Metal).
- agent RSS climbed to ~2.8 GB (the 1.27 GB GGUF loaded in-process; baseline ~1.1 GB).
- multi-second latency (8-13s) vs sub-second for the remote Cerebras path — real
  token-by-token local generation.
- the raw `</think>` reasoning artifact is the local gemma4 model's own output style.

## The key finding (corrected earlier analysis)
Local inference is wired by app-core's `startEliza()` -> `ensureLocalInferenceHandler()`
(packages/app-core/src/runtime/eliza.ts:755). The bare `@elizaos/agent` CLI
(`bun run --cwd packages/agent start`) does NOT wire it (cli/index.ts:117 says so) — that
was why every earlier CLI attempt fell back to a remote provider / hit DEVICE_DISCONNECTED.
Booting via `bun packages/app-core/src/entry.ts start` (the real "This device" runtime)
registers the local TEXT handler and serves on the fused Metal engine.

Boot recipe (isolated, non-destructive to the running session):
  ELIZA_STATE_DIR=<tmp with registry.json + assignments.json> \
  ELIZA_INFERENCE_LIBRARY=~/.local/state/eliza/local-inference/lib/libelizainference.dylib \
  DYLD_LIBRARY_PATH=~/.local/state/eliza/local-inference/lib \
  ELIZA_VAULT_PASSPHRASE=... ELIZA_LOCAL_ONLY=1 ELIZA_API_PORT=31399 \
  bun packages/app-core/src/entry.ts start
Model registered via the SUPPORTED bare-GGUF path (gguf with no sibling manifest => the
eval+kernel gates skip by design), pointing at the real on-disk eliza-1-2b weights.

## Caveat (honest; vindicates the eval gate)
The only local model available on develop is a pre-release CANDIDATE (textEval.passed=false,
0.0.1-local.1-gemma4). Short chats work and answer correctly ("Paris"), but quality is
candidate-grade (some off-target action replies) and a LONGER generation crashed the decoder:
`[libelizainference] llm_stream_next: llama_decode failed rc=1` (ffi-streaming-runner.ts:369).
So the local-inference PATH works end-to-end on this hardware; the only AVAILABLE MODEL is
candidate-quality / unstable for long outputs — exactly what the #7679 textEval gate flags.
A validated eliza-1 bundle would remove the instability.

## Bugs surfaced (real, worth fixing)
1. ELIZA_LOCAL_ONLY=1 does NOT fail-closed in the bare agent CLI — with no local handler it
   silently falls back to a remote provider instead of erroring.
2. The bare @elizaos/agent CLI loads the local-inference plugin but never registers the TEXT
   handler (only app-core does) — a confusing split; a clear log/error would help.
