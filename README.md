# trading-ai-reviewer

A Gemini CLI-based code-review agent for the trading platform. It answers questions like *"If I
change this class, how does it affect component 4 further down the line?"* and reviews Jira changes
and PRs against **verified business rules**. It does not guess.

> **Setting up at the office?** Open Gemini CLI in this folder and say: *"Read START-HERE.md in full and follow it."*
> Gemini then drives the setup with you, step by step.
>
> **New here? Follow [docs/SETUP-CDO-CAPTURE.md](docs/SETUP-CDO-CAPTURE.md).** It goes step by
> step from an empty laptop to CI reviews, and lists every tool and access to request.

It has three layers:

| Layer | What | Built by | Truth source |
|---|---|---|---|
| **1. Code graph** | classes, methods, call graph, Kafka topics in/out, entry points | `indexer/` (JavaParser static analysis), `topology-export/` (Kafka Streams `Topology.describe()`) | deterministic |
| **2. Knowledge base** | architecture, message flows, **business rules** with `file:line` refs | `/kb:build` (Gemini), then SME sign-off | AI draft + human approval |
| **3. Reviewer** | `/review:pr`, `/impact:class`, `/impact:flow`, CI review | Gemini CLI extension (this repo) + `codegraph` MCP server | combines 1 + 2 + code + Jira |

At platform level, every component publishes a **bundle** (graph, topology, manifest, rules) to a
shared `platform-kb` repo. The MCP server joins the bundles on Kafka topic names, so impact
analysis walks across repos, hop by hop.

```mermaid
flowchart LR
  subgraph Component repo
    code[Java source] --> idx[indexer jar] --> g[.ai-kb/graph.json]
    topo[TopologyExportTest] --> t[.ai-kb/topology.json]
    man[component-manifest.yaml]
    kb[docs/ai/*.md<br/>business rules]
  end
  g & t & man & kb -->|publish-bundle.sh on merge| pkb[(platform-kb repo)]
  subgraph Gemini CLI
    ext[trading-ai-reviewer extension<br/>GEMINI.md + /commands] --> mcp[codegraph MCP server]
    jira[Jira MCP]
  end
  g & t & man & kb --> mcp
  pkb --> mcp
  mcp --> review[/review:pr · /impact:class · CI review/]
```

---

## 1. Repo layout

```
trading-ai-reviewer/
├── gemini-extension.json        # Gemini CLI extension manifest (registers the codegraph MCP server)
├── GEMINI.md                    # reviewer rules: evidence, severity, trading checklist, output format
├── commands/                    # slash commands (TOML)
│   ├── kb/next.toml             #   /kb:next    – do the next item of docs/ai/kb-progress.md, then hand off
│   ├── kb/overview.toml         #   /kb:overview – architecture skeleton, config, glossary seed
│   ├── kb/classes.toml          #   /kb:classes – deep class map (logic, data changes, exceptions, watch-points)
│   ├── kb/flow.toml             #   /kb:flow    – one flow end to end: steps, field lineage, exception paths
│   ├── kb/errors.toml           #   /kb:errors  – exception-handling audit (every catch, swallowed exceptions)
│   ├── kb/diagram.toml          #   /kb:diagram – GitDiagram-style architecture diagram for Stash repos
│   ├── kb/digest.toml           #   /kb:digest  – GitIngest-style text digest of any repo (any language)
│   ├── kb/build.toml            #   /kb:build   – generate docs/ai/* package by package
│   ├── kb/refresh.toml          #   /kb:refresh – incremental update since a git ref
│   ├── kb/rules.toml            #   /kb:rules   – deep business-rule extraction for a class/package
│   ├── kb/verify.toml           #   /kb:verify  – detect KB drift vs code
│   ├── kb/history.toml          #   /kb:history – learn from merged PRs, commits + Jira (quarter by quarter)
│   ├── kb/wiki.toml             #   /kb:wiki    – learn from Confluence pages (verified against code)
│   ├── kb/wiki-discover.toml    #   /kb:wiki-discover – search all Confluence (BTEC, BrokerTec, CDO Capture) → wiki sources
│   ├── review/pr.toml           #   /review:pr JIRA-123 – full branch review
│   ├── review/jira.toml         #   /review:jira JIRA-123 – pre-implementation analysis
│   ├── review/local.toml        #   /review:local – quick pre-push check of uncommitted changes
│   ├── impact/class.toml        #   /impact:class <Class or Class#method>
│   └── impact/flow.toml         #   /impact:flow <topic>
├── mcp-server/
│   ├── codegraph_mcp.py         # MCP server (stdio, stdlib only) – 17 tools
│   └── kbgraph.py               # graph loading, impact algorithm, diff mapping, rules parser
├── indexer/                     # Java 17 + JavaParser → .ai-kb/graph.json
├── topology-export/             # TopologyExporter + test to drop into Kafka Streams repos
├── templates/component/         # files bootstrapped into each component repo
├── platform-kb/aggregate.py     # builds the multi-app platform KB + PLATFORM.md map
├── prompts/ci-review.md         # headless review prompt
├── ci/                          # GitHub Actions workflow, Jenkinsfile, read-only CI settings
├── scripts/                     # install, bootstrap, kb-index, kb-collect-history, kb-plan, kb-diagram, kb-digest, ci-review, publish-bundle, demo
├── eval/                        # replay historical PRs and score recall / false positives
└── tests/                       # unit + MCP protocol + aggregator tests (synthetic 4-component platform)
```

