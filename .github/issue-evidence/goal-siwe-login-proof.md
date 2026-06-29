# E2E login bypass — REAL ethereum-wallet (SIWE) login (no larp)

Helper: packages/cloud/shared/src/lib/auth/siwe-test-login.ts → `siweTestLogin({ baseUrl })`

Genuine EIP-4361 handshake (no mock): GET /api/auth/siwe/nonce → sign with a
throwaway viem wallet (real secp256k1) → POST /api/auth/siwe/verify.

## Live-cloud proof (https://api.elizacloud.ai)
- wallet address : 0x9117178867AB1a3855a306C12588244cD50bbBF9 (fresh throwaway)
- isNewAccount   : true   (a real FREE account was created)
- apiKey         : eliza_…  (70 chars, real)
- login time     : 2.05s
- GET /api/v1/credits/balance  -> 200 {"balance":5}   (5 free credits granted; key authorizes real authed requests)

This confirms the user's premise: the cloud allows free accounts, and an
ethereum wallet can log in headlessly for e2e in dev + CI without a browser
wallet extension. Signature, nonce, and domain are all validated server-side.
