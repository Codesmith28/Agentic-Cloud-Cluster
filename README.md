<div align="center">

# Agentic Cloud Cluster

**A Go distributed container orchestration framework with action-masked PPO reinforcement learning and deterministic control-plane safety.**

[![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?style=flat&logo=go&logoColor=white)](https://go.dev/)
[![Python](https://img.shields.io/badge/Python-3.11--3.12-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Required-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7.0+-47A248?style=flat&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

[Architecture](#architecture) · [PPO Scheduler](#ppo-agentic-scheduler) · [Benchmarks](#benchmarks--evidence) · [Quick Start](#quick-start) · [Documentation](#documentation)

![Agentic Cloud Cluster Web UI Demo](docs/media/webui-demo.gif)

*React Web Dashboard (`:3001`) — worker registration, task submission, live WebSocket telemetry, and streaming container logs. ([Watch MP4](docs/media/webui-demo.mp4))*

</div>

---

## Why Agentic Cloud Cluster?

- **Learned Heterogeneous Bin-Packing**: Routes mixed CPU, memory, and storage workloads across asymmetric nodes without manual threshold tuning, cutting contention makespan by **~15%** and eliminating burst timeouts.
- **Deterministic Control-Plane Safety**: Isolates PyTorch RL inference behind a Go `Scheduler` interface (`active` / `shadow` / `fallback`) with live capacity validation, `1.5s` RPC timeouts, automatic `RTS → RR` fallback, and attempt-level (`attempt_id`) crash recovery.
- **Full-Stack Observability & Testbench**: Ships with a React/Vite dashboard, interactive CLI & Bubble Tea TUI, Prometheus + Grafana dashboards, and an automated Docker-in-Docker campaign suite.

---

## Architecture

![Agentic Cloud Cluster End-to-End System Architecture](docs/media/architecture-overview.png)

| Component | Path | Ports | Responsibility |
| :--- | :--- | :--- | :--- |
| **Go Master Control Plane** | `master/` | `:50051` gRPC, `:8080` HTTP/WS | Worker registry (`5s` heartbeats, `30s` recovery), task queue, `attempt_id` retries, JWT auth, Prometheus `/metrics` |
| **Go Worker Nodes** | `worker/` | `:50052+` gRPC, `:9101+` `/metrics` | Docker execution (`NanoCPUs`, memory bytes, `512` PID cap), live log streaming, `/output` upload |
| **Agentic PPO Scheduler** | `agentic_scheduler/` | `:50050` gRPC | Action-masked PyTorch Actor-Critic inference, SHA-256 cluster fingerprinting, `ReportOutcome` updates |
| **React Web Dashboard** | `ui/` | `:3001` HTTP (Vite) | Live cluster overview, capacity bars, task submission, Recharts trends, WebSocket log viewer |
| **Persistence & Observability** | `database/`, `testbench/` | `:27017` Mongo, `:9090` Prom, `:3000/:3300` Grafana | MongoDB collections, GridFS scheduler checkpoints, local output storage, 3 Grafana dashboards |

---

## PPO Agentic Scheduler

![PPO Scheduling and Deterministic Safety Loop](docs/media/ppo-scheduler-flow.png)

1. **Pairwise 14-Dim State & Masking**: Encodes 5 task attributes and 9 per-worker capacity & utilization features into a `[W × 14]` normalized tensor; hard-masks infeasible workers (`-1e4`) before `2×128 ReLU` Actor-Critic scoring (`agentic_scheduler/model.py`).
2. **Fingerprinting & Runtime Modes**: Maps SHA-256 cluster capacity fingerprints to weights via `LoadModelForFingerprint`, supports `active`/`shadow`/`fallback` deployment modes (`PPO_DEPLOYMENT_MODE`), and allows runtime scheduler swaps (`RR`/`RTS`/`PPO` via `POST /api/config/scheduler`).
3. **Go Safety Gate**: Master verifies that the PPO-selected worker is active and meets live CPU, RAM, and storage requirements within `1.5s`, seamlessly falling back to `RTS` (GA/AOD risk heuristic) or `RR` on violation or timeout.
4. **Alibaba Trace Replay & Feedback**: Pretrained offline on Alibaba `cluster-trace-v2018` (`199,614` tasks, `17,592` machines) using a 7-term shaped reward (`0.8801` mean reward, `94.86%` feasible action rate), with optional online `ReportOutcome` updates.

---

## Benchmarks & Evidence

<table>
  <tr>
    <td width="58%" align="center">
      <img src="results/figures/fig5_multi_run.png" alt="Multi-run scheduler consistency across n=5 runs" />
      <br /><sub><b>Resource-Contention Multi-Run (n=5)</b>: Makespan, Avg TAT &amp; P95 TAT</sub>
    </td>
    <td width="42%" align="center">
      <img src="results/figures/fig8_cumulative_completion.png" alt="Cumulative task completion over time" />
      <br /><sub><b>Cumulative Completion</b>: 20/20 tasks in 60s vs 65s (RR) / 73s (RTS)</sub>
    </td>
  </tr>
</table>

| Benchmark Suite | Round-Robin (RR) | RTS (Heuristic) | PPO (Ours) | Headline Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Contention `n=5`** *(20 mixed tasks, 3 hetero workers)* | `74.36 ± 2.75 s` makespan (`66.83 s` P95) | `74.21 ± 2.30 s` makespan (`72.87 s` P95) | **`63.08 ± 1.57 s`** makespan (**`59.60 s`** P95) | **~15% faster makespan** · **10.8–18.2% lower P95** |
| **Campaign C2 Stress** *(72 runs, 6 workloads)* | `65.0%` success (`218.4 s` avg) · **0%** on 6/6 burst | `67.1%` success (`210.6 s` avg) · **0%** on 5/6 burst | **`81.2%`** success (`22.2 s` avg) · **33–100%** burst | **+16.2 pp overall** · **75–100%** on 5/6 burst suites |
| **Calibrated Smoke `n=4`** *(`heterogeneous-smoke`)* | — | `16.57 s` dur · `12.75 s` P95 wait | **`13.57 s`** dur · **`9.50 s`** P95 wait | **-18.1% duration** · **-25.5% P95 wait** (`100%` pass) |
| **Offline Alibaba Trace** *(`49,909` replay steps)* | `0.8688` reward (`94.38%` feasible) | — | **`0.8801`** reward (**`94.86%`** feasible) | Beats RR; matches/edges Max-Avail (`0.8800` / `94.84%`) |

> **Candid Tradeoff**: Under light uniform loads or hard cluster RAM caps (`C4`), RR/RTS tie PPO (`82.4%` completion), and short-horizon online PPO adaptation can oscillate—so frozen Alibaba-pretrained weights (`PPO_ONLINE_UPDATES_ENABLED=false`) with deterministic `RTS → RR` fallback is the recommended production default.

---

## Quick Start

### Prerequisites

- **Go 1.24+** (`master/` uses `go 1.24.2`, `worker/` uses `go 1.24.0`)
- **Python 3.11–3.12** (runs the PPO gRPC scheduler and testbench campaigns)
- **Docker** (daemon running for worker execution and testbench stacks)
- **`protoc`** (Protocol Buffers compiler for `make proto` / `make setup`)
- **MongoDB 7.0+** (via `database/docker-compose.yml`)
- **Node.js 18+** (required for the React/Vite Web UI on `:3001`)

### 1. Clone, Setup & Build

```bash
git clone https://github.com/Codesmith28/Agentic-Cloud-Cluster.git
cd Agentic-Cloud-Cluster

make setup          # Installs Go protoc plugins, creates venv/, generates proto code & symlinks
make build          # Compiles ./master/masterNode and ./worker/workerNode
cd ui && npm install && cd ..   # Required for the Web UI (:3001)
```

### 2. Run the Cluster

```bash
# Terminal 1: Start MongoDB + Master + PPO gRPC (:50050) + Web UI (:3001)
./runMaster.sh --ppo            # Or `./runMaster.sh tui --ppo` for the Bubble Tea TUI

# Terminal 2: Start a Worker Node (auto-detects IP and :50052+ port)
./runWorker.sh
```

> **Note on MongoDB & Binaries**: `make db-up` / `docker compose -f database/docker-compose.yml up -d` requires `MONGO_PASSWORD` in `.env` or your shell, whereas `./runMaster.sh` exports a local default (`cloudai-stress-test`) and starts MongoDB automatically. Always run freshly built `./master/masterNode` / `./worker/workerNode` (or `make run-master`, `make run-master-ppo`, `make run-worker`). First-time Web UI login (`admin@localhost` / `ChangeMeAdmin123!`) and `.env` setup are covered in [docs/WEBUI_SETUP.md](docs/WEBUI_SETUP.md).

<div align="center">

![Agentic Cloud Cluster CLI Benchmark and Bubble Tea TUI Demo](docs/media/tui-cli-demo.gif)

*Go Master `--mode cli` (`benchmark showcase -seed 42`) and live `--mode tui` panels. ([Watch MP4](docs/media/tui-cli-demo.mp4))*

</div>

<details>
<summary><b>CLI, REST API, Testbench &amp; PPO Training Cheat Sheet</b></summary>

#### Master Interactive CLI (`master>`)
```text
register worker-1 192.168.1.100:50052
workers
task ubuntu:latest -cpu_cores 1.0 -mem 0.5 -storage 1.0 -k 2.0 -type cpu-light
monitor <task_id>
benchmark showcase -seed 42
test list
```

#### REST API (`:8080`)
```bash
# Submit task (memory_required and storage_required are in GB; omitting storage defaults to 1024 GB)
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"docker_image":"ubuntu:latest","command":"echo hello","cpu_required":1.0,"memory_required":0.5,"storage_required":1.0,"tag":"cpu-light","k_value":2.0}'

# Switch scheduler at runtime & inspect attempt-level recovery
curl -X POST http://localhost:8080/api/config/scheduler -H "Content-Type: application/json" -d '{"algorithm":"PPO"}'
curl http://localhost:8080/api/tasks/<task_id>/attempts | jq
```

#### Tests, Campaigns & Offline PPO Training
```bash
make test-unit                                        # Go unit tests (master + worker)
./master/masterNode test run smoke -scheduler current # Docker testbench smoke suite (host-master)
make testbench-integration                            # Full CI gate: unit + smoke + reliability + ui-smoke + evidence
make pip-install && make campaign                     # Multi-scheduler campaign (needs venv/)
./run-ppo-test.sh --fast                              # Clean-slate PPO baseline comparison (or `make test-ppo-fast`)
venv/bin/python3 -m agentic_scheduler.train_ppo --trace-source alibaba --trace-path <dir> --updates 200
```

</details>

---

## Documentation

| Document | Scope |
| :--- | :--- |
| **[BTEP Final Report (PDF)](final_BTEP_report/AU2240041_Sarthak_Siddhpura.pdf)** | Full thesis covering architecture, PPO trace replay methodology, and empirical evaluation |
| **[ARCHITECTURE.md](ARCHITECTURE.md)** | Control plane, gRPC/HTTP contracts, scheduler interface, and recovery semantics |
| **[docs/GETTING_STARTED.md](docs/GETTING_STARTED.md)** · **[docs/WEBUI_SETUP.md](docs/WEBUI_SETUP.md)** | Local setup walkthrough, Web UI admin bootstrap, and `.env` troubleshooting |
| **[docs/DOCUMENTATION.md](docs/DOCUMENTATION.md)** | Full API, CLI, configuration, and troubleshooting reference |
| **[docs/TESTBENCH_RUNBOOK.md](docs/TESTBENCH_RUNBOOK.md)** · **[testbench/README.md](testbench/README.md)** | Host-master DinD topology, Prometheus/Grafana ports, and campaign workflows |
| **[docs/BENCHMARK_RESULTS.md](docs/BENCHMARK_RESULTS.md)** · **[docs/PPO_TRACE_REPLAY.md](docs/PPO_TRACE_REPLAY.md)** | Campaign C1–C4 tables, burst analysis, and Alibaba trace-replay training guide |

---

<div align="center">

Licensed under [Apache 2.0](LICENSE) · Built with [Go](https://go.dev/), [PyTorch](https://pytorch.org/), [gRPC](https://grpc.io/), [Docker](https://www.docker.com/), and [MongoDB](https://www.mongodb.com/)

</div>
