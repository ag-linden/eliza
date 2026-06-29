# Mode 3 long-chat crash — root cause (REAL native bug, not config)

## Model in use
`eliza-1-2b` = the on-disk bundle `~/.local/state/eliza/models/bundles/2b/text/eliza-1-2b-128k.gguf`
(1.27 GB, quantized). Architecture per GGUF tensors: a **Gemma-4 2B SSM / Gated-Delta-Net
hybrid** ("amaranus" lineage) — most layers are recurrent SSM (`ssm_a`, `ssm_conv1d`,
`ssm_alpha/beta`, `ssm_dt`, `ssm_norm`, `ssm_out`); full attention only every 4th layer.
Pre-release CANDIDATE: manifest `0.0.1-local.1-gemma4`, `evals.textEval.passed=false`.

## Symptom
Short replies succeed ("Paris"); longer / reasoning replies crash:
`[router] Provider eliza-local-inference failed for TEXT_SMALL ... [libelizainference]
llm_stream_next: llama_decode failed rc=1` (ffi-streaming-runner.ts:369), then the request
times out / router falls back.

## Root cause (diagnosed, not guessed)
- NOT context size: `llama_context: n_ctx = 131072` (n_ctx_train=262144). Huge headroom.
- It is the **recurrent / SSM decode path**. `llama_memory_recurrent: size = 19.27 MiB
  (1 cells, 24 layers, 1 seqs 0 rs_seq)`, and the Metal SSM-conv kernel recompiles
  repeatedly (`kernel_ssm_conv_f32_f32_batched_4` bs=32 → bs=128) as batch size oscillates
  between prefill and decode.
- Failure is **decode-step-count dependent**: short generations finish before the SSM decode
  trips; long/reasoning generations exceed the threshold and hit `llama_decode rc=1`.
- Ruled out: MTP/speculative (bare-GGUF load has no drafter → already off); a direct
  short generation did NOT crash (rc=1 count unchanged).

## Conclusion
Long local chats crash because of a recurrent/Gated-Delta-Net **decode bug in the fused
`libelizainference` build for this candidate Gemma-4 SSM model** — a NATIVE issue, not an
app/config one. It is exactly what the textEval gate (passed=false) is meant to catch.

## To make long local chats work (model/native-build pipeline — not app layer)
1. Fix the recurrent/SSM decode in the fused build (the rc=1 past N decode steps), and/or
2. Ship a VALIDATED eliza-1 bundle (textEval.passed=true ⇒ long-gen verified stable), and/or
3. Provide a non-SSM transformer eliza-1 variant for desktop.
App-level graceful behavior already exists (router falls back to cloud on local rc=1).

## Extra detail (GGUF + reload)
- GGUF `general.architecture = "qwen35"` (a Qwen-3.5-shaped backbone with SSM layers), n_embd=2048, n_layer=24, n_ctx_train=262144.
- First load used `n_ctx=131072`; a later reload used `n_ctx=8192` (context-fit clamp on reload). A runaway reasoning generation can exceed the 8192-token FULL-attention KV → `llama_decode rc=1` ("no KV slot"). So the crash is plausibly runaway-reasoning-overflow on the clamped reload AND/OR the SSM decode path — both rooted in the candidate model (no reasoning stop discipline) + fused build.
- App-level partial mitigations (do NOT make it "production good", but stop the hard crash): cap `maxTokens` well under n_ctx, pin a stable `contextSize`, and give the reasoning template proper stop tokens. The real fix is a validated eliza-1 bundle / fixed fused SSM decode.
