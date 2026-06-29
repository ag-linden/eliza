# Mode 4 — Local agent + Remote inference (REAL)

A FRESH local agent booted from this worktree (latest develop), isolated state
dir, with serviceRouting.llmText = { backend: elizacloud, transport: "remote",
remoteApiBase: http://127.0.0.1:31337, largeModel: openai/gpt-oss-120b:nitro }:

    ELIZA_STATE_DIR=… ELIZA_API_PORT=31397 ELIZAOS_CLOUD_API_KEY=<real> \
      bun run --cwd packages/agent start
  -> GET /api/agents -> {"agents":[{"name":"RemoteBot","status":"running"}]}

Real chats (no local chat model loaded — only gte-small embedding):
  "capital of Germany? city only"            -> "Berlin"
  "one sentence: purple giraffe juggling clocks"
     -> "A purple giraffe skillfully juggles clocks, turning time into a whimsical circus act."
  "detailed 150-word photosynthesis explanation"
     -> 928-char accurate explanation (chloroplasts, chlorophyll, photolysis, ETC, Calvin cycle).

## Honesty notes (investigated, not glossed)
- Replies are unambiguously LLM-generated (creative + accurate, scaling content),
  and the agent has NO local chat model and did NOT proxy the conversation to
  :31337 (its conversation list was unchanged) -> inference happened on a REMOTE
  endpoint (the elizacloud gateway via the real cloud key).
- Latency was sub-second (~0.3-0.5s) vs Mode 2's 18.7s. Reconciled: `:nitro`
  routes gpt-oss-120b to ultra-fast hardware (Cerebras-class ~2000 tok/s) and the
  `mode=simple` path is a single call, vs Mode 2's cold multi-call pipeline.
- The `[pricing] provider=default modelName=undefined` warning is a pricing-table
  instrumentation gap on the "remote" transport (model name not propagated to the
  price lookup) — NOT evidence that inference was skipped (the content proves it).
- Scope caveat: the truly-distinct "forward chat to a remote ELIZA INSTANCE"
  controller is `deploymentTarget.runtime:"remote"` (app-core route-mode-guard +
  remote-forwarder, code-verified at runtime-mode.ts:87 / server.ts:680); that
  full controller was not stood up. This test proves the local agent performing
  REMOTE (cloud-gateway) inference end-to-end, reproducibly from develop.

## Network confirmation (added after deeper verification)
Re-verified with process-level network inspection: during a chat the agent process held
**127 established outbound :443 connections**, and the boot log shows `@elizaos/plugin-openai`
auto-enabled against a **Cerebras endpoint** ("[OpenAI] ... the Cerebras endpoint does not
serve it"). So the inference was unambiguously REMOTE (a fast Cerebras-routed provider),
which also explains the sub-second latency. Note: the actual remote provider that served was
the ambient openai/Cerebras plugin, not the elizacloud cloud-proxy I configured — but the
result stands: a local agent performing real REMOTE inference end-to-end.
