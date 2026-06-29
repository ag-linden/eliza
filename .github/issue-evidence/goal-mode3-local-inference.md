# Mode 3 — Local agent + Local inference (REAL findings; honest status)

## What is verified working
- Fused on-device engine present: ~/.local/state/eliza/local-inference/lib/libelizainference.dylib
  + libggml-metal.dylib (Metal) + libllama.dylib. plugin-local-inference loaded.
- Catalog exposes eliza-1 tiers (GET /api/local-inference/catalog -> eliza-1-2b, ...).
- An ISOLATED local-only agent boots cleanly from this worktree:
    ELIZA_STATE_DIR=… MODELS_DIR=… ELIZA_INFERENCE_LIB_DIR=…/local-inference/lib \
    ELIZA_API_PORT=31399 ELIZA_LOCAL_ONLY=1 bun run --cwd packages/agent start
  -> GET /api/agents -> {"agents":[{"name":"LocalBot","status":"running"}]} (7.4s boot)

## The blocker (product state on develop, NOT a setup error)
- There is currently NO eval-passing eliza-1 model to activate:
    published bundles/2b/eliza-1.manifest.json  -> version 0.0.1-local.1-gemma4,  evals.textEval.passed=false, defaultEligible=false
    published bundles/4b/eliza-1.manifest.json  -> version 1.0.0-weights-staged.2-gemma4, evals.textEval.passed=false
    bundles/8b -> no manifest
  The on-disk local 2b bundle is likewise a training candidate (textEval.passed=false).
- The runtime's activation eval gate (active-model.ts:931, issue #7679) HARD-REFUSES
  any bundle whose manifest reports evals.textEval.passed!==true, with no env override.
  POST /api/local-inference/active {"modelId":"eliza-1-2b"} -> "Model not installed"
  GET  /api/local-inference/installed -> {"models":[]}.
- The in-product downloader stayed `queued` and wrote 0 bytes in two separate agents
  (HuggingFace IS reachable: HEAD 200 / gguf 302), consistent with the gate refusing
  to register a non-eligible bundle.

## Honest conclusion
The local-inference agent + Metal engine are fully wired and boot on this machine.
Mode 3 cannot complete an end-to-end on-device chat on current develop because no
VALIDATED eliza-1 model is published yet (all tiers are candidate/weights-staged
with textEval.passed=false). This also means a user choosing "This device" in
onboarding would hit the same gate. Unblock = publish an eliza-1 bundle whose
manifest flips evals.textEval.passed=true (or provide a dev override flag for the
gate). Faking the manifest evals to force activation was deliberately NOT done.
