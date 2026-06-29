# Mode 1 — Cloud agent mode (REAL, no larp)

Driven entirely through the SIWE wallet login (free account), against the live
cloud (https://api.elizacloud.ai):

1. siweTestLogin() -> free account apiKey (eliza_…), balance 5.
2. POST /api/v1/eliza/agents?autoProvision=false
   {"agentName":"goal-mode1-cloud","agentConfig":{"character":{name:"GoalBot",...}}}
   -> {"success":true,"created":true,"source":"shared_runtime",
       "data":{"id":"bc5a003c-…","status":"running","executionTier":"shared"}}
3. POST /api/v1/eliza/agents/{id}/api/conversations/{id}/messages
   {"text":"What is the capital of Japan? One word."}
   -> {"text":"Tokyo","agentName":"goal-mode1-cloud"}   (2.5s, cloud runtime)

The agent backend started (status=running) and answered a real chat in the
cloud. Login + create + chat all use the real ethereum-wallet session.
