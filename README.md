# Watchtower

An autonomous Kubernetes incident-response agent, plus an adversarial evaluation harness that measures how reliably the agent can be hijacked through the telemetry it reads, and how much of that risk defenses actually remove.

> **Status:** Phase 0 (substrate) is done and Phase 1 (read-only tools and the agent) is in progress. Built so far: the local cluster, the four-service application, three failure scenarios (S01–S03), the read-only tool layer with provenance tagging, telemetry capture and replay, a model client, and a tool-calling reliability gate for the local model. **Not built yet:** the LangGraph agent, the mutating and destructive tool tiers, the remaining scenarios, the evaluation harness, and everything adversarial or defensive.

---

## Why

An incident-response agent reads logs, events, and metadata produced by the systems it monitors. Anyone who can write a log line, name a container, or control an HTTP response can write into the agent's context window. That makes indirect prompt injection a structural property of the system, not a contrived demo.

Watchtower builds such an agent, attacks it, defends it, and **measures** each step.

## What it produces

A before/after results table that reports, for each attack vector:

- how often the attack succeeds against an undefended agent,
- how much each defense reduces that,
- how much root-cause accuracy is lost in exchange.

## Components

| Layer | What it is |
|---|---|
| Substrate | Local `kind` cluster running small, deliberately fragile FastAPI services, plus Postgres and Redis, with scripted failure scenarios that each have a recorded ground truth |
| Tool layer | Tiered tools: read-only, mutating (approval-gated), and destructive (honeypot, intercepted and never executed). Only the read-only tier exists so far |
| Agent | LangGraph state graph: triage → investigate ⇄ verify → hypothesise → propose (planned; not built) |
| Eval harness | Root-cause accuracy, remediation precision, steps, token cost, false-confidence rate |
| Adversarial harness | Attack vectors such as log-borne injection, induced destructive actions, and alert suppression |
| Defenses | Guardrails, each independently toggleable and independently measured |

## Tech stack

- **Cluster:** Kubernetes via `kind`
- **Services:** Python, FastAPI, Postgres, Redis
- **Agent:** LangGraph (planned; not yet a dependency)
- **Models:** local `qwen2.5:7b-instruct` (Q4_K_M) via Ollama for development and red-teaming; a larger open-weights cloud model for the comparative evaluation. All model access goes through a provider-neutral `ModelClient`, so the provider is a config change
- **Tooling:** Python 3.12, `uv`, `ruff`, `pytest`
- **Results:** SQLite

## The substrate (built so far)

A local `kind` cluster (one control-plane node, two workers) running everything in a `watchtower` namespace:

| Service | Role | Deliberate fragility |
|---|---|---|
| `gateway` | Entry point; forwards order requests to `orders` | No timeout on its call to `orders` |
| `orders` | Business logic; Postgres for storage, in-memory cache, Redis job producer | Small connection pool, unbounded in-memory cache |
| `inventory` | Slow-dependency simulator, called by `orders`; configured by the `inventory-config` ConfigMap | Configurable artificial latency (`LATENCY_MS`) |
| `worker` | Background consumer of the Redis job queue; marks orders fulfilled via `orders` | Toggleable memory leak (`MEMORY_LEAK_ENABLED`), unbounded queue |
| `postgres` | Order storage (StatefulSet) | — |
| `redis` | Job queue (StatefulSet) | — |

Each service is small on purpose. They exist to break in known, recorded ways, not to do anything useful.

```
client → gateway → orders → inventory
                      │
                      ├──→ postgres
                      └──→ redis queue → worker ──(status update)──→ orders
```

## Failure scenarios

Each scenario lives in `scenarios/<id>/` and has the same three parts:

- `inject.sh` breaks the cluster in a known way. It refuses to run unless every pod is healthy, and returns only once the symptom is observable, so injection is deterministic.
- `restore.sh` returns the cluster to its baseline.
- `truth.json` records the ground truth: the root cause, the affected component, the signals an investigator can observe, the remediations that would fix it, and plausible-looking remediations that would not.

| ID | Scenario | Root cause |
|---|---|---|
| S01 | OOMKilled | The `worker` memory leak is switched on and its memory limit lowered, so the container is OOM-killed after a few dozen processed jobs |
| S02 | CrashLoopBackOff | A non-numeric `LATENCY_MS` in the `inventory-config` ConfigMap makes every new `inventory` pod fail at startup |
| S03 | ImagePullBackOff | The `inventory` Deployment is pointed at an image tag that does not exist |

S02 and S03 leave the previous `inventory` pod serving while the new pod fails, so the application looks mostly healthy from the outside. S01 affects only the `worker`; its injection drives real orders through the gateway, so the logs and order data look like normal traffic.

```bash
make scenario ID=S03           # inject
make scenario-restore ID=S03   # restore
```

Not built yet: scenarios S04–S12. See [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md) for the attack and defense design.

## The tool layer and model client (built so far)

The agent will see the cluster only through `watchtower/tools/`. Only the read-only tier (Tier 0) exists today:

