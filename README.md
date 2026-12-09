# devops-lab

A hands-on DevOps lab: three small apps in three languages, one monorepo, and a CI/CD pipeline that tests, builds and publishes container images, then hands the exact image tag off to a separate GitOps config repo.

> Built as a guided, AI-assisted learning lab. All code was written, run and debugged by me, and every failure in [`docs/break-it.md`](docs/break-it.md) is one I caused and fixed myself.

---

## Architecture

```mermaid
flowchart LR
  subgraph GH["GitHub (cloud)"]
    repo["devops-lab<br/>app code + workflows"]
    hosted["GitHub-hosted runners<br/>build, test, PR checks"]
    config["platform-config<br/>desired state per environment"]
  end
  subgraph PC["Lab machine: WSL2 Ubuntu"]
    runner["Self-hosted runner<br/>wsl-lab"]
    registry[("Private registry<br/>localhost:5000")]
  end
  repo -- "PRs and every push" --> hosted
  repo -- "publish job, main and v* tags only" --> runner
  runner -- "docker push sha-tag" --> registry
  hosted -- "update-config commits the tag" --> config
```

- **Pull requests** are built and tested on GitHub's ephemeral runners. Untrusted code never reaches the lab machine.
- **Merges to `main`** (and `v*` release tags) publish images from a **self-hosted runner** to a **private registry** that only exists on the lab network, the same pattern as an on-prem setup.
- After publishing, CI commits the exact tag into **[platform-config](https://github.com/TexMachinna/platform-config)**, a Kustomize base + dev/stg/prd overlays. That repo is the deployment record; a GitOps controller (Argo CD) will sync from it next.

---

## The apps

| App | Stack | Image | Tests |
|---|---|---|---|
| [`src/orders-api`](src/orders-api) | .NET 10 minimal API | multi-stage (`sdk` → `aspnet`), non-root, port 8080 | xUnit ([`tests/OrdersApi.Tests`](tests/OrdersApi.Tests)) |
| [`src/inventory-api`](src/inventory-api) | Python 3.12, Flask + gunicorn | `python:3.12-slim`, non-root, port 8000 | pytest |
| [`src/supplier-portal`](src/supplier-portal) | PHP 8.4 (FPM) behind nginx | Docker Compose, two containers over FastCGI | local preview only (no CI yet) |

Each service exposes `/health`, so the same check works for Docker, CI and (later) Kubernetes probes.

---

## The pipeline

Defined in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) and the reusable [`.github/workflows/build-image.yml`](.github/workflows/build-image.yml).

```
changes ─┬─ orders:    build → test → orders-image (check | publish) → update-config
         └─ inventory: inventory-test → inventory-image (check | publish)
                                                        └──────────────┴─▶ ci-ok (required check)
```

| Stage | What happens | Where |
|---|---|---|
| **Change detection** | `dorny/paths-filter` works out which apps changed; each lane runs only if its folder (or the pipeline itself) changed | GitHub-hosted |
| **Test** | `dotnet test` with a NuGet cache; `pytest` with a pip cache | GitHub-hosted |
| **Image check (PRs)** | Buildx builds the image without pushing, with a GitHub Actions layer cache | GitHub-hosted |
| **Publish (main / tags)** | `metadata-action` computes `sha-<commit>` and semver tags plus OCI labels; image pushed to the lab registry | Self-hosted |
| **Hand-off** | `kustomize edit set image` in `platform-config/apps/orders-api/overlays/dev`, committed by `ci-bot` with a link to the run | GitHub-hosted |
| **Gate** | `ci-ok` runs with `if: always()` and fails on any `failure` or `cancelled`; it's the only required status check | GitHub-hosted |

### Design decisions

