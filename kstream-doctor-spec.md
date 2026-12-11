# kstream-doctor — Build Spec

A read-only Python CLI that explains **why a Kafka Streams message was picked up or processed late**, by correlating app logs, Kubernetes state, Kafka signals, JVM/network symptoms and dependency latency on a timeline, then giving an evidence-backed verdict.

> **For the AI coding agent reading this file:** follow Section 14 ("How to build this") step by step. Do the Discovery tasks first, confirm findings with the user, and build phase by phase. Never invent log formats, metric names or field names: discover them from the codebase or ask.

---

## 1. Context

### The app (CDO Capture)
- Spring Boot + Kafka Streams, running on GCP GKE, with an Istio service mesh (Envoy sidecars) and Vault for secrets.
- Two variants: *repo* and *non-repo*. Non-repo uses an interim router stream.
- Trade-processing stream and re-router stream currently share one Streams app (same `application.id`). A change is pending to split them.
- Exactly-once processing on the trade stream. `commit.interval.ms` was changed from 20 to 100 on 16 Nov 2026.

### Per-message flow
1. Consume one record from the source topic.
2. Enrich it with an external API call.
3. Store message details in the DB.
4. Split the inbound message into multiple single messages.
5. Produce the enriched inbound message and the split messages to different outbound topics.

### Known findings so far
- The producer loses its broker connection after long idle periods. The next publish takes about 1.5 s to re-establish it. The tool must detect this pattern automatically.

### The questions the tool must answer for any slow message
- Was there a **rebalance** (consumer group or Streams task migration) at the time?
- Was there a **deployment, pod restart, OOM kill or node event**?
- Was it **head-of-line blocking**, meaning the previous record on the same partition finished late?
- Was the **external API call** slow, or did it time out or retry?
- Was the **DB write** slow?
- Was there a **Kafka client/broker issue**: disconnect, request timeout, metadata refresh or idle reconnect?
- Was there a **TCP or Istio/Envoy connection drop** or idle timeout?
- Was there a **JVM pause** (GC) or **CPU throttling**?
- Was there **producer/transaction latency** (EOS commit, `commit.interval.ms`)?

---

## 2. Constraints (hard requirements)

1. **Read-only.** The tool never changes anything: no `kubectl apply/delete/scale/rollout restart`, no writes to Kafka (no producing, no committing offsets, no group resets), no writes to the DB.
2. **Minimal dependencies.** pip may not be allowed on the office machine.
   - **Core must run on the Python 3.11+ standard library only**, shelling out to `gcloud` and `kubectl` via `subprocess` with JSON output.
   - Optional extras (used only if importable, with graceful fallback): `confluent-kafka` (lag), `drain3` (log pattern mining), `google-cloud-logging`, `kubernetes`.
   - Config in **TOML** (`tomllib` is stdlib). Do not use YAML.
3. **Use the user's existing credentials** (`gcloud auth`, current kube context). Never store secrets in files or logs. Never read Vault.
4. **`kubectl exec` is optional.** It may not be permitted in production. Every exec-based check must be behind a flag (`--allow-exec`) and the tool must still work without it.
5. **Pluggable log source.** Cloud Logging now; Grafana Loki may replace it (log-cost project). Implement a `LogSource` interface with `CloudLoggingSource` first. A `LokiSource` stub must be easy to add.
6. **Cost-aware log queries.** Always use tight time windows (default ±5 min around the incident), filter by namespace, container and severity, and cap result counts. Print the query before running it in `--verbose` mode.
7. **Deterministic first.** The verdict comes from rules with evidence. An LLM (Gemini CLI) may explain the report afterwards, but it must never be the source of the verdict.

---

## 3. Discovery tasks (do these BEFORE writing detectors)

The agent must find the following, using the codebase (via the Stash MCP server or a local clone) and Confluence (search "CDO Capture", "BrokerTec", "BTEC"). Write the findings to `config/discovered.md` and confirm them with the user.