## 2. Tools you need

| Tool | Why | Notes |
|---|---|---|
| **Gemini CLI** (`npm i -g @google/gemini-cli`) | agent runtime, extensions, custom commands, MCP, headless mode | Use your organisation's approved **Vertex AI** project/auth, not personal API keys |
| **Node.js 20+** | required by Gemini CLI | |
| **JDK 17+ and Maven 3.8+** | build and run the indexer | the indexer runs on your component's code; it doesn't need your app to compile |
| **Maven mirror access** (Nexus/Artifactory) to `javaparser-symbol-solver-core:3.26.2`, `jackson-databind:2.17.2`, `snakeyaml:2.2`, `maven-shade-plugin:3.5.3` | building the indexer | |
| **Python 3.10+** and `pyyaml` | MCP server, aggregator, eval | the server itself is stdlib-only; PyYAML is only for reading `component-manifest.yaml` |
| **Git host API token** (optional, read-only) | PR descriptions + review comments for `/kb:history` | GitHub / Bitbucket / GitLab supported |
| **Jira + Confluence MCP server** (optional) | ticket intent in reviews | e.g. `sooperset/mcp-atlassian` (supports Server/Data Center), read-only mode; template in `templates/component/.gemini/settings.json` |
| **Docker** (optional) | to run the Jira MCP container | |
| Git hosting CI | PR review and KB publishing | GitHub Actions and Jenkins examples in `ci/` |

---

## 3. Phase 0: install on a developer machine (≈10 min)

```bash
git clone <this repo> ~/src/trading-ai-reviewer
cd ~/src/trading-ai-reviewer
./scripts/install.sh          # builds indexer jar, runs self-tests, links the Gemini extension
./scripts/demo.sh             # see cross-component impact on a synthetic 4-component platform

# add to ~/.bashrc / ~/.zshrc
export AI_REVIEWER_HOME=~/src/trading-ai-reviewer
export PLATFORM_KB_DIR=~/src/platform-kb      # Phase 3
```

Check it inside Gemini CLI: run `/extensions list` (you should see `trading-ai-reviewer`), `/mcp`
(you should see `codegraph` with 17 tools) and `/commands list`.

## 4. Phase 1: one component, done properly (1–2 weeks for the pilot)

Pick **one** Kafka Streams component as the pilot (for example `cdo-capture`). `Topology.describe()`
gives you the exact message-flow graph for free.

**Step 1: Bootstrap** (one time, adds files and never overwrites):
```bash
$AI_REVIEWER_HOME/scripts/bootstrap-component.sh ~/src/cdo-capture cdo-capture
```
This creates in the component repo:
```
GEMINI.md                          # short component context (edit the placeholders!)
component-manifest.yaml            # topics consumed/produced, keys, schemas, fields → platform contract
.gemini/settings.json              # Jira MCP (read-only)
docs/ai/architecture.md            # imported into every prompt — keep < 120 lines
docs/ai/message-flows.md
docs/ai/business-rules.md          # parsed by the MCP server — keep the format
docs/ai/glossary.md
docs/ai/kb-status.md
src/test/java/.../TopologyExporter.java + TopologyExportTest.java   (only if Kafka Streams is detected)
.gitignore += .ai-kb/
```

