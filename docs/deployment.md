# Deployment

Production layout:

```
Browser ──▶ client (Vercel, static) ──▶ api (Cloud Run) ──▶ ai-service (Cloud Run)
                                            │                    │
                                     Supabase Postgres ◀─────────┘ (+ Pinecone, Gemini, Equibles, Finnhub)
```

- **client** — static Vite build on Vercel.
- **api** — Docker image on Cloud Run, **request-based billing**,
  min instances 0 ([scales to zero](#min-instances)), startup CPU boost.
- **ai-service** — Docker image on Cloud Run, **instance-based billing**,
  | Min instances | 0 ([Min instances](#min-instances)) | 0 (a cold start is ~5–15 s; the client warms it once a user is signed in, never for anonymous page views) |
- **Database** — the existing Supabase project; tables are owned by the api's
  Prisma migrations.

Deploy order for a release that changes the schema: **migrations → ai-service →
api → client**. Otherwise any order works; the api tolerates a missing or cold
ai-service. The api and ai-service deploy automatically in that order on every
push to `main` ([Continuous deployment](#continuous-deployment)); Vercel
deploys the client.

## Docker images

Both Dockerfiles are multi-stage, use digest-pinned `bookworm-slim` base
images, and run as a non-root user. Build contexts are allow-listed by each
`.dockerignore`, so `.env` files never enter an image.

```bash
# from the repo root
docker build -t equity-lens-ai-service ai-service
docker build -t equity-lens-api api
docker build -t equity-lens-api-migrate --target migrate api   # migrations job

# run locally (the containers read PORT; defaults are 8000 / 3001)
docker network create el-net
docker run --rm --name el-ai --network el-net -p 8000:8000 --env-file ai-service/.env equity-lens-ai-service
docker run --rm --name el-api --network el-net -p 3001:3001 --env-file api/.env \
  -e AI_SERVICE_URL=http://el-ai:8000 equity-lens-api
curl localhost:3001/api/live && curl localhost:3001/api/health
```

| Image       | Size    | Notes                                                                                                                                                 |
| ----------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| ai-service  | ~543 MB | Python 3.12. Dependencies from `requirements.lock` with `--no-deps` (no resolver drift). Most of the size is pandas/numpy (yfinance).                 |
| api         | ~368 MB | Node 22. Built with dev dependencies; ships production dependencies and the generated Prisma client only (the Prisma CLI and TypeScript are dropped). |
| api migrate | ~703 MB | Full dev dependencies, including the Prisma CLI; run as a one-off job, never serves traffic.                                                          |

Measured locally (Docker Desktop): the ai-service container is healthy ~4 s
after start, uses ~172 MiB idle and ~202 MiB after a chat turn, and stops in
~1 s on SIGTERM; the api stops in under 1 s.

**Updating Python dependencies**: edit `ai-service/requirements.txt`, then
regenerate the lock inside the base image (Linux wheels):

```bash
cd ai-service
docker run --rm -v "$PWD/requirements.txt:/tmp/requirements.txt:ro" \
  python:3.12-slim-bookworm sh -c \
  "pip install -q -r /tmp/requirements.txt >/dev/null && pip freeze" > requirements.lock.new
# keep the 3 header comment lines from requirements.lock, then replace it
```

## Environment variables

Secrets belong in Secret Manager (Cloud Run `--set-secrets`) and Vercel's
encrypted env vars, never in an image or the repo. "Secret" below means it must
be stored that way.

### api (Cloud Run)

| Name                              | Purpose                                                                                                  | Required                         | Secret  | Production value / source                                                                                                   |
| --------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------- |
| `NODE_ENV`                        | Runtime mode                                                                                             | Yes                              | No      | `production` (set in the image)                                                                                             |
| `PORT`                            | Listen port                                                                                              | Set by Cloud Run                 | No      | Injected by Cloud Run (`8080`); do not set                                                                                  |
| `LOG_LEVEL`                       | Pino log level                                                                                           | No (`info`)                      | No      | `info`                                                                                                                      |
| `AI_SERVICE_URL`                  | ai-service base URL                                                                                      | Yes                              | No      | The ai-service Cloud Run URL, `https://equity-lens-ai-service-….run.app`                                                    |
| `AI_SERVICE_INTERNAL_TOKEN`       | Shared secret on every api → ai-service call (`X-Internal-Token`)                                        | Yes                              | **Yes** | `python -c "import secrets; print(secrets.token_urlsafe(48))"`; same value in both                                          |
| `AI_SERVICE_ID_TOKEN_AUDIENCE`    | Audience of the Google ID token sent as `Authorization: Bearer` on every ai-service call (Cloud Run IAM) | Yes in production; empty locally | No      | The ai-service's Cloud Run URL, exactly as `AI_SERVICE_URL` (`https://equity-lens-ai-service-….run.app`)                    |
| `CLIENT_ORIGIN`                   | CORS: comma-separated exact origins (no wildcards)                                                       | Yes                              | No      | `https://equitylens-research.vercel.app,http://localhost:5173` (production client, plus local dev against the deployed api) |
| `DATABASE_URL`                    | Supabase **pooled** URL (port 6543, `?pgbouncer=true`)                                                   | Yes                              | **Yes** | Supabase → Project Settings → Database → Connection string (Transaction pooler)                                             |
| `DIRECT_URL`                      | Supabase direct/session URL (port 5432), used by migrations                                              | Yes (validated at start)         | **Yes** | Supabase → Connection string (Session pooler or direct)                                                                     |
| `SUPABASE_URL`                    | Verifies user JWTs (JWKS, issuer)                                                                        | Yes                              | No      | `https://<project-ref>.supabase.co`                                                                                         |
| `SUPABASE_SERVICE_ROLE_KEY`       | Admin key (deletes auth users on account deletion)                                                       | Yes                              | **Yes** | Supabase → Project Settings → API Keys → `service_role`                                                                     |
| `CHAT_DAILY_LIMIT`                | Turns per signed-in user per UTC day                                                                     | No (`20`)                        | No      | `20`                                                                                                                        |
| `CHAT_DAILY_LIMIT_ANON`           | Turns per demo (anonymous) user per UTC day                                                              | No (`5`)                         | No      | `5`                                                                                                                         |
| `CHAT_GLOBAL_DAILY_LIMIT`         | Units across all users per UTC day (Gemini budget): a chat turn is 1, a report `REPORT_GLOBAL_WEIGHT`    | No (`60`)                        | No      | `60`                                                                                                                        |
| `CHAT_MAX_MESSAGE_CHARS`          | Max characters per message                                                                               | No (`2000`)                      | No      | `2000`                                                                                                                      |
| `CHAT_HISTORY_MESSAGES`           | Prior final answers sent as context                                                                      | No (`6`)                         | No      | `6`                                                                                                                         |
| `CHAT_HISTORY_TOKENS`             | Token budget for that context                                                                            | No (`3000`)                      | No      | `3000`                                                                                                                      |
| `CHAT_CONNECT_TIMEOUT_MS`         | Wait for the ai-service to start answering (covers a cold start)                                         | No (`30000`)                     | No      | `30000`                                                                                                                     |
| `CHAT_KEEPALIVE_MS`               | SSE keepalive comment interval during a turn                                                             | No (`10000`)                     | No      | `10000`                                                                                                                     |
| `REPORT_DAILY_LIMIT`              | Research reports a signed-in user may generate per UTC day (failed and cancelled ones count)             | No (`2`)                         | No      | `2`                                                                                                                         |
| `REPORT_GLOBAL_WEIGHT`            | Units of `CHAT_GLOBAL_DAILY_LIMIT` one report uses                                                       | No (`3`)                         | No      | `3`                                                                                                                         |
| `REPORT_REGENERATE_AFTER_DAYS`    | Age at which the current report may be regenerated                                                       | No (`7`)                         | No      | `7`                                                                                                                         |
| `REPORT_STALE_GENERATION_MINUTES` | A generation older than this is treated as dead (keep equal to the ai-service's lock window)             | No (`10`)                        | No      | `10`                                                                                                                        |
| `REPORT_CONNECT_TIMEOUT_MS`       | Wait for the ai-service to start a report (covers a cold start)                                          | No (`30000`)                     | No      | `30000`                                                                                                                     |

### ai-service (Cloud Run)

Required and production-relevant settings:

| Name                             | Purpose                                                          | Required                           | Secret  | Production value / source                   |
| -------------------------------- | ---------------------------------------------------------------- | ---------------------------------- | ------- | ------------------------------------------- |
| `PORT`                           | Listen port (read by the container's uvicorn command)            | Set by Cloud Run                   | No      | Injected (`8080`); do not set               |
| `AI_SERVICE_INTERNAL_TOKEN`      | Required on every route except `/health` (fails closed if unset) | **Yes**                            | **Yes** | Same value as the api's                     |
| `AI_SERVICE_GEMINI_API_KEY`      | Chat model and embeddings                                        | **Yes**                            | **Yes** | Google AI Studio (billing enabled)          |
| `DATABASE_URL`                   | RAG tables (pooled URL; `AI_SERVICE_DATABASE_URL` also works)    | **Yes**                            | **Yes** | Same pooled URL as the api's `DATABASE_URL` |
| `AI_SERVICE_PINECONE_API_KEY`    | Vector index and reranking                                       | **Yes**                            | **Yes** | app.pinecone.io                             |
| `AI_SERVICE_EQUIBLES_API_KEY`    | Transcripts for indexing new tickers                             | Yes (on-demand indexing)           | **Yes** | equibles.com dashboard                      |
| `AI_SERVICE_FINNHUB_API_KEY`     | Quotes (yfinance fallback) and company-name search               | Yes (name lookups degrade without) | **Yes** | finnhub.io dashboard                        |
| `AI_SERVICE_ENVIRONMENT`         | Environment label in logs and traces                             | No (`production` in the image)     | No      | `production`                                |
| `AI_SERVICE_LOG_LEVEL`           | Log level                                                        | No (`INFO`)                        | No      | `INFO`                                      |
| `AI_SERVICE_CORS_ORIGINS`        | CORS (only the api calls this service, server to server)         | No                                 | No      | Not set (server-to-server calls skip CORS)  |
| `AI_SERVICE_LANGFUSE_PUBLIC_KEY` | Tracing (off unless both keys are set)                           | No                                 | No      | Langfuse → Project Settings → API Keys      |
| `AI_SERVICE_LANGFUSE_SECRET_KEY` | Tracing                                                          | No                                 | **Yes** | Same                                        |
| `AI_SERVICE_LANGFUSE_BASE_URL`   | Langfuse host                                                    | No (`https://cloud.langfuse.com`)  | No      | Your Langfuse region URL                    |
| `AI_SERVICE_TRACE_USER_SALT`     | HMAC key for hashed user ids in traces                           | No (recommended with tracing)      | **Yes** | Any random string; keep it stable           |

Research report settings (all optional): the models,
`AI_SERVICE_REPORT_TRANSCRIPT_MODEL` (`google_genai:gemini-3.8-flash`),
`AI_SERVICE_REPORT_MARKET_MODEL` (`google_genai:gemini-3.5-flash-lite`) and
`AI_SERVICE_REPORT_WRITER_MODEL` (`google_genai:gemini-3.8-flash`), which
replace the earlier shared `AI_SERVICE_REPORT_RESEARCH_MODEL`;
`AI_SERVICE_REPORT_THINKING_LEVEL`, the per-agent step limits
(`AI_SERVICE_REPORT_TRANSCRIPT_MAX_MODEL_CALLS` 5 / `..._TOOL_CALLS` 2,
`AI_SERVICE_REPORT_MARKET_MAX_MODEL_CALLS` 3 / `..._TOOL_CALLS` 3), output caps
(`AI_SERVICE_REPORT_TRANSCRIPT_MAX_OUTPUT_TOKENS` 4096,
`AI_SERVICE_REPORT_MARKET_MAX_OUTPUT_TOKENS` 2048,
`AI_SERVICE_REPORT_WRITER_MAX_OUTPUT_TOKENS` 8192),
`AI_SERVICE_REPORT_WRITER_MAX_PASSAGES` (24),
`AI_SERVICE_REPORT_TIMEOUT_SECONDS` (240),
`AI_SERVICE_REPORT_LOCK_STALE_MINUTES` (10, keep equal to the api's
`REPORT_STALE_GENERATION_MINUTES`) and
`AI_SERVICE_REPORT_FRESHNESS_TIMEOUT_SECONDS` (60, how long Generate waits for
the check for a newer earnings call before using what is indexed). Reports use the same Gemini key; no new
secret.

Tuning settings are all optional. Every setting and its default is in
`ai-service/app/config.py`; `ai-service/.env.example` documents the common
ones. Two of them spend Equibles quota (100 requests per UTC day):
`AI_SERVICE_RAG_DAILY_INGESTION_CAP` (8 new tickers, ~5 requests each) and
`AI_SERVICE_RAG_DAILY_REFRESH_CAP` (3 freshness refreshes, 1–2 requests each,
plus 1 request per daily freshness check of a stale ticker that is searched). `AI_SERVICE_APP_NAME`, `AI_SERVICE_HOST` and `AI_SERVICE_PORT` aren't
used by the container (uvicorn's flags and `PORT` decide).

### client (Vercel)

All are build-time (Vite inlines them), so **redeploy after changing one**.
None is secret: they end up in the browser bundle by design.

| Name                            | Purpose              | Required                                        | Production value / source                                |
| ------------------------------- | -------------------- | ----------------------------------------------- | -------------------------------------------------------- |
| `VITE_API_URL`                  | api base URL         | **Yes** (falls back to `http://localhost:3001`) | The api Cloud Run URL, no trailing slash                 |
| `VITE_SUPABASE_URL`             | Supabase project URL | Yes                                             | `https://<project-ref>.supabase.co`                      |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase public key  | Yes                                             | Supabase → API Keys → publishable (never `service_role`) |

## Cloud Run

**Region**: `us-east4` (Northern Virginia) for both services. It's the closest
Google region to Pinecone (AWS `us-east-1`) and ~10–15 ms from the Supabase
database (AWS `ca-central-1`, Montréal). `northamerica-northeast1` (Montréal) is
closest to the database but priced higher. Keep both services in the same
region.

| Setting               | api                                                                                    | ai-service                                                                                                                                                                                                                           |
| --------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Billing               | **Request-based** (CPU only during requests)                                           | **Instance-based** (CPU always allocated while an instance runs)                                                                                                                                                                     |
| Why                   | Pure request/response; idle costs nothing                                              | Background work after a response: on-demand ingestion, trace export                                                                                                                                                                  |
| CPU / memory          | 1 vCPU / 512 MiB                                                                       | 1 vCPU / 1 GiB (measured ~200 MiB; headroom for ingestion and bursts)                                                                                                                                                                |
| Min instances         | 1 while GCP credits last, then 0 ([Min instances](#min-instances))                     | 1 while GCP credits last, then 0 (a cold start is ~5–15 s; the client warms it once a user is signed in, never for anonymous page views)                                                                                             |
| Max instances         | 2 (cost cap)                                                                           | 1 (cost cap; one instance handles this traffic)                                                                                                                                                                                      |
| Concurrency           | 80                                                                                     | 20 (one async worker; chat turns are I/O-bound)                                                                                                                                                                                      |
| Request timeout       | 600 s (chat streams are one long request)                                              | 600 s                                                                                                                                                                                                                                |
| Startup CPU boost     | **On** (shorter cold starts; only adds CPU while an instance starts)                   | **On** (import-heavy startup)                                                                                                                                                                                                        |
| Startup probe         | HTTP `GET /api/live` (port 8080)                                                       | HTTP `GET /health` (port 8080), period 2 s, failure threshold 30                                                                                                                                                                     |
| Liveness probe        | HTTP `GET /api/live`                                                                   | HTTP `GET /health`                                                                                                                                                                                                                   |
| Service account       | Dedicated `equity-lens-api@PROJECT.iam.gserviceaccount.com`                            | Dedicated `equity-lens-ai-service@PROJECT.iam.gserviceaccount.com`                                                                                                                                                                   |
| Ingress / auth        | All; allow unauthenticated (`--allow-unauthenticated`; it authenticates users itself)  | All; **require authentication** (`--no-allow-unauthenticated`). Only the api's service account has `roles/run.invoker`. Every route but `/health` also requires `X-Internal-Token` (defense in depth)                                |
| Execution environment | Default (gen2)                                                                         | Default (gen2)                                                                                                                                                                                                                       |
| Secrets               | `AI_SERVICE_INTERNAL_TOKEN`, `DATABASE_URL`, `DIRECT_URL`, `SUPABASE_SERVICE_ROLE_KEY` | `AI_SERVICE_INTERNAL_TOKEN`, `AI_SERVICE_GEMINI_API_KEY`, `DATABASE_URL`, `AI_SERVICE_PINECONE_API_KEY`, `AI_SERVICE_EQUIBLES_API_KEY`, `AI_SERVICE_FINNHUB_API_KEY`, `AI_SERVICE_LANGFUSE_SECRET_KEY`, `AI_SERVICE_TRACE_USER_SALT` |

Never use `/api/health` as the api's health check: it returns `503` whenever the
ai-service is asleep, which would fail deploys and restart healthy instances.
It's for checking both hops by hand.

With instance-based billing and min instances 0, the ai-service bills for each
instance from start until Cloud Run scales it in after it has been idle (up to
about 15 minutes). The max-instances cap of 1 bounds the cost. With min
instances 1 it bills around the clock.

Only the api can start it: Cloud Run rejects any request without a valid ID
token for the api's service account before an instance is started. The api
calls the ai-service only for signed-in users (real or anonymous demo): chat,
quotes, transcript search, warm-up (once per minute per user) and the
ai-service part of `/api/health`. Anonymous traffic never reaches it.

**How the api authenticates** (`api/src/services/idToken.ts`): with
`AI_SERVICE_ID_TOKEN_AUDIENCE` set, the api gets a Google ID token for that
audience from the Cloud Run metadata server (google-auth-library), reuses it
until 5 minutes before it expires, and sends it as `Authorization: Bearer` on
every ai-service request, including chat streams and warm-ups. The internal
token travels separately as `X-Internal-Token` and the ai-service keeps
checking it. If a token can't be fetched, the user sees the usual "The AI
analyst is unavailable right now" message. Locally the variable is empty and
no token is fetched. Cloud Run's startup and liveness probes don't need a token.

Shutdown: Cloud Run sends SIGTERM and kills the instance ~10 s later. The api
stops accepting connections and exits within 8 s. The ai-service drains open
requests for 3 s (`--timeout-graceful-shutdown 3`), stops background ingestion
(3 s), and flushes traces (2 s). An interrupted ingestion job is left as
`indexing` and is reclaimed after 30 minutes (`AI_SERVICE_RAG_STALE_JOB_MINUTES`).

### Min instances

**Min instances is 0 for both services.** They scale to zero when idle, so the
first request after an idle period waits for a cold start; the warm-up and
cold-start handling ([below](#cold-starts-and-warm-up)) cover that. Startup CPU
boost stays on for both. It was 1 (always warm) until the GCP credits expired
in December 2026.

CD sets both on every deploy (`MIN_INSTANCES` in `.github/workflows/deploy.yml`,
applied by `.github/scripts/deploy-service.sh` with `--min-instances` and
`--cpu-boost`). A change to either file redeploys both services.

**To keep them warm again**, change `MIN_INSTANCES: 0` to `MIN_INSTANCES: 1`
in `.github/workflows/deploy.yml` and merge it into `main`. The ai-service is
then billed around the clock (instance-based billing); the idle api instance is
billed at Cloud Run's lower idle rate.

### First deployment, step by step

This is the sequence used for the first production deploy. Later deploys only
change the image and go through [continuous deployment](#continuous-deployment).
Replace `PROJECT` with the project id and `TAG` with the git SHA being
deployed. Every command takes `--project PROJECT`; it's omitted below for
readability.

**1. Enable the APIs**

```bash
gcloud services enable run.googleapis.com artifactregistry.googleapis.com \
  secretmanager.googleapis.com iam.googleapis.com
```

**2. Artifact Registry repo, cleanup policy, Docker login**

```bash
gcloud artifacts repositories create equity-lens --repository-format=docker \
  --location=us-east4 --description="Equity Lens images"
gcloud artifacts repositories set-cleanup-policies equity-lens --location=us-east4 \
  --policy=cleanup-policy.json --no-dry-run
gcloud auth configure-docker us-east4-docker.pkg.dev --quiet
```

`cleanup-policy.json` keeps the 2 most recent images per package (the
running revision and one to roll back to) and deletes everything else,
untagged images included. Keep rules always win over delete rules, and
Artifact Registry applies the policy periodically, not on every push.

```json
[
  {
    "name": "delete-untagged",
    "action": { "type": "Delete" },
    "condition": { "tagState": "UNTAGGED" }
  },
  {
    "name": "delete-old-versions",
    "action": { "type": "Delete" },
    "condition": { "tagState": "ANY" }
  },
  {
    "name": "keep-2-most-recent",
    "action": { "type": "Keep" },
    "mostRecentVersions": { "keepCount": 2 }
  }
]
```

`docker push` calls the `docker-credential-gcloud` helper from the Cloud SDK's
`bin` directory, so that directory must be on `PATH` in the shell that pushes
(open a new terminal after installing the SDK).

**3. One service account per service** (no project-level roles)

```bash
gcloud iam service-accounts create equity-lens-api --display-name="Equity Lens api (Cloud Run)"
gcloud iam service-accounts create equity-lens-ai-service --display-name="Equity Lens ai-service (Cloud Run)"
```

**4. Secrets**, each readable only by the service(s) that need it. Create
every secret from a temporary file and delete the file afterwards, so values
never appear in shell history or output:

```bash
gcloud secrets create NAME --replication-policy=automatic --data-file=TMPFILE
gcloud secrets add-iam-policy-binding NAME \
  --member=serviceAccount:SA@PROJECT.iam.gserviceaccount.com \
  --role=roles/secretmanager.secretAccessor
```

| Secret                      | Value                                                         | Readable by     |
| --------------------------- | ------------------------------------------------------------- | --------------- |
| `internal-token`            | New random value for production (`secrets.token_urlsafe(48)`) | api, ai-service |
| `database-url`              | Supabase pooled URL (the same value both services use)        | api, ai-service |
| `direct-url`                | Supabase session/direct URL                                   | api             |
| `supabase-service-role-key` | Supabase `service_role` key                                   | api             |
| `gemini-api-key`            | Gemini API key                                                | ai-service      |
| `pinecone-api-key`          | Pinecone API key                                              | ai-service      |
| `equibles-api-key`          | Equibles API key                                              | ai-service      |
| `finnhub-api-key`           | Finnhub API key                                               | ai-service      |
| `langfuse-secret-key`       | Langfuse secret key                                           | ai-service      |
| `trace-user-salt`           | HMAC key for hashed user ids in traces                        | ai-service      |

**5. Build and push the images**

```bash
IMG=us-east4-docker.pkg.dev/PROJECT/equity-lens
docker build --provenance=false --sbom=false -t $IMG/ai-service:TAG ai-service
docker build --provenance=false --sbom=false -t $IMG/api:TAG api
docker push $IMG/ai-service:TAG
docker push $IMG/api:TAG
```

`--provenance=false --sbom=false` pushes a single image manifest instead of an
index with attestations, which the "delete untagged" cleanup rule would treat as
clutter.

**6. Deploy the ai-service (private) and let only the api invoke it**

Non-secret settings go in a temporary `--env-vars-file` (YAML `KEY: "value"`
lines): `AI_SERVICE_ENVIRONMENT: "production"`,
`AI_SERVICE_LANGFUSE_PUBLIC_KEY`, `AI_SERVICE_LANGFUSE_BASE_URL`.

```bash
gcloud run deploy equity-lens-ai-service --image $IMG/ai-service:TAG --region us-east4 \
  --service-account equity-lens-ai-service@PROJECT.iam.gserviceaccount.com \
  --no-allow-unauthenticated --no-cpu-throttling --cpu-boost --cpu 1 --memory 1Gi \
  --min-instances 0 --max-instances 1 --concurrency 20 --timeout 600 \
  --execution-environment gen2 --env-vars-file ai-env.yaml \
  --set-secrets AI_SERVICE_INTERNAL_TOKEN=internal-token:latest,DATABASE_URL=database-url:latest,AI_SERVICE_GEMINI_API_KEY=gemini-api-key:latest,AI_SERVICE_PINECONE_API_KEY=pinecone-api-key:latest,AI_SERVICE_EQUIBLES_API_KEY=equibles-api-key:latest,AI_SERVICE_FINNHUB_API_KEY=finnhub-api-key:latest,AI_SERVICE_LANGFUSE_SECRET_KEY=langfuse-secret-key:latest,AI_SERVICE_TRACE_USER_SALT=trace-user-salt:latest \
  --startup-probe=httpGet.path=/health,periodSeconds=2,timeoutSeconds=2,failureThreshold=30 \
  --liveness-probe=httpGet.path=/health,periodSeconds=30,timeoutSeconds=5,failureThreshold=3

gcloud run services add-iam-policy-binding equity-lens-ai-service --region us-east4 \
  --member=serviceAccount:equity-lens-api@PROJECT.iam.gserviceaccount.com \
  --role=roles/run.invoker
```

Cloud Run gives each service two URLs (`https://SERVICE-PROJECTNUMBER.REGION.run.app`
and a hash-based `…a.run.app`); either works as the ID-token audience. Use the
project-number URL for both `AI_SERVICE_URL` and `AI_SERVICE_ID_TOKEN_AUDIENCE`.
The probes need no token: Cloud Run runs them inside the instance.

**7. Deploy the api (public)**

`api-env.yaml`: `NODE_ENV: "production"`, `AI_SERVICE_URL` and
`AI_SERVICE_ID_TOKEN_AUDIENCE` (both the ai-service URL), `CLIENT_ORIGIN`,
`SUPABASE_URL`.

**Production client origin**: the client is served from
`https://equitylens-research.vercel.app`, so the api runs with
`CLIENT_ORIGIN=https://equitylens-research.vercel.app,http://localhost:5173`. To
change only this variable on the running service, use a flags file. The comma
in the value would otherwise split `--update-env-vars`, and on Windows `cmd.exe`
strips gcloud's `^DELIM^` escape:

```yaml
# client-origin-flags.yaml
--update-env-vars:
  CLIENT_ORIGIN: "https://equitylens-research.vercel.app,http://localhost:5173"
```

```bash
gcloud run services update equity-lens-api --region us-east4 --flags-file client-origin-flags.yaml
```

Check it with a preflight from each origin. An allowed origin gets
`Access-Control-Allow-Origin` echoed back; any other origin gets no
`Access-Control-Allow-Origin` header (the preflight still answers `204`), so
the browser blocks it:

```bash
curl -s -D - -o /dev/null -X OPTIONS https://API_URL/api/holdings \
  -H "Origin: https://equitylens-research.vercel.app" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: authorization,content-type"
```

```bash
gcloud run deploy equity-lens-api --image $IMG/api:TAG --region us-east4 \
  --service-account equity-lens-api@PROJECT.iam.gserviceaccount.com \
  --allow-unauthenticated --cpu-throttling --cpu-boost --cpu 1 --memory 512Mi \
  --min-instances 0 --max-instances 2 --concurrency 80 --timeout 600 \
  --execution-environment gen2 --env-vars-file api-env.yaml \
  --set-secrets AI_SERVICE_INTERNAL_TOKEN=internal-token:latest,DATABASE_URL=database-url:latest,DIRECT_URL=direct-url:latest,SUPABASE_SERVICE_ROLE_KEY=supabase-service-role-key:latest \
  --startup-probe=httpGet.path=/api/live,periodSeconds=2,timeoutSeconds=2,failureThreshold=15 \
  --liveness-probe=httpGet.path=/api/live,periodSeconds=30,timeoutSeconds=5,failureThreshold=3
```

Startup CPU boost is on for the api too (gcloud's default for new services).
The api starts quickly anyway, but with min instances 0 the first request after
an idle period waits for a cold start, and the boost only adds CPU while an
instance starts, so it shortens that wait for very little cost.

**8. Verify**

```bash
curl -s -o /dev/null -w "%{http_code}" https://API_URL/api/live   # 200
curl -s -o /dev/null -w "%{http_code}" https://AI_URL/health      # 403: Google rejects it
curl -s https://API_URL/api/health                                # api status only
```

With a signed-in (or anonymous demo) user's access token, `/api/health` also
returns `"aiService": {"status": "ok", "environment": "production"}`, which
proves the ID token, the invoker binding and the internal token work together.

Check that nothing else can invoke the ai-service: `gcloud run services
get-iam-policy equity-lens-ai-service --region us-east4` should list
`roles/run.invoker` for the api's service account only (no `allUsers`).

## Continuous deployment

`.github/workflows/deploy.yml` deploys the api and ai-service to Cloud Run
with GitHub Actions. It signs in through Workload Identity Federation, so no
service account key exists anywhere.

### How it works

- **Trigger**: when the `CI` workflow finishes successfully for a push to
  `main` (`workflow_run`), or by hand (below). It deploys the commit CI tested.
  Deploys never overlap: a newer run waits for the running one
  (`concurrency: deploy-cloud-run`, no cancelling).
- **What gets deployed**: each service is compared with the commit it is
  running (its image tag is the commit SHA). A service deploys only if its
  folder (`api/` or `ai-service/`) changed since then, so commits whose CI run
  was cancelled or whose deploy failed are picked up by the next run. A change
  to `.github/workflows/deploy.yml` or `.github/scripts/deploy-service.sh`
  redeploys both. A run for a commit older than the one deployed does nothing,
  so production never goes backwards. Docs-only changes deploy nothing.
- **Order**: backup → migrations → ai-service → api → verify. A failed step
  stops everything after it.
- **Backup first**: if `api/prisma/migrations/` changed, the
  [Backup](#backups-and-restore) workflow runs first and uploads a full
  database dump to `pre-migrate/` (plus the vectors if the index changed since
  the latest export). If it fails, nothing is migrated or deployed; deploys
  need a successful migration whenever migrations changed.
- **Migrations**: if `api/prisma/migrations/` changed, the workflow builds the
  `migrate` target (`api-migrate:<sha>`), points the `equity-lens-migrate`
  Cloud Run job at it and runs it with `--wait` (`prisma migrate deploy`). If
  the job fails, nothing is deployed.
- **Deploy**: `docker build --provenance=false --sbom=false`, tag
  `<service>:<full commit sha>`, push, then `gcloud run services update
SERVICE --image … --min-instances $MIN_INSTANCES --cpu-boost`. Only the image,
  min instances and startup CPU boost are set; every other setting, env var,
  secret, probe and IAM binding stays as it is. gcloud waits until the new revision
  passes its startup probe. If traffic was pinned to an older revision (a
  rollback), the workflow sends 100% to the new one and logs a warning.
- **Verify**: `GET /api/live` must return `200` (with retries) or the run
  fails. The new revision names are printed in the log and the run summary.

The job summary shows the deploy plan (running commit and decision per
target) and the new revisions.

### Roll back

Each deploy creates a new revision; rolling back sends traffic to an earlier
one without rebuilding anything:

```bash
gcloud run revisions list --service equity-lens-api --region us-east4 --limit 5
gcloud run services update-traffic equity-lens-api --region us-east4 \
  --to-revisions equity-lens-api-00012-abc=100
```

Same for `equity-lens-ai-service`. This pins traffic to that revision; the
next deploy from `main` (the fix) unpins it and serves the new revision. To
undo the rollback without a new deploy, use `--to-latest`.

- Migrations are not rolled back, so keep schema changes backward compatible
  with the previous revision (add first, remove in a later release).
- The Artifact Registry cleanup policy keeps the 2 most recent images per
  package, so the previous revision can always be rolled back to. Older
  revisions may no longer be able to start new instances.

### Run it by hand

GitHub → **Actions** → **Deploy** → **Run workflow**, branch `main`, and pick
`services`: `changed` (default, same detection as above), `ai-service`, `api`
or `both` (redeploys even if nothing changed). Or from a terminal:

```bash
gh workflow run deploy.yml --ref main -f services=both
```

Pending migrations always run first. Runs from any other branch are refused.

### One-time setup

Already done for production; kept here so it can be recreated. `PROJECT` and
`PROJECT_NUMBER` come from `gcloud projects describe PROJECT`; `REPO_ID` and
`OWNER_ID` are the numeric ids from
`https://api.github.com/repos/NMalpani17/equity-lens` (`.id`, `.owner.id`).
`DEPLOYER` is `equity-lens-deployer@PROJECT.iam.gserviceaccount.com`.

```bash
gcloud services enable iamcredentials.googleapis.com sts.googleapis.com
gcloud iam service-accounts create equity-lens-deployer --display-name="Equity Lens CD (GitHub Actions)"

# GitHub OIDC: only this repo, only main, only deploy.yml
gcloud iam workload-identity-pools create github --location=global --display-name="GitHub Actions"
gcloud iam workload-identity-pools providers create-oidc equity-lens --location=global \
  --workload-identity-pool=github --display-name="NMalpani17/equity-lens" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.repository_id=assertion.repository_id,attribute.ref=assertion.ref,attribute.workflow_ref=assertion.workflow_ref" \
  --attribute-condition="assertion.repository_id == 'REPO_ID' && assertion.repository_owner_id == 'OWNER_ID' && assertion.ref == 'refs/heads/main' && assertion.workflow_ref == 'NMalpani17/equity-lens/.github/workflows/deploy.yml@refs/heads/main'"
gcloud iam service-accounts add-iam-policy-binding DEPLOYER --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository_id/REPO_ID"

# Least privilege, each on one resource (no project-level roles)
gcloud artifacts repositories add-iam-policy-binding equity-lens --location=us-east4 \
  --member=serviceAccount:DEPLOYER --role=roles/artifactregistry.writer
gcloud run services add-iam-policy-binding equity-lens-api --region us-east4 \
  --member=serviceAccount:DEPLOYER --role=roles/run.developer
gcloud run services add-iam-policy-binding equity-lens-ai-service --region us-east4 \
  --member=serviceAccount:DEPLOYER --role=roles/run.developer
gcloud iam service-accounts add-iam-policy-binding equity-lens-api@PROJECT.iam.gserviceaccount.com \
  --member=serviceAccount:DEPLOYER --role=roles/iam.serviceAccountUser
gcloud iam service-accounts add-iam-policy-binding equity-lens-ai-service@PROJECT.iam.gserviceaccount.com \
  --member=serviceAccount:DEPLOYER --role=roles/iam.serviceAccountUser

# Migration job: runs as the api's service account (already reads both URLs).
# The placeholder image is replaced on the first run that migrates.
gcloud run jobs create equity-lens-migrate --region us-east4 \
  --image us-docker.pkg.dev/cloudrun/container/job:latest \
  --service-account equity-lens-api@PROJECT.iam.gserviceaccount.com \
  --set-secrets DATABASE_URL=database-url:latest,DIRECT_URL=direct-url:latest \
  --max-retries 0 --task-timeout 10m
gcloud run jobs add-iam-policy-binding equity-lens-migrate --region us-east4 \
  --member=serviceAccount:DEPLOYER --role=roles/run.developer
```

`roles/run.developer` can update a service or job but not change its IAM
policy, so the workflow can't make the ai-service public. Then add three
repository **variables** (Settings → Secrets and variables → Actions →
Variables; they're identifiers, not secrets):

| Variable           | Value                                                                                         |
| ------------------ | --------------------------------------------------------------------------------------------- |
| `GCP_PROJECT_ID`   | `PROJECT`                                                                                     |
| `GCP_WIF_PROVIDER` | `projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github/providers/equity-lens` |
| `GCP_DEPLOYER_SA`  | `equity-lens-deployer@PROJECT.iam.gserviceaccount.com`                                        |

## Backups and restore

There is one environment, Supabase's Free plan has no backups, and Pinecone
Starter has none either, so `.github/workflows/backup.yml` keeps off-site
copies in Cloud Storage. On 2026-10-06 a Prisma shadow-database command wiped
the production `public` schema with no backup to restore; this exists so that
can't happen again.

### What is backed up, and when

| What                        | How                                                                                                  | Size today |
| --------------------------- | ---------------------------------------------------------------------------------------------------- | ---------- |
| Database: `public` + `auth` | `.github/scripts/backup-db.sh`: `pg_dump` 17, custom format, plus exact row counts (`db-counts.tsv`) | ~130 KB    |
| Pinecone: every namespace   | `python -m scripts.pinecone_backup export` **when the index changed** (below): gzipped JSONL         | ~31 MB     |
| `manifest.json`             | commit, reason, run URL, row and vector counts, SHA-256 of every file, `pinecone` (below)            | –          |

- **Daily** at 07:00 UTC → `gs://equity-lens-backups-0755818341/daily/YYYY/MM/DD/<timestamp>/`
- **Before every migration**: Deploy calls the same workflow first →
  `pre-migrate/<timestamp>-<sha>/`. If the backup fails, the migration and
  every deploy that needs it are skipped.
- **By hand**: GitHub → Actions → **Backup** → Run workflow (branch `main`) →
  `manual/<timestamp>-<sha>/`. Tick **force** to export the vectors even if
  the index is unchanged (do this after writing to the production index by
  hand, e.g. in the Pinecone console or with `restore --allow-nonempty`).

The workflow fails (and GitHub emails you) if a dump isn't readable, the dump
is missing a table, a vector can't be fetched, the exported vector count
doesn't match the index stats, or an upload is incomplete. A failed vector
export still uploads the database dump first (and drops the partial export),
then fails the run.

### Vectors: exported only when the index changed

Exporting reads every vector, and reads count against Pinecone Starter's
monthly read limit (1 GB). Exporting the whole index daily (~36 MB each time)
used it up after ~28 days in October 2026, and Pinecone then blocked every
read until the month reset, so transcript search in chat and reports failed.
Because the vector export ran before the upload, those days' database dumps
weren't uploaded either.

Now each run first compares a **fingerprint** that reads no vectors with the
one saved in the latest export's `pinecone/manifest.json`:

- `describe_index_stats`: vector count per namespace, and the index's
  dimension and metric (a response of under 1 KB);
- the ingestion watermark in Postgres (`RagRepository.index_watermark`, a
  read-only transaction): job and ticker counts, jobs in flight, and the
  latest `rag_ingestion_jobs.created_at` / `started_at` / `finished_at` and
  `rag_tickers.updated_at` / `indexed_at`.

It exports when the fingerprint differs, when the latest export is 7 days old
(`PINECONE_MAX_AGE_DAYS`), when there is no earlier export (or it predates
fingerprints), or when forced. Otherwise it skips the export. Either way the
backup's `manifest.json` has a `pinecone` block: whether vectors were
exported, why, the bytes read, and `latest_export`, the folder holding the
most recent valid vector export (this backup's own, or an earlier one).

**Why a change can't be missed.** Every write to the index goes through
`IngestionPipeline`, and only inside an ingestion job (on-demand, refresh and
seed jobs, and `eval_rag --build-plain`, which records an `eval_plain` job).
The claim sets `created_at` before anything is written; completing, failing
or expiring the job sets `finished_at` after. Re-indexing a ticker with the
same number of chunks keeps the vector count but still moves those
timestamps. The fingerprint is taken before the export reads anything, so a
write that finishes during an export shows up as a change the next day.
Deletes or additions made outside the app change the counts.

**What it can't see**, and what covers it: a same-count edit made outside the
app (the Pinecone console, a manual restore into production) or a worker
killed mid-write and never reclaimed. The 7-day export covers both, and keeps
the latest export far inside the bucket's 90-day lifecycle. Run the workflow
with **force** after any manual write. A job that writes nothing (a ticker
that fails before indexing) also moves the watermark; that costs one extra
export, never a missed one.

**Monthly budget.** Each export's manifest records `bytes_read` (per
namespace and in total: the listed IDs plus each fetched vector as JSON,
which approximates Pinecone's meter; compare with the console's usage after
the first export) and the month-to-date total. If another export (estimated
as the size of the last one) would take this month's export reads past
`PINECONE_BUDGET_MB` (600 MB, leaving the rest for searches), the run keeps
the latest export, adds a warning to the run, and still succeeds. The vectors
can always be rebuilt from `rag_transcripts` in the database backup
(re-embedding costs Gemini credit, no Equibles quota).

**Expected egress** at today's size (~36 MB an export):

| Month                                                    | Exports             | Reads       |
| -------------------------------------------------------- | ------------------- | ----------- |
| Quiet: no ingestion, only the weekly export              | 4–5                 | ~150–180 MB |
| Earnings season: 5–10 days with refreshes or new tickers | ~9–14               | ~320–500 MB |
| Worst case: the index changes every day                  | stops at the budget | ≤ 600 MB    |

Each new ticker adds roughly 2–3 MB to an export.

### Bucket and identity

| Setting                 | Value                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| Bucket                  | `gs://equity-lens-backups-0755818341`, `us-east4`, uniform access, public access prevention   |
| Retention policy        | 30 days, **unlocked** (nothing, not even an owner, can delete an object younger than 30 days) |
| Versioning, soft delete | On; soft delete 7 days                                                                        |
| Lifecycle               | Delete live objects at 90 days, noncurrent versions 7 days after they become noncurrent       |
| Writer                  | `equity-lens-backup@PROJECT.iam.gserviceaccount.com`                                          |

The backup service account can only read the `direct-url` and
`pinecone-api-key` secrets and create and list objects in this bucket
(`roles/storage.objectCreator` + `objectViewer`): it can't delete or
overwrite anything. It signs in through its own Workload Identity provider,
`equity-lens-backup`, which accepts only `backup.yml` on `main`
(`job_workflow_ref`, so it also works when Deploy calls it). That provider maps
only `google.subject` and `attribute.job_workflow_ref`, not `repository_id`,
which the deployer trusts, so a backup job can never act as the deployer.

Locking the retention policy (`gcloud storage buckets update BUCKET
--lock-retention-period`) is irreversible; leave it unlocked unless you need
compliance-grade immutability.

Recreate the setup (owner access; `PROJECT_NUMBER` from `gcloud projects
describe PROJECT`; `REPO_ID`/`OWNER_ID` as in [One-time setup](#one-time-setup)):

```bash
B=gs://equity-lens-backups-PROJECTSUFFIX
SA=equity-lens-backup@PROJECT.iam.gserviceaccount.com
gcloud storage buckets create $B --location=us-east4 --default-storage-class=STANDARD \
  --uniform-bucket-level-access --public-access-prevention --retention-period=30d
cat >lifecycle.json <<'EOF'
{"rule": [{"action": {"type": "Delete"}, "condition": {"age": 90, "isLive": true}},
          {"action": {"type": "Delete"}, "condition": {"daysSinceNoncurrentTime": 7}}]}
EOF
gcloud storage buckets update $B --versioning --lifecycle-file=lifecycle.json
gcloud iam service-accounts create equity-lens-backup --display-name="Equity Lens backups (GitHub Actions)"
gcloud storage buckets add-iam-policy-binding $B --member=serviceAccount:$SA --role=roles/storage.objectCreator
gcloud storage buckets add-iam-policy-binding $B --member=serviceAccount:$SA --role=roles/storage.objectViewer
for s in direct-url pinecone-api-key; do
  gcloud secrets add-iam-policy-binding $s --member=serviceAccount:$SA --role=roles/secretmanager.secretAccessor
done
gcloud iam workload-identity-pools providers create-oidc equity-lens-backup --location=global \
  --workload-identity-pool=github --display-name="GitHub Actions: backup.yml" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.job_workflow_ref=assertion.job_workflow_ref" \
  --attribute-condition="assertion.repository_id == 'REPO_ID' && assertion.repository_owner_id == 'OWNER_ID' && assertion.ref == 'refs/heads/main' && assertion.job_workflow_ref == 'NMalpani17/equity-lens/.github/workflows/backup.yml@refs/heads/main'"
gcloud iam service-accounts add-iam-policy-binding $SA --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.job_workflow_ref/NMalpani17/equity-lens/.github/workflows/backup.yml@refs/heads/main"
```

Repository **variables** (Settings → Secrets and variables → Actions →
Variables), next to the deploy ones:

| Variable                  | Value                                                                                                |
| ------------------------- | ---------------------------------------------------------------------------------------------------- |
| `GCP_BACKUP_WIF_PROVIDER` | `projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github/providers/equity-lens-backup` |
| `GCP_BACKUP_SA`           | `equity-lens-backup@PROJECT.iam.gserviceaccount.com`                                                 |
| `BACKUP_BUCKET`           | `equity-lens-backups-PROJECTSUFFIX` (no `gs://`)                                                     |

### Restore the database

Restores go into an **empty** database. `restore-db.sh` refuses any host but
localhost unless you pass `--allow-remote`, refuses a target that already has
tables in `public`/`auth`, restores without owners or grants, and fails unless
every table's row count matches `db-counts.tsv`. Never point it at the
production database.

The dump holds only `public` and `auth`, so the extensions the schema uses
(Supabase keeps them in the `extensions` schema: `pg_trgm` for the trigram
indexes, `pgcrypto`, `uuid-ossp`) aren't in it. As Supabase advises for any
restore, they're enabled on the target first: `restore-db.sh` runs
`.github/scripts/db-extensions.sql` before `pg_restore`. The file is
idempotent and lists every extension a migration creates (a test enforces
it).

```bash
# 1. Download a backup (check manifest.json for its time, commit and counts).
gcloud storage ls gs://equity-lens-backups-0755818341/daily/2026/10/
gcloud storage cp --recursive gs://equity-lens-backups-0755818341/daily/2026/10/08/<stamp> ./restore

# 2. A local Postgres 17 to restore into (Docker; pg_dump/psql 17 inside it).
docker run -d --name el-restore -e POSTGRES_PASSWORD=postgres postgres:17
docker run --rm --network container:el-restore \
  -v "$PWD/restore:/backup:ro" -v "$PWD/.github/scripts:/s:ro" postgres:17 \
  bash /s/restore-db.sh /backup/db postgresql://postgres:postgres@localhost:5432/postgres
# -> "Restored 37 tables; every row count matches the backup."
```

Tested on 2026-10-07 against a production dump (37 tables including the real
`auth` schema, 36 users, 13 tickers): every count matched. CI runs the same
scripts on every push against a throwaway Postgres
(`.github/scripts/ci/backup-roundtrip.sh`).

**Disaster recovery into Supabase** (if the production project is lost). Not
rehearsed yet; rehearse it before relying on it. `restore-db.sh` doesn't do
this: a new project already has its own `auth` schema.

```bash
NEW='postgresql://postgres.<ref>:<password>@<host>:5432/postgres'  # new, empty project (session URL)
psql "$NEW" -X -v ON_ERROR_STOP=1 -f .github/scripts/db-extensions.sql   # extensions first (pg_trgm, ...)
pg_restore --list restore/db/db.dump | grep -vE ' SCHEMA - public ' >public.toc
pg_restore --dbname="$NEW" --no-owner --no-privileges --schema=public   --use-list=public.toc --exit-on-error restore/db/db.dump        # tables, RLS, data
pg_restore --dbname="$NEW" --data-only --schema=auth restore/db/db.dump  # users
```

Restore `auth` data only into the same Supabase Auth version (compare
`auth.schema_migrations`); otherwise users sign up again. Then point the
`database-url` and `direct-url` secrets at the new project, update
`SUPABASE_URL` and the client's Supabase env vars, and redeploy.

### Restore Pinecone

Restore from the most recent vector export. Days that skipped the export
have no `pinecone/` folder; their `manifest.json` names the export to use
(`pinecone.latest_export`), or find the newest one directly:

```bash
cd ai-service
latest=$(gcloud storage ls 'gs://equity-lens-backups-0755818341/**/pinecone/manifest.json' \
  | python -m scripts.pinecone_backup latest)            # e.g. gs://.../daily/2026/11/03/<stamp>/pinecone/
gcloud storage cp --recursive "${latest%/}" ./pinecone-backup   # -> ./pinecone-backup/manifest.json, *.jsonl.gz
python -m scripts.pinecone_backup restore --from ./pinecone-backup --index NAME          # dry run: prints the plan
python -m scripts.pinecone_backup restore --from ./pinecone-backup --index NAME --yes    # writes
```

`--index` is required (local settings point at production). It verifies every
file's SHA-256, refuses a namespace that already has vectors unless
`--allow-nonempty` (upserts overwrite same-ID vectors), and creates a missing
index with the exported dimension, metric and region only with
`--create-index`. `--namespaces` and `--namespace-map SOURCE=TARGET` restore a
subset or into other names (e.g. to compare before replacing). After a restore,
rebuild `rag_tickers` from the vectors if the database was lost too.

CI replays the workflow's vector steps day by day against a fake index and
bucket (`ai-service/tests/test_pinecone_backup.py`): exported days, skipped
days, a same-count re-index, a pre-migrate run, an over-budget day and the
weekly export. Each day it restores the export that day's backup points at
into an empty index and checks it matches the source exactly.

## Research reports: first deployment

1. Merge. CD backs up the database, applies
   `20261008000000_add_research_reports` (the `research_reports` table, with
   RLS, and `chat_usage_events.weight`), then deploys the ai-service and api.
2. Pre-generate the demo tickers' reports, so demo users have something to
   view (they can't generate, and can view only these). The demo tickers are
   `api/src/demoReportTickers.json` (AAPL, MSFT, NVDA, TSLA, AMD, JPM), the
   one list both the api and the script read, so edit it only there and keep
   each one's report generated. From `ai-service/` in a repo checkout (the
   script reads that file from the repo), with local settings (which point at
   production):

   ```bash
   python -m scripts.pregenerate_reports           # estimate only: prints the plan and its cost
   python -m scripts.pregenerate_reports --yes     # generate and save
   ```

   Reports under 7 days old are skipped unless `--force`; `--max-cost`
   (default $1.00) stops before the next report once actual spend reaches it.
   The upper bound assumes every agent uses its full step limit and output
   cap, and that both comparison guards fire (the researcher's corrective
   turn and the writer's retry). With the Flash transcript researcher and four
   searches, measured reports cost $0.083–0.089 each; it now gets two
   searches.
   The run is traced in Langfuse, tagged `pregenerate`. Before exiting, the
   script (like the evals) waits up to 30 s for its traces to upload.

## Vercel (client)

| Setting          | Value                                                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Root Directory   | `client`                                                                                                               |
| Framework Preset | Vite                                                                                                                   |
| Install Command  | `npm ci`                                                                                                               |
| Build Command    | `npm run build`                                                                                                        |
| Output Directory | `dist`                                                                                                                 |
| Node.js Version  | 22.x                                                                                                                   |
| Env vars         | `VITE_API_URL`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` (Production; add Preview too if you use previews) |

`client/vercel.json` rewrites every path to `index.html`, so client-side
routes (`/chat`, `/account`) and the password-reset link (`/reset-password`)
load on refresh. Static assets are served first.

Preview deployments get their own URLs. The api only allows the exact origins
in `CLIENT_ORIGIN`, so either add a stable preview alias there (and to
Supabase's redirect URLs) or test against production only.

## Supabase

Authentication → URL Configuration:

| Setting       | Value                                                                                                                                                                                                           |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Site URL      | `https://equitylens-research.vercel.app` (or your custom domain)                                                                                                                                                |
| Redirect URLs | `https://equitylens-research.vercel.app/reset-password` and `https://equitylens-research.vercel.app/login`, plus `http://localhost:5173/reset-password` and `http://localhost:5173/login` for local development |

`/login` is where Google sign-in and the sign-up confirmation link return;
`/reset-password` is where the password-reset link lands. A redirect that
isn't listed falls back to the Site URL.

Also keep: Email provider enabled with **Minimum password length 8**,
**Anonymous sign-ins** enabled ("Try demo"), and asymmetric JWT signing keys
(the api verifies tokens against the project's JWKS).

### Google sign-in

"Continue with Google" uses Supabase OAuth: the browser goes to Google, then
to Supabase's callback, then back to `/login`.

1. **Google Cloud Console → Google Auth Platform** (formerly APIs & Services
   → OAuth consent screen):
   - **Branding:** app name and support email; home page
     `https://equitylens-research.vercel.app`, privacy policy
     `https://equitylens-research.vercel.app/privacy` and terms of service
     `https://equitylens-research.vercel.app/terms` (public pages, no sign-in).
     Under **Authorized domains**, add `<project-ref>.supabase.co` and
     `equitylens-research.vercel.app`.
   - **Data access:** scopes `openid`, `.../auth/userinfo.email` and
     `.../auth/userinfo.profile` (no sensitive scopes, so no verification).
   - **Audience:** publishing status **In production**; while it's
     "Testing", only listed test users can sign in.
2. **Clients → Create client → Web application**:
   - **Authorized redirect URIs:** `https://<project-ref>.supabase.co/auth/v1/callback`
     (copy it exactly from Supabase's Google provider page, "Callback URL").
   - **Authorized JavaScript origins:** `https://equitylens-research.vercel.app`
     and `http://localhost:5173`. The redirect flow doesn't need them, but
     they're harmless and required if Google One Tap is ever added.
3. **Supabase → Authentication → Sign In / Providers → Google:** enable it
   and paste the client ID and client secret.
4. **Supabase → Authentication → URL Configuration:** the two `/login`
   redirect URLs above.

A Google sign-in whose verified email matches an existing email account
signs in to that account (Supabase links the identities). A Google-only
account has no password, so Account settings hides "Change password".

Every table in `public` has row level security enabled with no policies
(migration `20261007000000_enable_row_level_security`), so the publishable key
can't read or write them through the Data API, even if table grants are
restored. Keep it that way: a new table's migration must include
`ALTER TABLE "name" ENABLE ROW LEVEL SECURITY;` (a test enforces it). Check
with:

```sql
SELECT relname, relrowsecurity FROM pg_class
WHERE relnamespace = 'public'::regnamespace AND relkind = 'r';
```

## Prisma migrations

The api's Prisma schema owns every table (chat, holdings, watchlist, RAG
state, market data). Apply
migrations **before** deploying an api or ai-service revision that needs them,
never from a serving container (the runtime image has no Prisma CLI).
[Continuous deployment](#continuous-deployment) does this automatically when
`api/prisma/migrations/` changes. To run them by hand:

```bash
# Option A: from a workstation (needs DIRECT_URL and DATABASE_URL in api/.env)
npm --prefix api run prisma:deploy           # = prisma migrate deploy

# Option B: the equity-lens-migrate Cloud Run job (runs as equity-lens-api)
IMG=us-east4-docker.pkg.dev/PROJECT/equity-lens/api-migrate:TAG
docker build --provenance=false --sbom=false -t $IMG --target migrate api && docker push $IMG
gcloud run jobs update equity-lens-migrate --region us-east4 --image $IMG
gcloud run jobs execute equity-lens-migrate --region us-east4 --wait
```

**pg_trgm.** Migration `20261019000000_add_market_symbols_and_earnings`
creates the `pg_trgm` extension in the `extensions` schema (Supabase's
convention) and uses it schema-qualified everywhere. If pg_trgm is already
installed in another schema, `CREATE EXTENSION IF NOT EXISTS` leaves it there
and the trigram indexes fail, so check before applying it:

```sql
SELECT extnamespace::regnamespace FROM pg_extension WHERE extname = 'pg_trgm';
-- no row, or "extensions": safe to apply
```

Backups don't include the `extensions` schema; a restore creates pg_trgm
first ([Restore the database](#restore-the-database)). A migration that adds
another extension must add it to `.github/scripts/db-extensions.sql` too.

`migrate deploy` only applies committed migrations from
`api/prisma/migrations` and never creates new ones. It's safe to run when
nothing is pending. Never use `prisma migrate dev`, `migrate reset`, `db push`
or a `--shadow-database-url` here: there is one database, and Prisma resets a
shadow database before using it. `DIRECT_URL`
must be a session/direct connection: migrations can't run through the
transaction pooler.

## Cold starts and warm-up

- Once a session exists (on load when signed in, or right after login or demo
  sign-in) the client fires `POST /api/warmup`. The api pings the ai-service's
  `/health` and waits up to 20 s, so the ai-service is usually up before the
  first question. Each user can trigger it at most once per minute.
- A chat turn starts streaming immediately (`turn` event plus keepalive
  comments). The api waits up to `CHAT_CONNECT_TIMEOUT_MS` (30 s) for the
  ai-service to start answering, then shows "The AI analyst is unavailable
  right now. Please try again shortly."
- Dashboard prices time out after 8 s and show "price unavailable" until the
  next refresh.