| # | Find | Where to look |
|---|------|---------------|
| D1 | GKE project, cluster, region, namespace(s), deployment names, container names, pod label selectors for repo and non-repo | Helm charts / k8s manifests in the repo, or ask |
| D2 | Kafka `application.id`(s), consumer group(s), source and outbound topic names | `application*.yml`, Streams config classes |
| D3 | Key Kafka configs: `commit.interval.ms`, `processing.guarantee`, `num.stream.threads`, `max.poll.interval.ms`, `session.timeout.ms`, `connections.max.idle.ms`, `request.timeout.ms`, `delivery.timeout.ms`, `linger.ms`, `transaction.timeout.ms` | Config files plus Spring profiles |
| D4 | **Exact log lines** emitted per stage, with examples: record received (does it log partition, offset, record timestamp, key or correlation id?), API call start/end and duration, DB write start/end, split count, produce/send result, processing complete | Grep the code for `log.info/debug/warn` in the topology, processors, API client and DB repository |
| D5 | Log format: JSON structured or plain text? Which fields map to correlation id, partition, offset, thread? | A real log sample from Cloud Logging (ask the user to paste a redacted sample) |
| D6 | How the external API client is built (RestTemplate, WebClient, OkHttp?), its timeouts and retries, and whether it logs durations | API client class |
| D7 | DB type and client (JDBC/Hikari?). Are slow queries or pool waits logged? | Repository/DAO classes, Hikari config |
| D8 | Is the OpenTelemetry agent or Micrometer/Prometheus enabled? Is Managed Prometheus or Cloud Trace in use? Are JMX metrics exported anywhere? | Dockerfile, JVM args, `management.*` config |
| D9 | Is GC logging enabled (`-Xlog:gc*`)? Where does it go? | Dockerfile / JVM args |
| D10 | Istio: sidecar injected? Any `DestinationRule` / `connectionPool.tcp.idleTimeout` or outbound traffic policy affecting Kafka/API? Does Envoy access logging exist? | Istio manifests in the repo or platform repo, or ask |
| D11 | Kafka cluster type (Confluent Cloud, Google Managed Kafka, self-hosted?) and whether broker metrics are reachable | Ask |
| D12 | Is `kubectl exec` allowed in prod? Can `gcloud logging read` be run for this project? | Ask the user |

**If D4 shows the app does not log partition, offset and record timestamp at consume time, and stage durations:** propose a small, separate code change (Phase 0 below) and do not guess.

---

## 4. Architecture

```
            ┌───────────── collectors (read-only) ─────────────┐
 incident → │ k8s │ logs │ kafka │ metrics │ traces │ podnet   │ → events[]
 window     └──────────────────────────────────────────────────┘
                                  │
                                  ▼
                       timeline (sorted, normalised)
                                  │
                ┌─────────────────┴─────────────────┐
                ▼                                   ▼
        message tracker                      detectors (rules)
  (per-record stage timings,          rebalance, deploy, restart, gc,
   previous record on partition)      api_slow, db_slow, idle_reconnect, ...
                │                                   │
                └────────────────┬──────────────────┘
                                 ▼
                     verdict engine (rank causes,
                     attach evidence, confidence)
                                 ▼
                 report: terminal / markdown / JSON
                                 ▼
          (optional) Gemini CLI explains the JSON report
```

### Core data model (`model.py`, dataclasses)

```python
@dataclass
class Event:
    ts: datetime            # UTC, always timezone-aware
    source: str             # "k8s" | "log" | "kafka" | "metric" | "trace" | "podnet"
    kind: str               # e.g. "rebalance_start", "pod_restart", "api_call", "gc_pause"
    pod: str | None
    attrs: dict             # partition, offset, duration_ms, reason, raw line, ...
    raw_ref: str | None     # log insertId / resource link, for evidence

@dataclass
class MessageTrace:
    key: str                # correlation id or f"{topic}-{partition}-{offset}"
    partition: int | None
    offset: int | None
    produced_ts: datetime | None   # Kafka record timestamp
    picked_ts: datetime | None
    stages: dict[str, tuple[datetime, datetime]]  # "api", "db", "split", "produce"
    done_ts: datetime | None
    pod: str | None
    thread: str | None

@dataclass
class Finding:
    detector: str
    cause: str              # short human sentence
    confidence: float       # 0..1
    impact_ms: int | None   # estimated delay explained by this cause
    evidence: list[Event]
```

---

## 5. Collectors

Each collector exposes `collect(window: TimeWindow, ctx: Context) -> list[Event]` and must be safe to run independently. Use `subprocess.run([...], capture_output=True, timeout=...)` with `-o json` / `--format=json`. Never use `shell=True`.

