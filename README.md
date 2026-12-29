# AeroScribe

An open prototype of an auditable autonomous aerospace research pipeline: nine gated
stages from literature archaeology to a submission-ready manuscript, where every quantitative
claim is meant to trace back to a recorded computation.

**Status: prototype with a working backend.** The two web apps, the pipeline state machine and
a real API in `services/api` are implemented and tested: nine stage handlers, Crossref/arXiv/
Semantic Scholar clients, a SU2 adapter with grid-convergence verification, and an append-only
hash-chained evidence registry that the writing stage is checked against. Two honest caveats:
the dashboard's _published_ build renders fixture data (live mode is opt-in at build time, and the
Pages build does not opt in), and without a real SU2 binary the CFD stage runs a **labelled
synthetic benchmark** that blocks submission. Read
[`docs/IMPLEMENTATION_STATUS.md`](docs/IMPLEMENTATION_STATUS.md) before trusting any number.

[Landing page](https://knarayanareddy.github.io/Aeroscribe/) ·
[Demo video](https://knarayanareddy.github.io/Aeroscribe/#demo) ·
[Researcher dashboard](https://knarayanareddy.github.io/Aeroscribe/dashboard/) ·
[How the video is made](apps/demo-video/README.md) ·
[Implementation status](docs/IMPLEMENTATION_STATUS.md) ·
[Backend map](docs/BACKEND.md) ·
[Architecture](specs/architecture.md) ·
[Pipeline and gates](specs/pipeline.md) ·
[Integrity rules](specs/integrity-rules.md)

## What is here

| Path                            | What it is                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `apps/landing-page`             | Static marketing/info site (Vite, React 19, Tailwind 4). No third-party requests; fonts are self-hosted.           |
| `apps/dashboard`                | Researcher dashboard prototype: nine views over fixtures, plus a real (in-memory) pipeline state machine.          |
| `apps/demo-video`               | The narrated product demo: ten Remotion scenes — React components — plus synthesised voiceover, rendered to MP4.   |
| `apps/landing-page/public/demo` | The published demo: MP4, poster and generated captions, served by the landing page at `/#demo`.                    |
| `services/api`                  | The agent runtime: orchestrator, stage handlers, evidence registry, literature and CFD adapters, HTTP API.         |
| `packages/pipeline`             | Domain types, the nine-stage catalogue, the pure reducer, derived statistics and number formatting.                |
| `packages/ui`                   | `cn()` class-name helper.                                                                                          |
| `specs/`                        | Short, maintained specifications. `specs/archive/` keeps the original design drafts, clearly marked as historical. |
| `docs/IMPLEMENTATION_STATUS.md` | What works, what is a mock, what is missing.                                                                       |
| `docs/BACKEND.md`               | Step-by-step map of the backend: stages, evidence, endpoints, configuration, failure modes.                        |

## Requirements

- Node.js **>= 20.19** (`.nvmrc` pins 22; CI uses the same file)
- npm 10+

## Quick start

```bash
git clone https://github.com/knarayanareddy/Aeroscribe.git
cd Aeroscribe
npm ci

npm run dev:landing     # http://localhost:5173
npm run dev:dashboard   # http://localhost:5174
npm run dev:api         # http://localhost:8787
```

The dashboard is fixture-only by default: every screen says so, and the numbers are illustrative.
To have it drive the API instead, run the API and point the dashboard at it through the dev
proxy — the browser never holds an API key:

```bash
printf 'VITE_API_URL=\n' > apps/dashboard/.env.local   # empty = same origin, via the proxy
npm run dev:dashboard
```

Live mode covers all nine views: each one reads the evidence record the server wrote, and a view
whose run has no such record says so rather than showing fixture numbers under a live badge.
Unreachable API ⇒ `API unreachable · <reason>`, never a silent fallback. The published Pages build
is the fixture one; [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) describes the stack that serves the
live build same-origin.

The API runs a whole pipeline for real. This creates a run, executes stage 0, and stops at its
gate (run ids are UUIDs, so capture the id rather than guessing it):

```bash
RUN=$(curl -s localhost:8787/api/v1/runs -H 'content-type: application/json' \
  -d '{"topic":"transonic wing drag prediction","options":{"solver":"synthetic"}}' \
  | node -e "process.stdin.once('data',d=>process.stdout.write(JSON.parse(d).run.id))")

curl -s -X POST "localhost:8787/api/v1/runs/$RUN/advance"          # stage 0 -> GATE-0
curl -s -X POST "localhost:8787/api/v1/runs/$RUN/gates/GATE-0/approve" \
  -H 'content-type: application/json' -d '{"actor":"ana"}'         # a human opens the gate
curl -s -X POST "localhost:8787/api/v1/runs/$RUN/advance"          # stage 1 -> GATE-1

curl -s "localhost:8787/api/v1/runs/$RUN/evidence"                 # two records so far
curl -s localhost:8787/api/v1/evidence/verify                      # {"valid":true,...}
```

`solver: "synthetic"` is what makes this work without SU2. Walk all eight gates the same way
(`advance`, then approve GATE-n) and stage 8 refuses to package the run:
`"blockers": ["the review council has not passed the manuscript", …, "the results come from the
synthetic solver"]`. Set `SU2_CFD_BINARY` to a real `SU2_CFD` and ask for `"solver": "su2"` to put
three meshes through it instead.

No credential is required until you ask for one: set `AEROSCRIBE_API_KEY` for a shared key
(`AEROSCRIBE_AUTH=token`), or point `AEROSCRIBE_AUTH=oidc` at an identity provider for real accounts
with roles and an audit trail that names the person rather than whatever `actor` the caller typed.
`/health` reports which mode you are in. Offline mode (`AEROSCRIBE_OFFLINE=1`) keeps every test and demo away from the network;
its fixture papers carry no DOIs, so an offline run can never cite anything.

## Scripts

| Command                                         | What it does                                                              |
| ----------------------------------------------- | ------------------------------------------------------------------------- |
| `npm run dev:landing` / `npm run dev:dashboard` | Start one app with hot reload.                                            |
| `npm run build`                                 | Typecheck and build both apps into `apps/*/dist`.                         |
| `npm run typecheck`                             | `tsc --noEmit` in every workspace.                                        |
| `npm test`                                      | Vitest suite across both apps and the shared package.                     |
| `npm run test:watch`                            | Vitest in watch mode.                                                     |
| `npm run lint` / `npm run lint:fix`             | ESLint (flat config) for both apps and packages.                          |
| `npm run format` / `npm run format:check`       | Prettier.                                                                 |
| `npm run dev:api` / `npm run start:api`         | Run the API with `tsx` (watch / once).                                    |
| `npm run smoke:literature -- "your topic"`      | Live search across all three providers, then resolve every DOI it got.    |
| `npm run smoke:cfd`                             | Grid-convergence study, printing the mesh table and the asymptotic check. |
| `npm run render -w @aeroscribe/demo-video`      | Render the demo video to `apps/demo-video/render/aeroscribe-demo.mp4`.    |

## Configuration

| Variable                | Used by      | Purpose                                                                                                                                                                                |
| ----------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BASE_PATH`             | landing page | Production asset base path for the landing page. Defaults to `/Aeroscribe/`. Set when deploying under a different path or domain.                                                      |
| `DASHBOARD_BASE_PATH`   | dashboard    | Production asset base path for the dashboard. Defaults to `/Aeroscribe/dashboard/` (the Pages sub-app); the Docker image sets `/` because Caddy serves it from the origin root.        |
| `VITE_DASHBOARD_URL`    | landing page | Where "Open the dashboard" points. Defaults to `/Aeroscribe/dashboard/`; set it if you deploy under a different base.                                                                  |
| `VITE_CONTACT_ENDPOINT` | landing page | If set, the contact form `POST`s JSON to this URL. If unset, the form opens a prefilled GitHub issue and tells the visitor so — it never claims to have sent anything it did not send. |

No secret is ever read by the browser. The dashboard settings view is read-only and shows
configuration as "Not configured".

The API has its own environment: `AEROSCRIBE_API_KEY`, `AEROSCRIBE_CONTACT_EMAIL`,
`AEROSCRIBE_OFFLINE`, `AEROSCRIBE_DATA_DIR`, `SU2_CFD_BINARY`, `AEROSCRIBE_CORS_ORIGINS`,
`AEROSCRIBE_TRUST_PROXY`, `AEROSCRIBE_ALLOW_INSECURE`,
`AEROSCRIBE_UPSTREAM_TIMEOUT_MS`, `AEROSCRIBE_RETRY_BASE_MS` and the server-only
`SEMANTIC_SCHOLAR_API_KEY`. Every one is listed with its default in
[`services/api/.env.example`](services/api/.env.example) and explained in
[`docs/BACKEND.md`](docs/BACKEND.md) § 9.

Or run the container, which installs production dependencies only and health-checks itself:

```bash
docker build -t aeroscribe-api .
docker run --rm -p 8787:8787 -e AEROSCRIBE_API_KEY="$(openssl rand -hex 32)" \
  -v aeroscribe-data:/data aeroscribe-api
```

## Deployment

`.github/workflows/deploy.yml` publishes to GitHub Pages on pushes to `main`: the landing page at
the site root and the dashboard under `/dashboard/`. It verifies typecheck and tests before
publishing, then runs `scripts/check-site.mjs` over the assembled tree — every absolute URL in the
published HTML must resolve to a file inside it, which is how a dashboard built with the wrong base
path fails the deploy instead of going live as a blank page. Pull requests run the separate CI
workflow (`.github/workflows/ci.yml`), which adds
lint, format checking, coverage thresholds, a production build of both apps, a job that
typechecks, tests and runs the synthetic CFD smoke test for `services/api`, and a job that builds
the API image and waits for `/health` inside it.

## Documentation

- [`docs/BACKEND.md`](docs/BACKEND.md) — the backend, stage by stage, with endpoints and failure modes
- [`specs/architecture.md`](specs/architecture.md) — the system as built
- [`specs/pipeline.md`](specs/pipeline.md) — nine stages, eleven specified gate checkpoints, reducer semantics
- [`specs/integrity-rules.md`](specs/integrity-rules.md) — the non-negotiable rules and how much of each is enforced today
- [`docs/IMPLEMENTATION_STATUS.md`](docs/IMPLEMENTATION_STATUS.md) — the honest inventory
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — the plan for what is still missing: workstreams, milestones,
  acceptance criteria, risks and the decisions that need an owner

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). The most useful contributions right now are wiring the
dashboard to the API, a LaTeX/PDF build stage, or an OpenFOAM adapter behind the same
`CfdService` interface.

## License

MIT — see [`LICENSE`](LICENSE). The interface is a prototype; nothing here is a validated
research tool, and no output of this repository should be submitted to a journal.