**Step 2: Topology export (Kafka Streams).** Edit `TopologyExportTest` so it builds the **real**
topology with the same factory or bean that production uses. Stub anything that needs a network.

**Step 3: Index:**
```bash
cd ~/src/cdo-capture
$AI_REVIEWER_HOME/scripts/kb-index.sh
# → .ai-kb/graph.json, .ai-kb/topology.json ; prints entry points and topics found
```
Check the printed topics against what you know. `topicsIn/Out` containing `?…` or `${…}`
means a topic name the indexer couldn't resolve statically. Fix it by keeping topic names in
constants or `application.yml`, or document it in the manifest.

**Step 4: Generate the knowledge base:**
```
gemini
> /kb:build
```
It works package by package, reads every file, traces each entry point end to end, and writes
`docs/ai/*` plus the manifest. For big packages, run `/kb:rules com.x.calc` for a deeper pass.

**Step 5: SME sign-off (the most important step).** A BA/SME and a senior developer go through
`business-rules.md`. They correct each rule and set `Status: verified`. Reviews treat `draft`
rules as hypotheses. Budget 2–4 hours per component.

**Step 6: Commit** `GEMINI.md`, `component-manifest.yaml`, `docs/ai/`, `.gemini/settings.json`
and the topology test. Don't commit `.ai-kb/`, which is regenerated.

**Step 7: Use it:**

| Command | When |
|---|---|
| `/review:jira CDO-1412` | before coding: where the change goes, rules to preserve, impact, test plan |
| `/review:local` | before pushing: blockers/majors only |
| `REVIEW_BASE=origin/main` then `/review:pr CDO-1412` | full review of your branch |
| `/impact:class NotionalCalculator#round` | "if I change this, what breaks?" with a Mermaid flow |
| `/impact:flow cdo.trades.raw` | end-to-end path of a message |
| `/kb:refresh` | after merging, keep docs/ai in sync (CI can do it too) |
| `/kb:verify` | monthly: find rules whose code moved or changed |

## 5. Phase 2: automatic PR review in CI

* **GitHub**: copy `ci/github/ai-review.yml` to `.github/workflows/`. **Jenkins**: adapt `ci/jenkins/Jenkinsfile`.
* `scripts/ci-review.sh` re-indexes the PR head, builds the prompt (instructions + Jira + diff) and
  runs `gemini --yolo --output-format json -p …`. Tools are **read-only**: shell, write and web
  are excluded via `ci/gemini-ci-settings.json`. It writes `review.md` (posted as a PR comment)
  and `review.json` (verdict and counts).
* Start **advisory** (`REVIEW_FAIL_ON_BLOCKER=false`). Only gate merges once the eval (Phase 4)
  shows good precision.

## 6. Phase 3: multi-app ("component 4 down the line")

1. Create an empty `platform-kb` git repo.
2. Onboard each component (Phase 1, steps 1–6). The **manifest** matters most here: `consumes`
   and `produces` with `key`, `schema`, `fieldsUsed` and `fieldsSet`.
3. On every merge to main, `scripts/publish-bundle.sh` (in both CI examples) re-indexes and
   copies the bundle to `platform-kb/components/<name>/`. It also regenerates:
   * `PLATFORM.md`: component table, a **Mermaid flow diagram of the whole platform**, a topic
     table (key, schema, producers, consumers) and **contract warnings**, e.g. *"risk-engine uses
     field `tradeDate` that the producer doesn't declare"*, or a consumer that's in the code but
     missing from the manifest.
   * `platform-index.json`
4. Developers `git pull` platform-kb and set `PLATFORM_KB_DIR`. The MCP server loads your
   **local working copy** for your own component and the published bundles for every other
   component.

Now `/impact:class` and `/review:pr` report something like:
```
hop 1: trades.captured -> risk-engine (RiskListener#onTrade) fieldsUsed=[tradeId, notional, businessDate]
hop 2: risk.exposure   -> reporting   (ExposureReportListener#on) fieldsUsed=[book, exposure]
affected components: risk-engine (risk-team), reporting (reporting-team)
```
(This is real output from `scripts/demo.sh`.)

To build the bundle set by hand: `python3 platform-kb/aggregate.py --out ~/src/platform-kb --repo ~/src/a --repo ~/src/b`.