### 5.1 `k8s.py` (kubectl)
- `kubectl get pods -n NS -l SELECTOR -o json` → pod start times, `restartCount`, `lastState.terminated.reason` (`OOMKilled`, `Error`), `startedAt`/`finishedAt`, node name, readiness transitions.
- `kubectl get events -n NS -o json` → `Killing`, `BackOff`, `Unhealthy` (probe failures), `FailedScheduling`, `Evicted`, `Preempting`, `NodeNotReady`. Note that events expire (about 1 h): for older incidents, fall back to Cloud Logging k8s event logs (`logName:"events"`).
- `kubectl get rs -n NS -o json` / `kubectl rollout history deploy/NAME` → deployment and rollout times (ReplicaSet `creationTimestamp`, revision).
- `kubectl get nodes -o json` (optional) → node conditions and upgrades or preemption.

### 5.2 `logs.py` (`LogSource` interface)
- `CloudLoggingSource`: `gcloud logging read FILTER --project P --format=json --freshness=... --limit=N`, with filter on `resource.type="k8s_container"`, namespace, container, and `timestamp>=`/`<=`.
- Parse lines using **regexes from config** (`[patterns]` in TOML, filled from Discovery D4/D5). No hardcoded log text in the code.
- Emit events like `record_received`, `api_call`, `db_write`, `produce_done`, `processing_done`, plus Kafka/Streams library events:
  - Streams state changes: `State transition from RUNNING to REBALANCING`, `REBALANCING to RUNNING`
  - Consumer: `Revoking previously assigned partitions`, `(Re-)joining group`, `Successfully joined group`, `Adding newly assigned partitions`, `Member ... sending LeaveGroup`, `max.poll.interval.ms` exceeded
  - Network: `Disconnected from node`, `Node -1 disconnected`, `Connection to node ... could not be established`, `Cancelled in-flight ... request`, `TimeoutException`, `Request timed out`, `Broker may not be available`
  - Producer/EOS: `ProducerFencedException`, `InvalidProducerEpoch`, `Transaction ... aborted`, `TimeoutException: Expiring ... record(s)`
  - Envoy/Istio sidecar container logs (if present): `upstream connect error`, `connection termination`, `idle timeout`, response flags `UC`, `UF`, `URX`, `UT`
- Keep the regex list in config. Start with the strings above and let the user extend them.
- `LokiSource`: stub with the same interface (LogQL over HTTP using `urllib`), not implemented in Phase 1.

### 5.3 `kafka.py` (optional, needs `confluent-kafka`)
- AdminClient: consumer group state (`Stable`, `PreparingRebalance`, `CompletingRebalance`), members, committed offsets vs log-end offsets → lag per partition.
- **Read-only:** never create a consumer that joins the app's group. Use AdminClient `list_consumer_group_offsets` and `list_offsets` only.
- If the library is unavailable, skip and fall back to log-based rebalance detection.

### 5.4 `metrics.py` (Cloud Monitoring API via `gcloud` or REST with `urllib` + `gcloud auth print-access-token`)
- `kubernetes.io/container/cpu/limit_utilization`, `.../cpu/core_usage_time`, `.../memory/used_bytes`, `.../restart_count`
- If Managed Prometheus or JMX export exists (D8): Kafka client metrics (`connection-close-rate`, `connection-creation-rate`, `request-latency-max`, `io-wait-ratio`, `commit-latency-max`, `records-lag-max`, `join-rate`, `rebalance-latency-max`), Streams metrics (`process-latency`, `commit-ratio`, `poll-ratio`, `record-e2e-latency`), JVM GC pause metrics.
- Metric names to query come from config. Discover what actually exists first.

### 5.5 `traces.py` (optional, Phase 3)
- If Cloud Trace is used: fetch spans in the window and turn them into `api_call` / `db_write` / `kafka_produce` events with durations.

### 5.6 `podnet.py` (only with `--allow-exec`)
- `kubectl exec POD -c CONTAINER -- cat /proc/net/snmp` and `/proc/net/netstat`, sampled twice a few seconds apart → deltas of `RetransSegs`, `AttemptFails`, `EstabResets`, `TCPTimeouts`.
- `cat /proc/net/tcp` (and `tcp6`) → count connections by state to broker ports. Decode hex addresses.
- Only useful for **live** issues. Mark these findings as "current state, not historical".

### 5.7 `gc.py`
- If GC logs go to stdout (D9): parse `-Xlog:gc` pause lines from the logs into `gc_pause` events with `duration_ms`.

