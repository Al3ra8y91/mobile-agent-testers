# Xiaomi MiMo

Any Anthropic-compatible API works with the agents ([cheaper-models.md](cheaper-models.md));
this page is the MiMo setup, verified in December 2026.

## Endpoint

MiMo serves an Anthropic Messages API alongside its OpenAI one. The base URL is
per cluster — the value below is the **Token Plan `ams` cluster** (what `mimo
providers whoami` calls `xiaomi-token-plan-ams`):

| | |
|---|---|
| `llm_base_url` | `https://token-plan-ams.xiaomimimo.com/anthropic` |
| Full request path | `<llm_base_url>/v1/messages` (the Anthropic SDK appends it) |
| OpenAI twin | `https://token-plan-ams.xiaomimimo.com/v1` (not used here) |

The OpenAI route answers `GET /v1/models`; the Anthropic route answers
`POST /anthropic/v1/messages` and 404s on `/anthropic/messages`, so the base URL
must **not** carry a `/v1` suffix. Other clusters (`token-plan-cn`,
`token-plan-sgp`) and pay-as-you-go keys use their own host: take it from
`mimo providers whoami` (the `metadata.base_url`) or from the provider's
console, and swap the host into the same `/anthropic` shape.

## Key

Put the key (Token Plan key `tp-...` or a pay-as-you-go key) in the
`LLM_API_KEY` secret, like every non-Claude provider:

```bash
gh secret set LLM_API_KEY
```

It never appears in the logs.

## Model

| `model` input | Use |
|---|---|
| `mimo-v2.6-pro` | Default choice. Reads screenshots (verified on real app screens) and reasons well enough to plan taps |
| `mimo-v2.6-flash` | Cheaper and faster, for a quick pass or many phones |
| `mimo-v2.6-pro-ultraspeed` | Same as `pro` when generation speed matters more than anything else |

`mimo-v2.5-asr` / `mimo-v2.5-tts*` are audio models and do not work here.

Pass the bare model id: with `llm_base_url` set, the `model` input is sent
upstream verbatim, and `sonnet` / `haiku` / `opus` are rejected by
[llm_env.sh](../scripts/llm_env.sh).

## Run

```bash
gh workflow run agent-testers.yml -f llm_base_url=https://token-plan-ams.xiaomimimo.com/anthropic \
  -f model=mimo-v2.6-pro -f android_personas=anna -f ios_personas=none
```

One persona first: open its screenshots in the decrypted run and check that the
model saw the screen and its findings are real ([cheaper-models.md](cheaper-models.md))
before spending on more phones.

## Notes

- The agents send screenshots as Anthropic `image` blocks. `mimo-v2.6-pro` reads
  them; a model that does not would get a text placeholder and the run would be
  worthless.
- Requests go to `LLM_BASE_URL` with `ANTHROPIC_AUTH_TOKEN`; the model name is
  also used for Claude Code's small background requests, so one run is billed
  entirely to the MiMo key.
- Token Plan quota is per account: `mimo account` / the platform console shows
  what is left.