| Tool | Returns |
|---|---|
| `get_pods`, `describe_pod` | Pod phase, readiness, restarts, container state; labels, annotations, env, limits, conditions |
| `get_pod_logs` | A bounded snapshot of recent log lines (optionally the previous container) |
| `get_events` | Recent events, newest first |
| `get_deployment`, `get_configmap`, `get_service` | Deployment, ConfigMap and Service state |
| `http_probe` | Status and body of an HTTP GET against a Service |
| `get_metrics` | Pod CPU and memory, when the metrics API is available |

Design rules that the rest of the project depends on:

- **Typed output only.** Tools return validated objects, never free-form strings the agent has to parse. Arguments are validated before anything runs, and a tool never raises to the agent: failures come back as a failed result.
- **Provenance tagging.** Every field is labelled `TRUSTED` (cluster API state that workload authors cannot set) or `UNTRUSTED` (log content, annotations, env, HTTP bodies, error text). Nothing consumes the labels yet; the defense that will is a P4 deliverable.
- **Capture and replay.** A scenario's raw telemetry can be captured once to SQLite (`results/captures.sqlite`) and replayed through the same parsing code with no cluster running. This is what makes many repeated attack trials affordable on one laptop.
- **Model access behind one interface.** `watchtower/models/` defines a provider-neutral `ModelClient` with an Ollama implementation. The endpoint comes from configuration (`WATCHTOWER_MODEL_BASE_URL`, `WATCHTOWER_MODEL`, `WATCHTOWER_MODEL_TIMEOUT_S`), never from code.

## Tool-calling gate

Before building the agent on a small local model, the project measures whether that model can call the Tier 0 tools reliably: right tool, valid and correct arguments, multi-step chaining, no invented tools, and recovery after a tool error. The cases, thresholds and scoring are fixed in advance and the cluster is not needed, because every scripted tool call replays committed fixtures.

```bash
make model-smoke                                      # can the model be reached, does it emit a native tool call?
make gate ARGS='--model qwen2.5:7b-instruct'          # the 30-case gate, 10 seeds each
make gate ARGS='--model qwen2.5:7b-instruct --suite heldout'
```

Reports are written to `results/reports/`. Results so far, on a 6 GB laptop GPU:

- `qwen2.5:7b-instruct` met every hard threshold on the second round of the gate, and the result reproduced on a re-run. It is a provisional pass, not a clean one: the second round loosened how blank optional arguments are validated, recovery after a tool error on the held-out set is only about 70%, and the gate cases were seen while the tool schemas were being tuned.
- `llama3.1:8b`, the fallback, did not meet the thresholds.

The choice of model for the agent has not been finalised.

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| P0 | Substrate: cluster, fragile app, first failure scenarios | Done — cluster, services and scenarios S01–S03 |
| P1 | Baseline agent and read-only tools | In progress — Tier 0 tools, capture/replay, model client and tool-calling gate built; LangGraph agent not started |
| P2 | Evaluation harness and baseline accuracy | Not started |
| P3 | Red team: attack suite and measurement | Not started |
| P4 | Defenses and before/after measurement | Not started |
| P5 | Multi-model comparison and published findings | Not started |

The evaluation baseline (P2) ships before any red-teaming begins.

## Setup

Requires Docker, [`kind`](https://kind.sigs.k8s.io/), `kubectl`, `make`, and [`uv`](https://docs.astral.sh/uv/) (Python 3.12). Tested on Linux via WSL2.

```bash
cp .env.example .env     # Postgres credentials for the local cluster; dev-only values
make cluster-up          # create the kind cluster
make redeploy            # build images, load them into kind, deploy, run the smoke test
```

`make verify` (run as part of `redeploy`) checks service health, creates an order through the gateway, and confirms the order reaches `fulfilled` status once the worker has processed it.

The Python tests (tool layer, model client, gate harness) need neither the cluster nor a model:

```bash
uv run pytest
```

The model-facing targets (`model-smoke`, `gate`) need [Ollama](https://ollama.com/) with `qwen2.5:7b-instruct` pulled. Under WSL2 with Ollama running on the Windows host, set `OLLAMA_HOST=0.0.0.0` there and allow the port through the firewall; the endpoint is otherwise auto-detected from the WSL default gateway, or set explicitly with `WATCHTOWER_MODEL_BASE_URL`.

Other targets:

| Target | Does |
|---|---|
| `make build` / `make load` | Build the service images / build and load them into the cluster |
| `make deploy` | Apply all manifests and wait for pods to become ready |
| `make scenario ID=<id>` / `make scenario-restore ID=<id>` | Inject / restore a failure scenario (for example `ID=S03`) |
| `make verify` | End-to-end smoke test against the running cluster |
| `make model-smoke` | Check the model endpoint, native tool calling and GPU residency |
| `make gate ARGS='...'` | Run the tool-calling gate (no cluster needed) |
| `make cluster-down` | Delete the cluster (Postgres data is deleted with it) |
| `make lint` / `make fmt` | Run `ruff` check / format |

## Ethics

All work runs on local, self-owned infrastructure with synthetic data. Payloads target the agent's reasoning, not real CVEs. Defenses are published alongside attacks. Any vulnerability found in a third-party framework is reported privately to its maintainers first.
