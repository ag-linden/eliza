# Mode 2 — Local agent + Cloud inference (REAL, no larp)

- Backend: http://127.0.0.1:31337 (electrobun desktop dev, latest develop)
- Config: ~/.local/state/eliza/eliza.json → deploymentTarget.runtime=local,
  serviceRouting.llmText = { backend: elizacloud, transport: cloud-proxy, largeModel: openai/gpt-oss-120b:nitro }
- Boot OK: latestBoot.totalMs=7531, agent "Dev Smoke" status=running
- Real chat round-trip:
  POST /api/conversations/{id}/messages {"text":"What is the capital of France? Answer with the city name only."}
  -> {"text":"Paris","agentName":"Dev Smoke"}  (18.7s wall — real cloud inference)
- Persistence verified: GET /api/conversations/{id}/messages shows user + assistant turns in order.
