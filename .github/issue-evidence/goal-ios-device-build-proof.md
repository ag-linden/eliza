# Device build — iOS simulator (REAL, latest develop)

- Built from latest develop in this worktree:
    VITE_ELIZA_IOS_API_BASE=http://127.0.0.1:31337 \
    bun run --cwd packages/app build:ios:local:sim
  (after one fix: rebuild the stale iOS agent bundle via
   `bun run --cwd packages/agent build:ios-bun`)
- xcodebuild: ** BUILD SUCCEEDED ** — full local-agent variant
  (ElizaBunEngine + LlamaCpp + LlamaCppCapacitor pods linked).
- Installed + launched on booted iPhone 16 Pro sim (ai.elizaos.app, pid running).
- App renders the real onboarding mode-selector (see goal-ios-onboarding.png):
    • "Eliza Cloud"  (RECOMMENDED)  -> cloud agent / cloud inference
    • "This device"  (PRIVATE)      -> local agent + local inference
    • "Advanced"                    -> remote / custom routing