---

## 6. Message tracker

1. From `record_received` events, build `MessageTrace` per record, keyed by correlation id, or `(topic, partition, offset)` if no id is logged.
2. Attach stage events (API, DB, split, produce, done) by key, or by `(pod, thread)` plus time ordering if there is no key on the stage logs.
3. Compute:
   - `pickup_delay = picked_ts - produced_ts` (requires the Kafka record timestamp to be logged, or looked up by offset via AdminClient/consumer **without a group id**, if allowed)
   - `processing_time = done_ts - picked_ts`
   - Per-stage durations.
4. **Head-of-line check:** for the same partition (and same stream thread), find the previous record. If its `done_ts` is after this record's `produced_ts`, this record queued behind it. Report the previous record's slow stage as the upstream cause.
5. **Slow message selection:** by explicit `--key/--partition/--offset`, or automatically by `pickup_delay > threshold` or `processing_time > threshold` (thresholds in config).

---

## 7. Detectors

Each detector: `run(msg: MessageTrace | None, timeline: list[Event], cfg) -> list[Finding]`. Each finding must cite concrete evidence events. Window = `[produced_ts - lookback, done_ts]` (default lookback 60 s, configurable).

| Detector | Signal | Rule (initial, tune with real data) |
|---|---|---|
| `rebalance` | Streams `RUNNING→REBALANCING`, revoke/join logs, group state | Rebalance overlaps the window → cause. Impact = rebalance duration. Note the trigger if visible (pod start/stop, `max.poll.interval` exceeded, LeaveGroup). |
| `deployment` | New ReplicaSet / rollout revision, pod creations | Rollout started within the window or up to 5 min before → cause (usually explains a rebalance; link the two findings). |
| `pod_restart` | `restartCount` change, `OOMKilled`, probe failures, eviction | Restart or termination in the window → cause. |
| `head_of_line` | Message tracker step 4 | Previous record on the partition finished after this one was produced → cause, then recurse once into the previous record's findings. |
| `api_slow` | `api_call` duration, timeouts, retries | Duration > `api_slow_ms` or a retry/timeout logged → cause. Impact = duration minus baseline (p50 of the window). |
| `db_slow` | `db_write` duration, Hikari pool wait / timeout | Duration > `db_slow_ms` or a pool timeout → cause. |
| `idle_reconnect` | Gap since the producer's last send on that pod > `idle_gap_s`, followed by a slow produce **or** a disconnect/connect log near the send | The known ~1.5 s pattern. Report the idle gap, the reconnect time, and relevant configs (`connections.max.idle.ms`, Istio idle timeout). |
| `kafka_network` | `Disconnected from node`, `TimeoutException`, cancelled in-flight requests, metadata errors | Any such log in the window for that pod → cause, with broker node id. |
| `envoy_conn` | Sidecar logs with UC/UF/UT/URX flags, `upstream connect error` | In the window → cause ("mesh-level connection drop"). |
| `eos_commit` | Slow transaction commit, `ProducerFenced`, aborted txn, `commit-latency-max` | In the window → cause. Mention `commit.interval.ms` if the delay ≈ commit interval. |
| `gc_pause` | `gc_pause` events | Pause ≥ `gc_pause_ms` within the window → cause. Impact = pause duration. |
| `cpu_throttle` | `cpu/limit_utilization` ≥ 0.9 or throttling metric | Sustained in the window → contributing factor (lower confidence). |
| `lag_backlog` | Lag growing / producer burst (rates from offsets) | Backlog existed before pickup → cause = "queued behind backlog". |
| `tcp_retrans` | podnet deltas (live only) | High retransmits or resets → contributing factor. |
| `unknown` | — | If nothing fires, say so, and list which data sources were missing (for example "no GC logs, no exec"). Never guess. |

### Verdict engine
- Rank findings by `impact_ms`, then `confidence`.
- Link causal chains where possible: `deployment → rebalance → pickup delay`, `api_slow on prev record → head_of_line`.
- Output a **primary cause**, **contributing factors**, an **unexplained remainder** (`total delay − sum of explained impact`), and **data gaps**.

---

## 8. CLI

