# opencode-codely-auth

Codely (Tuanjie Cowork, 团结 Codely) subscriptions in [magpie](https://usemagpie.ai) and OpenCode.

Unofficial. It reads the session token Codely's desktop app keeps on this computer, exchanges it for a LiteLLM key, and signs each chat request the way Codely's CLI does.

## Install

```sh
magpie plugin add opencode-codely-auth
# or from a checkout
magpie plugin add /path/to/codely-magpie-plugin
```

Requires the Codely CLI on `PATH` (the Codely desktop app installs it). If it is elsewhere, set `CODELY_CLI` to its binary.

## Sign in

```sh
magpie plugin login codely
```

Choose **Import from Codely on this computer** (reads `~/.codely/cowork-settings.json`), or paste `ContinueAccessToken` with **Codely session token**.

## Models

Whatever the account's `/v1/models` lists; today:

- `codely/codely-basic` — Basic (DeepSeek-V4.1-Flash)
- `codely/codely-core` — Core
- `codely/codely-flash` — Flash
- `codely/codely-air` — Air
- `codely/codely-vl` — VL

## How it works

1. `GET https://codely.tuanjie.cn/api/api-token/cli-api-key` with the session token → `sk-…` LiteLLM key.
2. `GET https://codely-litellm.tuanjie.cn/v1/models`.
3. `POST https://codely-litellm.tuanjie.cn/v1/chat/completions` with:

```
X-Codely-Signature: v1.<unix-seconds>.<base64url hmac>
```

The HMAC chain matches Codely's CLI:

```
material   = HMAC-SHA256(K, "codely-signing-v1")
signingKey = HMAC-SHA256(material, cli_api_key)
signature  = base64url(HMAC-SHA256(signingKey, "v1\n<path>\n<ts>"))
```

The body's `litellm_session_id` / `metadata.session_id` must be a UUID and `metadata.litellm_conversation_id` carries the same millisecond timestamp as `<ts>`. The plugin fills all three when the client does not.

## Notes

- Not affiliated with Tuanjie / Unity China.
- The signing constant `K` is **not shipped in this repository**. The plugin reads it from the installed Codely CLI (on `PATH`, or `CODELY_CLI`), or from `CODELY_SIGNING_KEY`. If Codely rotates it, a current CLI keeps working; an old one stops.
- Using a subscription outside Codely's client may violate its terms; use an account you can afford to lose.
- The session token lasts until its JWT expiry; re-import it when it expires.
- No tokens are stored in this repository; magpie keeps the imported sign-in in its own plugin auth store.

## License

MIT