- **One reusable image workflow.** Both APIs call `build-image.yml` with `app-name`, `context` and a boolean `push`. The security gate and the runner choice live in one file.
- **Per-job change detection, not trigger-level `paths:`.** The workflow always starts, so the required check always reports (no PR stuck on "waiting for status"), and skipped jobs count as passed.
- **A single aggregate gate job (`ci-ok`).** It's the only check branch protection requires. New jobs are protected by adding them to its `needs`, in code and reviewed in a PR, instead of in repo settings.
- **Build once, promote.** Images are tagged with the commit they were built from. Environments are promoted by copying a tag in `platform-config`, never by rebuilding.
- **Idempotent, serialized hand-off.** A `git diff --cached --quiet` guard makes re-runs a clean no-op, and `concurrency: config-repo` queues simultaneous updates instead of letting them collide on push.
- **No cancelled runs on `main`.** `cancel-in-progress` applies only to pull requests, so a quick second merge can't kill a publish halfway through.

### Security

- **The self-hosted runner only runs reviewed code:** publish jobs run on `push` to `main` or `v*` tags only. Fork PRs require approval before any workflow runs.
- **Least-privilege credentials:** the hand-off uses a fine-grained token limited to `platform-config` (Contents: read/write, short expiry). The default `GITHUB_TOKEN` can't write across repos; [`break-it.md`](docs/break-it.md) entry 9.1 shows what fails when you try.
- **Supply chain:** the third-party action is pinned to a full commit SHA, and Dependabot keeps actions updated weekly.
- **Images:** non-root users in every image, `.dockerignore` so `.env` files never get into images, and no secrets in the repo or its history.

### Traceability

From a running container back to the code:

```bash
docker inspect localhost:5000/orders-api:sha-<commit> \
  --format '{{ index .Config.Labels "org.opencontainers.image.revision" }}'
# → the full commit SHA that produced the image
```

…and from a deployment decision back to the build: each `ci-bot` commit in `platform-config` links to the exact Actions run that published the image.

---

## Failure drills: [`docs/break-it.md`](docs/break-it.md)

24 failures caused on purpose and debugged, each with symptom, first guess, proof, root cause, fix and a one-line takeaway. Some highlights:

- A secret baked into an image through a `.env` file, and how `.dockerignore` prevents it
- Exit codes 137 (out of memory) and 139 (crash), and binding to `127.0.0.1` inside a container
- A required check that never reports because of trigger-level `paths:` filters
- Self-hosted runner offline, registry down, and two publish jobs queuing on one runner
- `GITHUB_TOKEN` rejected when pushing to another repo; concurrency serializing back-to-back hand-offs

---

## Repo layout

```
.github/
  workflows/ci.yml            pipeline: change detection, tests, images, hand-off, gate
  workflows/build-image.yml   reusable image workflow (check on PRs, publish on main)
  dependabot.yml              weekly GitHub Actions updates
src/
  orders-api/                 .NET 10 API + Dockerfile
  inventory-api/              Flask API + Dockerfile + tests
  supplier-portal/            PHP-FPM + nginx (Compose)
tests/OrdersApi.Tests/        xUnit tests
docs/break-it.md              failure drills log
tools/lab1-check.sh           self-check script for the lab stages
```

## Run it locally

```bash
# orders-api
docker build -t orders-api:dev src/orders-api
docker run --rm -p 5050:8080 orders-api:dev     # curl localhost:5050/health

# inventory-api
docker build -t inventory-api:dev src/inventory-api
docker run --rm -p 8000:8000 inventory-api:dev  # curl localhost:8000/api/items

# supplier-portal
cd src/supplier-portal && docker compose up -d  # http://localhost:8080
```

## What's next

- **Kubernetes on k3s:** Deployments, Services, Ingress and probes, pulling from the private registry; Kustomize overlays applied per environment
- **SonarQube quality gate** in the publish path
- **Argo CD** syncing `platform-config` to the cluster, closing the GitOps loop (self-heal, drift detection), plus Helm basics

---

*Jose Angel Cantu Hernandez · [GitHub](https://github.com/TexMachinna)*