```
kstream-doctor analyse --env prod --app repo \
    --from "2026-12-10T09:58:00Z" --to "2026-12-10T10:05:00Z" \
    [--key CORR_ID | --partition 3 --offset 123456] \
    [--threshold-ms 1000] [--allow-exec] [--format text|md|json] [--out report.md] [--verbose]

kstream-doctor scan --env prod --app repo --since 2h      # find all slow messages and summarise causes
kstream-doctor timeline --env prod --app repo --from ... --to ...   # raw merged timeline, for debugging
kstream-doctor doctor                                      # self-check: gcloud/kubectl auth, permissions, which collectors are available
```

- `doctor` runs first in every session and prints which collectors will work.
- All timestamps are shown in UTC **and** Europe/London.

---

## 9. Report format

Text/markdown example:

```
Message  key=ABC123  partition=3  offset=123456  pod=cdo-capture-repo-7f9c-x2
Produced 10:00:01.120   Picked 10:00:04.870   Done 10:00:05.300
Pickup delay 3,750 ms   Processing 430 ms

PRIMARY CAUSE (confidence 0.9, ~3,400 ms)
  Consumer group rebalance 10:00:01.300 → 10:00:04.700
  Triggered by: pod cdo-capture-repo-7f9c-a1 terminated (rollout revision 42 at 09:59:58)
  Evidence:
    [k8s]  09:59:58.010 ReplicaSet cdo-capture-repo-7f9c created (rev 42)
    [log]  10:00:01.300 State transition from RUNNING to REBALANCING
    [log]  10:00:04.700 State transition from REBALANCING to RUNNING

CONTRIBUTING
  - API call 310 ms (p50 in window 120 ms)

UNEXPLAINED  ~40 ms
DATA GAPS    GC logs not found; --allow-exec not set
```

The JSON output has the same content, machine-readable, so Gemini CLI or HolmesGPT can consume it.

---

## 10. Config (`config/kstream-doctor.toml`)

```toml
[envs.prod]
project = "TODO"
cluster = "TODO"
region = "TODO"
namespace = "TODO"

[apps.repo]
deployment = "TODO"
container = "TODO"
selector = "app=TODO"
consumer_group = "TODO"
source_topics = ["TODO"]

[apps.non_repo]
# same keys

[thresholds]
pickup_delay_ms = 1000
processing_ms = 1000
api_slow_ms = 500
db_slow_ms = 300
gc_pause_ms = 200
idle_gap_s = 300
lookback_s = 60
log_window_pad_s = 300
max_log_entries = 5000

[patterns]            # regexes, filled from Discovery D4/D5. Named groups: partition, offset, key, ts, duration_ms, thread
record_received = 'TODO'
api_call_done   = 'TODO'
db_write_done   = 'TODO'
produce_done    = 'TODO'
processing_done = 'TODO'
streams_state   = 'State transition from (?P<from>\w+) to (?P<to>\w+)'
revoke          = 'Revoking previously assigned partitions'
disconnect      = 'Disconnected from node (?P<node>-?\d+)|Node (?P<node2>-?\d+) disconnected'
timeout         = 'TimeoutException|Request timed out'

[metrics]             # only names confirmed to exist (Discovery D8)
cpu_limit_util = "kubernetes.io/container/cpu/limit_utilization"
```

Read real values from config or environment. Never commit real project ids if the repo is shared outside the team.

---

## 11. Project layout

```
kstream-doctor/
  pyproject.toml            # no required deps; extras: kafka, logs, mining
  README.md
  GEMINI.md                 # context for Gemini CLI (see §13)
  config/
    kstream-doctor.toml
    discovered.md
  kstream_doctor/
    __main__.py  cli.py  model.py  config.py  timeutil.py  runner.py   # runner = safe subprocess wrapper
    collectors/  k8s.py  logs.py  kafka.py  metrics.py  traces.py  podnet.py  gc.py
    tracker.py
    detectors/   base.py  rebalance.py  deployment.py  pod_restart.py  head_of_line.py
                 api_slow.py  db_slow.py  idle_reconnect.py  kafka_network.py  envoy_conn.py
                 eos_commit.py  gc_pause.py  cpu_throttle.py  lag_backlog.py  tcp_retrans.py
    verdict.py
    report.py
  tests/
    fixtures/               # redacted real log samples + kubectl JSON captures
    test_tracker.py  test_detectors.py  test_verdict.py
```

