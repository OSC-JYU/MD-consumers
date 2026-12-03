# MD-consumers
Service adapters for MessyDesk

## What are service adapters?

Service adapter is application that **consumes messages from the certain queue (topic)** of MessyDesk and connects them to actual service.

Every service has its own instance of service adapter. So if you have 6 services, then you would have 6 service adapters running also.


### example (md-tesseract with Nomad)

We want users to be able to run Tesseract for their images. Tesseract wrapper image must be built first:

    git clone https://github.com/OSC-JYU/MD-tesseract
    cd MD-tesseract
    sudo make build

MD-tesseract repository has nomad.hcl that tells how it can be run in Nomad. We provide `NOMAD_HCL_PATH` for adapter:


    cd MD-consumers
    TOPIC=md-tesseract SERVICE_TOKEN=<token> NOMAD_HCL_PATH=/absolute/path/to/MD-tesseract/nomad.hcl node src/index.mjs

This would start service container (md-tesseract) witn nomad and adapter code will register service to MessyDesk backend -> User can OCR images with Tesseract.


### External services

An external service is one that MessyDesk does not start itself: a commercial inference API, a server run by
someone else, or a service you started by hand. You still run **one consumer per service**. The consumer
needs two things: a **descriptor** (what the service does and which adapter talks to it) and the
**address** of the service.

#### Where the address is defined

The address belongs to the consumer, not to the backend: the consumer is the one that calls the service.
It is taken from the first of these that is set:

| Order | Where | Applies to |
|---|---|---|
| 1 | `DEV_URL` environment variable | every start mode |
| 2 | `provider.base_url` in the `CONFIG_JSON_PATH` file | LLM / provider-style services (see below) |
| 3 | `dev_url` in the descriptor (`service.json`) | descriptor given with `SERVICE_JSON_PATH`, no Nomad |
| 4 | `local_url` in the descriptor (`service.json`) | descriptor given with `SERVICE_JSON_PATH`, no Nomad |
| 5 | Nomad service discovery | only with `NOMAD_HCL_PATH` |

Rules:

- Give a **base URL** (`https://api.example.org`, `http://my-server:9000`). The adapter appends its own paths
  (for example `/process`). A value without `http`/`https` gets `http://` in front.
- For `CONFIG_JSON_PATH` services the OpenAI-compatible adapters use `base_url` as it is, so include the
  path the API expects (for example `https://api.openai.com/v1`).
- `DEV_URL` always wins, so one descriptor can be reused: the file says `localhost`, the container sets
  `DEV_URL=http://some-container:9000`.
- `TOPIC` must equal the descriptor `id`. The consumer registers under `TOPIC`.
- The address is not read from the backend registry. A service installed through the admin API
  (`POST /api/services/install`, `kind: "external"`, `url`) is only a registry entry; a consumer still has to
  be started with the address above to serve it.

#### Case 1: service with an HTTP API (descriptor + `SERVICE_JSON_PATH`)

Write a `service.json`; the `adapter` field names the file in `src/adapters/` that talks to the service
(`elg` for the generic `/config` + `/process` protocol, or `libretranslate`, `annif`, `paddleocr`, ...):

```json
{
  "id": "md-my-service",
  "adapter": "elg",
  "name": "My service",
  "description": "What it does",
  "location": "external",
  "local_url": "https://api.example.org",
  "supported_types": ["text"],
  "tasks": { "process": { "name": "Process", "params": {} } }
}
```

Start the consumer:

```bash
TOPIC=md-my-service SERVICE_TOKEN=<token> SERVICE_JSON_PATH=/path/to/service.json node src/index.mjs

# or keep the file as is and give the address from outside
TOPIC=md-my-service SERVICE_TOKEN=<token> SERVICE_JSON_PATH=/path/to/service.json \
  DEV_URL=http://my-server:9000 node src/index.mjs
```

Without `SERVICE_JSON_PATH` the descriptor is fetched from `<address>/config`, so then the address must be
given with `DEV_URL` and the service must serve `GET /config`.

