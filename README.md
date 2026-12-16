# pi-jev

Ask [TypeSafe](https://typesafe.ai)'s **Jev** judgment model typed questions from Pi.

Jev evaluates a `state` against typed questions and returns structured,
calibrated answers that code and the agent can act on.

| Primitive | Returns |
|-----------|---------|
| `noul` | Probability the answer is yes (`0`–`1`) |
| `choice` | Highest-probability option plus the full distribution |
| `score` | Probability-weighted position across ordered levels |

## Install

Jev is an optional Pi package. To install a reproducible revision, resolve the current commit
with `git ls-remote https://github.com/DysektAI/pi-jev.git HEAD` and run
`pi install git:github.com/DysektAI/pi-jev@<commit>`.

If you also have an older `pi-extensions` package with bundled Jev, first add
`!extensions/typesafe/**` to that package's extension filters and
`!skills/jev-judgments/**` and `!skills/typesafe-ai/**` to its skill filters.
The managed AI Agent Kit profile sets these filters for you.

## Setup

Credentials resolve in this order, and the extension never ships one:

1. `typesafe` entry in `~/.pi/agent/auth.json` (machine-private, not synced):

   ```json
   { "typesafe": { "type": "api_key", "key": "tsk_..." } }
   ```

   A plain string (`{ "typesafe": "tsk_..." }`) also works.
2. `TYPESAFE_API_KEY` in the environment that launches Pi.

Restart Pi after changing either. With no credential the tool sends nothing and
reports the setup step once; `/jev` shows the current state.

| Variable | Default | Purpose |
|----------|---------|---------|
| `TYPESAFE_API_KEY` | *(none)* | Fallback for missing or command-backed (`!`) entries. Jev never executes or sends command text from `auth.json`. |
| `TYPESAFE_MODEL` | `jev-latest` | Model id or alias |
| `TYPESAFE_BASE_URL` | `https://api.typesafe.ai/v1` | Must be HTTPS, without credentials, query, or fragment |
| `TYPESAFE_AUTO` | `off` | `on` consults Jev on eligible prompts before the agent starts |
| `TYPESAFE_AUTO_THRESHOLD` | `0.5` | Minimum `noul` probability that triggers the automatic advisory |

## Usage

The agent calls the `typesafe_ask` tool. The bundled `jev-judgments` skill
teaches it when a bounded judgment helps, how to shape neutral evidence, which
primitive to ask, and how to read the probabilities.

```
typesafe_ask
  state:      "plain text, or a JSON-encoded object/array"
  questions:  [{ id, type, instructions, criteria }]
  model:      optional override
```

Limits: 1–64 questions per call, 256 KiB request, 512 KiB response, output
truncated to 50 KiB/2000 lines. Each call has a 30s deadline (8s for automatic
pre-checks) and honors cancellation.

`/jev` prints setup status without making a network request.

## Data handling

- **The tool sends what you pass it.** `state` and `questions` go to the configured
  endpoint. Do not include secrets; keep API keys server-side in applications.
- **Automatic pre-checks are opt-in.** With `TYPESAFE_AUTO=on`, eligible prompts
  (15–16,000 characters) are sent to TypeSafe for an advisory probability. This
  costs tokens and transmits prompt text, so it is off by default.
- **Errors never echo upstream bodies**, which can contain request state, and
  responses are size-capped before parsing.
- TypeSafe's [confidence](https://docs.typesafe.ai/confidence) values describe the
  answer distribution. They are evidence, not proof or authorization to act.

## Skills

`skills/jev-judgments/` is the agent-facing runtime guide for Jev: recognizing
bounded judgment opportunities, sending complete and neutral evidence, choosing
noul/choice/score, and interpreting probabilities. Invoke with
`/skill:jev-judgments`, or let the agent load it on demand.

`skills/typesafe-ai/` is the builder guide: designing TypeSafe integrations into
applications (choosing primitives, shaping state, composing fan-out) from the live
[TypeSafe docs](https://docs.typesafe.ai). Invoke with `/skill:typesafe-ai`.

## Development

Use Node 22.19.0 or later in the 22.x line, or Node 23.8.0 or later.
The Pi SDK needs the built-in Zstandard support unavailable in Node 23.0–23.7.

Pure client logic and tests live in `extensions/typesafe/`. Run `npm run verify`
for type checking and tests. Keep that module free of
`@earendil-works/*` imports. The extension is a thin Pi wrapper over it.