## 7. Phase 4: prove it before you trust it

1. Collect 20–30 **historical PRs** in `eval/cases.json` (copy `cases.example.json`): ones where a
   bug slipped through or a reviewer caught something important, plus some clean PRs.
2. Run `python3 eval/run_eval.py eval/cases.json`. You get recall on known issues, false-positive
   cases and verdict accuracy.
3. Re-run after **every** change to `GEMINI.md`, the commands or the prompts. Gate CI blocking on,
   say, recall ≥ 0.8 with ≤ 10% false-positive cases.

---

## 8. How the impact analysis works (and its limits)

1. **Diff → symbols**: `changed_symbols` maps `git diff -U0` hunks to method line ranges. Hunks
   outside any method count as type-level changes (fields, annotations). `.avsc/.proto` files map
   to topics through the manifests, and `application*.yml` changes are flagged as config.
2. **Local dependents**: a reverse walk over `CALLS` (including interface/supertype dispatch and
   wildcard calls the solver couldn't fully resolve) plus `INSTANTIATES` (e.g. a topology method
   doing `new TradeEnricher()`).
3. **Topics**: `direct` means an affected method produces the topic. `same-flow` means a topic
   produced anywhere downstream of an affected entry point (listener, topology, REST, scheduler).
4. **Cross-component**: for each topic, find its consumers in any bundle. From each consumer,
   walk forward to the topics it produces, then repeat up to `max_hops`.

What the graph can't see, so the reviewer must read the code: topic names computed at runtime,
reflection, Spring `@Conditional` wiring, behaviour driven by DB/config data, and REST/gRPC calls
between services. To add those, extend `Indexer.indexBody` with a `CALLS_HTTP` edge, or declare
them under `external:` in the manifest. Always treat the graph as a map, not as proof. GEMINI.md
forces the model to open the files.

## 9. Security and compliance (trading firm)

* Use only the **approved Gemini endpoint** (Vertex AI in your GCP org, with data residency and no
  training on your data). Get InfoSec sign-off before sending source code or Jira content.
* CI runs with shell, write and web tools excluded. The Jira MCP server runs `READ_ONLY_MODE=true`
  with `includeTools` restricted.
* `GEMINI.md` forbids printing secrets. Keep credentials out of `application*.yml` anyway: the
  indexer reads those files to resolve topic names.
* Everything the tool produces (`docs/ai`, manifests) goes through normal PR review.

## 10. Troubleshooting

| Symptom | Fix |
|---|---|
| `/mcp` doesn't show codegraph | `gemini extensions list`; check `python3` is on PATH; run `python3 mcp-server/codegraph_mcp.py --cli kb_status '{}'` in the repo |
| "No .ai-kb/graph.json" | run `scripts/kb-index.sh` in the component repo |
| Many `?…` topics | move topic names to constants or `application.yml`; pass `--classpath-file` (done automatically for Maven) |
| Few CALLS edges / many `(*)` | the classpath wasn't resolved: check `mvn dependency:build-classpath` works; run `generate-sources` for Avro classes |
| Graph is stale | `kb_status` warns: re-index. CI always re-indexes |
| Indexer OOM on big repos | `KB_JAVA_OPTS=-Xmx6g scripts/kb-index.sh` |
| Gradle repo | add a task printing `sourceSets.main.runtimeClasspath.asPath` into `.ai-kb/cp.txt`, then `KB_INDEX_ARGS="--classpath-file .ai-kb/cp.txt"` |

## 11. Status of this scaffold

* `mcp-server`, `platform-kb` and `eval` scoring are tested: `python3 -m unittest discover -s tests -v`
  (20 tests, including a full MCP stdio round trip, 4-component impact, the history collector and the multi-session plan).
* The **indexer** (`indexer/`, JavaParser 3.26) and `TopologyExporter` were written against
  those APIs but **haven't been compiled in this environment**. Run `mvn package` first and fix
  any compile errors before relying on them. Then validate on the pilot component by checking the
  topics and entry points it prints against what the team knows.
* Gemini CLI flags and settings keys (`--output-format json`, `tools.exclude`,
  `GEMINI_CLI_SYSTEM_SETTINGS_PATH`, `${extensionPath}`) follow the current docs. Check them
  against the CLI version your firm has approved.