With `DEV_URL` set (and no `NOMAD_HCL_PATH`, no `CONFIG_JSON_PATH`) the consumer waits at start-up until
`<address>/config` or `<address>/health` answers, and exits if it does not
(`REQUIRE_DEV_URL_UP`, `DEV_URL_WAIT_MAX_MS`). The address in `local_url`/`dev_url` is not checked this way.

#### Case 2: LLM providers and other direct APIs (`CONFIG_JSON_PATH`)

For APIs the consumer calls directly, one file holds the descriptor and the provider settings. The address is
`provider.base_url`:

```json
{
  "service": { "id": "md-llm-myserver", "adapter": "llm-openai", "name": "My server", "location": "external", "models": {} },
  "provider": { "base_url": "https://llm.example.org/v1", "api_key_env": "MY_LLM_API_KEY" },
  "help": "help/index.md"
}
```

```bash
CONFIG_JSON_PATH=/path/to/myserver.json SERVICE_TOKEN=<token> MY_LLM_API_KEY=... node src/index.mjs
```

Ready-made files are in the MD-llm repository (`providers/`). The key is never in the file: `api_key_env` only
names the environment variable, or `"api_key_source": "user"` in `service` asks each user for their own key.
See [wiki/environment-variables.md](wiki/environment-variables.md) and [wiki/adapters-reference.md](wiki/adapters-reference.md).

#### Help page

The user help of an external service comes from `HELP_URL`, else the descriptor's `help_url`, else its
`source_url`; with `CONFIG_JSON_PATH` from the `help` markdown file.



## Authentication

Set `SERVICE_TOKEN` to the same value as the backend's `SERVICE_TOKEN`. Every call to the backend sends
`Authorization: Bearer <SERVICE_TOKEN>`; calls made for a user (file downloads, entity linking) also send
`mail: <msg.userId>`. Without `SERVICE_TOKEN` the consumer falls back to the old `mail: local.user@localhost`
header, which the backend accepts only while its `SERVICE_AUTH_LEGACY_MAIL=true`.

## Optional environment variables

- `SERVICE_JSON_PATH`: Explicit path to service descriptor JSON (for example `../MD-hello-world/service.json`).
    - If set, this descriptor is used for registration metadata and overrides runtime `/config` metadata.
    - If not set, descriptor must be available from service `/config`.
    - Relative paths are resolved against current working directory, project root, and `/src`.
- `CONFIG_JSON_PATH`: Service descriptor plus provider settings in one file, for providers the consumer calls
  directly (LLMs). See `wiki/environment-variables.md` and the MD-llm repo for examples:
  `CONFIG_JSON_PATH=../MD-llm/providers/ollama.json SERVICE_TOKEN=... node src/index.mjs`
- `NOMAD_HCL_PATH`: Explicit path to Nomad job specification.
    - If set, consumer uses Nomad service discovery and tries to start the service via MessyDesk API.
- `HELP_URL`: Explicit URL for service help ingestion source.
    - Useful for external API services that do not provide `/help` endpoint.
    - If not set, consumer falls back to descriptor `help_url`, then descriptor `source_url`.
- `STRICT_TOPIC_ID`: Controls startup validation that `TOPIC` must match descriptor `id`.
    - Default is strict mode (`true`) and consumer exits fast on mismatch.
    - Set `STRICT_TOPIC_ID=false` only for temporary debugging.
- `REQUIRE_DEV_URL_UP`: When `DEV_URL` is set and `NOMAD_HCL_PATH` is not set, require service to be reachable before adapter startup.
    - Default is enabled (`true`).
    - Reachability check accepts runtime `/config` or healthy `/health`.
    - Set `REQUIRE_DEV_URL_UP=false` only for temporary debugging.
- `DEV_URL_WAIT_MAX_MS`: Max wait time for DEV_URL preflight (default `10000`).
- `DEV_URL_WAIT_STEP_MS`: Poll interval for DEV_URL preflight (default `1000`).
- `DEV_URL_PROBE_TIMEOUT_MS`: Request timeout per preflight probe request (default `3000`).