`runner.py` must refuse any kubectl verb outside an allowlist (`get`, `describe`, `logs`, `rollout history`, and `exec` only with `--allow-exec`, and only for `cat /proc/net/*` or `ss`).

---

## 12. Build phases and acceptance criteria

**Phase 0 (only if needed): logging contract in the app**
If Discovery shows missing data, propose (do not apply) a small change so that each record logs, in one structured line at completion: `key, topic, partition, offset, record_ts, picked_ts, api_ms, db_ms, split_count, produce_ms, total_ms, thread`. Keep the volume in mind (log-cost project): use DEBUG level or sampling, and always log when `total_ms > threshold`.

**Phase 1: MVP (target ~1 week)**
- `doctor`, `timeline`, `analyse` commands; collectors `k8s` and `logs` (Cloud Logging); tracker; detectors `rebalance`, `deployment`, `pod_restart`, `head_of_line`, `kafka_network`, `idle_reconnect`; text and JSON reports.
- ✅ Done when: given a time window of a known past incident (for example the idle-reconnect case, or a deployment), the tool names the correct cause with evidence lines.

**Phase 2: dependencies and JVM**
- `api_slow`, `db_slow`, `eos_commit`, `gc_pause`, `cpu_throttle`, `envoy_conn`; `metrics` collector; `scan` command with a cause summary (counts per cause over the period).

**Phase 3: optional extras**
- `kafka` collector (lag, group state), `traces`, `podnet` (`--allow-exec`), `drain3` log-pattern novelty ("new error pattern appeared at T"), `LokiSource`.

**Phase 4: AI layer**
- Gemini CLI custom command (§13). Optionally wrap the tool as a HolmesGPT custom toolset later.

---

## 13. Gemini CLI integration

- `GEMINI.md` in the repo explains: what the tool does, that it is read-only, how to run `doctor` and `analyse`, and that **explanations must be based only on the JSON report evidence**.
- Custom command `.gemini/commands/diagnose.toml`:

```toml
description = "Diagnose a slow CDO Capture message"
prompt = """
Run: python -m kstream_doctor analyse {{args}} --format json
Then explain the result to the user in plain English:
primary cause, chain of events, evidence lines, data gaps,
and one suggested next check. Do not speculate beyond the evidence.
"""
```

- Optionally, combine with the existing Jira/Confluence MCP servers: link the report to the incident ticket, or search Confluence for past similar incidents (read-only unless the user asks).

---

## 14. How to build this (instructions for the AI agent)

1. Read this whole file. Summarise your understanding back to the user in 10 lines or fewer.
2. Run Discovery (§3). Use the Stash MCP server to read the CDO Capture code and Confluence MCP for docs. Ask the user for D5, D11 and D12. Write `config/discovered.md` and fill in the TOML. **Stop and get confirmation.**
3. Check the environment: `python3 --version` (needs 3.11+), `gcloud`, `kubectl`, and whether `pip install` works. Plan optional extras accordingly.
4. Build Phase 1 in small steps, with unit tests against **redacted fixtures** (ask the user to save sample outputs of `gcloud logging read` and `kubectl get ... -o json` into `tests/fixtures/`). Do not hit production from tests.
5. After each detector: show the user its rule and a test that proves it, then continue.
6. Run `doctor`, then `analyse` against one known past incident window with the user. Tune thresholds and patterns.
7. Proceed to Phase 2 and later phases only when the user asks.

### Coding rules
- Python 3.11+, type hints, dataclasses, stdlib `logging`, `argparse`; no global state.
- All times UTC-aware internally; parse RFC3339 with nanoseconds safely (truncate to microseconds).
- Every subprocess call has a timeout, and errors become "data gap" notes, not crashes.
- No secrets, tokens or raw message payloads in reports. Redact keys if configured (`redact_keys = true`).
- Keep each detector under ~100 lines and independent.

---

## 15. Local test lab (optional, on the Cloud Workstation with Docker)

To validate detectors without production: use docker compose with a single-broker Kafka, a small Kafka Streams app (or the real app with a local profile), a stub API with configurable delay, and Postgres. Inject:
- stub API delay → `api_slow`, then `head_of_line` on the next record
- stop and start the app instance during load → `rebalance`
- idle for longer than `connections.max.idle.ms`, then send → `idle_reconnect`
- `docker pause` the broker for 20 s → `kafka_network`
- small heap plus load → `gc_pause`

Capture the logs as fixtures for regression tests.
