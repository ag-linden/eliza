# Mode 3 — Local agent + Local inference (HONEST status: NOT achievable as a real local chat on develop)

Two independent, real blockers — neither faked past.

## Blocker 1: no eval-passing eliza-1 model exists on develop
- Published HF bundles are all candidate/weights-staged with evals.textEval.passed=false:
  bundles/2b -> 0.0.1-local.1-gemma4 (textEval.passed=false, defaultEligible=false);
  bundles/4b -> 1.0.0-weights-staged.2-gemma4 (textEval.passed=false); 8b -> no manifest.
- The activation eval gate (active-model.ts assertManifestEvalsPassed, #7679) HARD-REFUSES
  these; there is NO env override.

## Blocker 2: the local model-load path needs a device bridge a bare CLI agent doesn't have
Investigated deeply (zero-larp):
- Fused engine present + WORKS: `bun:ffi` dlopen of
  ~/.local/state/eliza/local-inference/lib/libelizainference.dylib succeeds; all v9
  capabilities return supported=1 (llm_stream / llm_mtp / llm_kv_quant / tokenize).
- Registered the real gguf via the SUPPORTED bare-GGUF path (no manifest sibling -> both
  the eval gate AND kernel gate skip by design). `GET /api/local-inference/installed`
  then lists eliza-1-2b. So registration works.
- BUT `POST /api/local-inference/active {eliza-1-2b}` -> "DEVICE_DISCONNECTED: no mobile /
  desktop bridge device attached" (device-bridge.ts:869). The model-load path routes through
  the device bridge, which exists only in the electrobun DESKTOP app and on MOBILE — not in
  a bare `bun run --cwd packages/agent start` CLI agent.
- Consequence: the local TEXT handler is never "available", so the router silently falls
  back to a remote provider. With ELIZA_LOCAL_ONLY=1 + cloud.enabled=false, the agent STILL
  answered — because an ambient `@elizaos/plugin-openai` (Cerebras endpoint) auto-enabled and
  served the text. Proof it was REMOTE not local:
    * agent RSS 1.09 GB < the 1.27 GB model (model never loaded in-process);
    * 127 established outbound :443 connections during a chat;
    * latency did not scale with output length (0.31s for 1 sentence vs 0.44s for 120 words);
    * log: "[OpenAI] ... the Cerebras endpoint does not serve it".
  (This is itself a finding: ELIZA_LOCAL_ONLY did not force-local / fail-closed in the CLI
  agent — it allowed a silent remote fallback.)

## Honest conclusion
Real on-device local inference cannot be demonstrated here because (1) no validated eliza-1
model exists on develop and (2) loading a local model requires the desktop/mobile device-bridge
runtime (the actual "This device" app flow), not a bare CLI agent — which silently uses a
remote provider instead. Unblock = a published eval-passing eliza-1 bundle AND testing via the
electrobun desktop app or a mobile device (where the device bridge is present). Faking manifest
evals or claiming the silent-remote answers as "local" was deliberately NOT done.
