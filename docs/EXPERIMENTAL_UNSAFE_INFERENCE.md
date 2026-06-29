# EXPERIMENTAL — TOS-gray subscription inference (opt-in, default OFF)

> ⚠️ **This is the gray branch.** These two paths let a self-hosted Eliza agent
> run its brain on a personal **Claude Max** or **ChatGPT/Codex** subscription by
> replaying the subscription's OAuth token *as if it were a raw API key*. That is
> fast and full-functionality, but it uses the subscription in a way the
> providers' Terms reserve for their own CLI/app. **Use only on your own
> self-host, with your own account, at your own risk.** Both are **default-off**
> and gated behind an explicit env flag.
>
> The **sanctioned, develop-shippable** way to run a subscription brain is
> `@elizaos/plugin-cli-inference` (`ELIZA_CHAT_VIA_CLI=claude-sdk` / `codex-sdk`)
> — a warm Agent-SDK session that the providers permit (the monthly Agent SDK
> credit). Prefer that. These unsafe paths exist for experimentation/parity
> measurement and for operators who knowingly accept the tradeoff.

## 1. Claude stealth (`ELIZA_ENABLE_CLAUDE_STEALTH=1`)

- **What:** stashes the Claude Code subscription OAuth token in `ANTHROPIC_API_KEY`
  and installs an in-process fetch interceptor (`auth/claude-code-stealth.ts`)
  that rewrites `api.anthropic.com` calls to the Claude-Code shape (Bearer +
  oauth-beta header + `claude-cli` user-agent). `plugin-anthropic` then serves
  the whole brain with native tool-calling.
- **Wiring:** `auth/credentials.ts` (gated block) — runs sync before
  `resolvePlugins()`. An oauth-sync timer re-reads the rotated token (~8h) so the
  agent doesn't 401 after rotation. Only applies when no other planner provider
  (`ANTHROPIC_API_KEY` / `OPENAI_API_KEY` / `subscriptionProvider=openai-codex`)
  is configured — it never shadows a chosen provider.
- **Enable:** set `ELIZA_ENABLE_CLAUDE_STEALTH=1` and be logged into Claude Code
  (`claude /login`). Default off = no behavior change.

## 2. Codex unsafe (`plugin-codex-cli`, in-process)

- **What:** `plugins/plugin-codex-cli` `CodexBackend` replays the ChatGPT OAuth
  token in-process to call `chatgpt.com/backend-api/codex` directly — fast, with
  native `tools` / `responseFormat: json_schema` routing.
- **Wiring:** activated when an auth profile selects provider `codex-cli` (or
  `subscriptionProvider=openai-codex`). It reads `~/.codex/auth.json` itself and
  refreshes the OAuth token.
- **Enable:** select the `codex-cli` / `openai-codex` provider in your agent
  config.

## TOS-clean alternatives (use these in production)

| Want | Clean path |
|---|---|
| Claude brain on your Max sub | `ELIZA_CHAT_VIA_CLI=claude-sdk` (plugin-cli-inference) |
| Codex brain on your ChatGPT sub | `ELIZA_CHAT_VIA_CLI=codex-sdk` (plugin-cli-inference) |
| Metered, fully-sanctioned | Eliza Cloud inference, or a real API key |

The `claude-sdk` / `codex-sdk` warm-session backends are the sanctioned, fast,
TOS-clean way to get the same "whole brain on my subscription" result without the
token replay. This doc and these gated paths are for operators who explicitly opt
into the gray tradeoff.
