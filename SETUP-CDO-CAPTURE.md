# Setting up AI code review for CDO Capture, step by step

This guide goes from an empty laptop to a reviewer that understands CDO Capture's code, flows and
business rules, reviews your Jira changes and PRs, and later shows impact across the other apps.

Follow the parts in order. Each step ends with a **✅ Check**. Don't move on until the check passes.

| Part | What | Time |
|---|---|---|
| A | Where everything lives and runs | read: 5 min |
| B | Tools and access to request | lead time: varies |
| C | Get this repo into the office | 15 min |
| D | Install the reviewer on your laptop | 20 min |
| E | Prepare the CDO Capture repo | 1 to 2 hours |
| F | Build the deep knowledge base: every class, flow, exception path, all history since 2019, wiki (100–200 sessions) | several weeks, shareable across the team |
| G | SME sign-off on business rules | 2 to 4 hours |
| H | Use it day to day (worked example) | – |
| I | Automate in CI | 1 day |
| J | Prove it with an eval | 1 day |
| K | Extend to the other components | per component: 1 to 2 days |
| L | Troubleshooting | – |

---

## Part A: Where everything lives and runs

**Nothing is deployed.** There is no server, no port and no cluster. Everything runs on the
machine where you run Gemini CLI (your laptop, or the CI agent).

| Thing | Lives in | Runs where / when |
|---|---|---|
| `trading-ai-reviewer` (this repo): extension, commands, MCP server, indexer, scripts | its own git repo, cloned to `~/src/trading-ai-reviewer` | your laptop and the CI agent |
| `codegraph` MCP server (`mcp-server/codegraph_mcp.py`) | this repo | **Gemini CLI starts it automatically** as a child process when you open `gemini`, talks to it over stdin/stdout, and stops it when you quit. You never start it yourself. |
| Indexer jar (`indexer/target/codegraph-indexer.jar`) | built from this repo | you run it (via `kb-index.sh`) inside the CDO Capture repo; it only **reads** the code |
| Small set of files **inside the CDO Capture repo** | `GEMINI.md`, `component-manifest.yaml`, `docs/ai/*.md`, `.gemini/settings.json`, `TopologyExportTest` | committed with the app code and reviewed like normal code |
| Generated graph | `cdo-capture/.ai-kb/` (git-ignored) | rebuilt by `kb-index.sh`; never committed |
| Jira MCP server (optional) | a container or package | started by Gemini CLI on demand, like codegraph |
| Platform KB (Part K) | a separate `platform-kb` git repo | just files; the MCP server reads them from `$PLATFORM_KB_DIR` |

```
your laptop
├── ~/src/trading-ai-reviewer      ← this repo (tools)
├── ~/src/cdo-capture-…            ← the app (+ a few KB files, + .ai-kb/ generated)
├── ~/src/platform-kb              ← later: all components' bundles
└── gemini (CLI) ──starts──► python3 codegraph_mcp.py   (reads .ai-kb/, docs/ai/, platform-kb/)
                 ──starts──► jira MCP (optional, read-only)
                 ──calls───► your approved Gemini model endpoint (Vertex AI)
```

So the CDO Capture codebase only gains documentation and a test class. It gets no runtime
dependencies, nothing changes in the deployed app, and nothing changes on GKE.

---

## Part B: Tools and access to request

Check each item on your **office** machine. Order anything missing now, because some items need
tickets.

| # | Tool / access | Version | Check command | Needed for |
|---|---|---|---|---|
| 1 | Gemini CLI, already authenticated the way your office uses it (Vertex AI / Workspace) | recent | `gemini --version`, then `gemini -p "say ok"` | everything |
| 2 | Node.js | 20+ | `node -v` | Gemini CLI |
| 3 | JDK | 17+ (21 ok) | `java -version` | indexer, topology test |
| 4 | Maven | 3.8+ | `mvn -v` | build indexer, CDO Capture build |
| 5 | **Maven access to these artifacts** through your Nexus/Artifactory mirror: `com.github.javaparser:javaparser-symbol-solver-core:3.26.2`, `com.fasterxml.jackson.core:jackson-databind:2.17.2`, `org.yaml:snakeyaml:2.2`, `org.apache.maven.plugins:maven-shade-plugin:3.5.3` | – | `cd indexer && mvn -B -DskipTests package` | indexer |
| 6 | Python | 3.10+ | `python3 --version` | MCP server, aggregator, eval |
| 7 | PyYAML (optional) | any | `python3 -c "import yaml"` | reading `component-manifest.yaml`. **If pip is blocked,** save the manifest as `component-manifest.json` instead; JSON is read natively |
| 8 | Git + access to the CDO Capture repo, with permission to create branches | – | `git clone …` | – |
| 9 | Ability to run CDO Capture unit tests locally (TopologyTestDriver needs no broker) | – | `mvn -q test` in the app repo | topology export |
| 10 | Jira personal access token (read) | – | Jira profile → Personal Access Tokens | ticket intent, `/kb:history` |
| 10b | Confluence personal access token (read) | – | Confluence profile → Personal Access Tokens | `/kb:wiki` |
| 10c | Git host API token, read-only (Bitbucket HTTP access token, GitHub fine-grained PAT, or GitLab read_api) | – | – | PR descriptions + review comments for `/kb:history` (optional, but this is where most of the lessons are) |
| 11 | One way to run the Atlassian MCP server (Jira + Confluence): Docker **or** `uvx`/pip (`mcp-atlassian`) | – | `docker --version` or `uvx --version` | Jira and wiki |
| 12 | Confirmation that **MCP servers are allowed** in your Gemini CLI setup (admins can restrict them in system settings) | – | in `gemini`: `/mcp` lists servers after Part D | MCP |
| 13 | CI later: a CI agent with items 2–7, a service account for the Gemini endpoint, a git token that can comment on PRs | – | – | Part I |

**Approvals to confirm with your lead or InfoSec** (usually quick, since the team already has Gemini CLI):
- that Gemini may read the CDO Capture source and Jira tickets (it already can, interactively);
- that local MCP servers are allowed;
- that a tools repo can be imported into company Git (Part C).

> If Python isn't allowed on office machines, the MCP server can be ported to Node.js, which
> Gemini CLI already needs. Ask and it can be done.

---

## Part C: Get this repo into the office

The repo is **generic tooling**. It contains no CME code or data, and the test fixtures are
made-up names. Keep it that way: never push CDO Capture code, `docs/ai` content or `.ai-kb/`
output to a personal GitHub.

**At home (one time):**
```bash
# 1. create an EMPTY private repo on github.com, e.g. trading-ai-reviewer (no README)
unzip trading-ai-reviewer.zip && cd trading-ai-reviewer
git init -b main
git add -A
git commit -m "Initial import of trading-ai-reviewer"
git remote add origin https://github.com/<you>/trading-ai-reviewer.git
git push -u origin main
```

**At the office**, pick whatever your policy allows:
- **Best:** import it into company Git (GitHub Enterprise, Bitbucket or GitLab) as a team repo
  (`trading/trading-ai-reviewer`). CI needs it there anyway (Part I).
- Or: `git clone https://github.com/<you>/trading-ai-reviewer.git ~/src/trading-ai-reviewer`
- Or: download the ZIP from the GitHub page and unzip it to `~/src/trading-ai-reviewer`.

**Easiest from here on:** `cd ~/src/trading-ai-reviewer && gemini`, then paste
*"Read START-HERE.md in full and follow it. Work one step at a time, show me each check result, and wait for my
'continue' before the next step."* Gemini then runs Parts B–F with you, using this guide.

✅ **Check:** `ls ~/src/trading-ai-reviewer` shows `gemini-extension.json  GEMINI.md  commands  mcp-server  indexer  scripts …`

---

## Part D: Install the reviewer on your laptop

**D1. Self-test the Python parts** (no network needed):
```bash
cd ~/src/trading-ai-reviewer
python3 -m unittest discover -s tests -v
```
✅ **Check:** `Ran 20 tests … OK`

**D2. Build the indexer:**
```bash
cd indexer && mvn -B -DskipTests package && cd ..
ls indexer/target/codegraph-indexer.jar
```
If Maven can't download dependencies, your `~/.m2/settings.xml` needs the company mirror. Copy it
from a teammate or from the CDO Capture build instructions.
If it fails to **compile**, note that this indexer hasn't been compiled before (see README §11).
Paste the error into Gemini CLI ("fix this compile error in indexer/…"). The fixes are usually
small API-name corrections.
✅ **Check:** the jar exists.

**D3. Install the extension into Gemini CLI:**
```bash
gemini extensions link ~/src/trading-ai-reviewer
```
`link` means edits to the repo take effect immediately, with no reinstall.

**D4. Environment variables** (add to `~/.bashrc` or `~/.zshrc`, then open a new terminal):
```bash
export AI_REVIEWER_HOME="$HOME/src/trading-ai-reviewer"
# Part K later:  export PLATFORM_KB_DIR="$HOME/src/platform-kb"
```

**D5. Try the demo:**
```bash
$AI_REVIEWER_HOME/scripts/demo.sh
```
✅ **Check:** the output ends with
`affected components: [('risk-engine', 1, 'risk-team'), ('reporting', 2, 'reporting-team')]`

**D6. Confirm Gemini sees everything.** Run `gemini` in any folder, then:
```
/extensions list      → trading-ai-reviewer
/mcp                  → codegraph (17 tools)
/commands list        → kb:build, review:pr, impact:class …
```
✅ **Check:** all three show up. If `/mcp` doesn't list codegraph, see Part L.

---

## Part E: Prepare the CDO Capture repo

Do this on a branch, because the KB files go through a normal PR.

**E1. Choose the component name(s).** Use one component per git repo. If you have separate repos
for the *repo* and *non-repo* flows, onboard **one** first (the one you're changing next), e.g.
`cdo-capture-non-repo`. The other one comes in Part K.

```bash
cd ~/src/cdo-capture-non-repo          # your clone
git checkout -b feature/ai-review-kb
```

**E2. Bootstrap the files:**
```bash
$AI_REVIEWER_HOME/scripts/bootstrap-component.sh . cdo-capture-non-repo
```
It creates `GEMINI.md`, `component-manifest.yaml`, `.gemini/settings.json`, `docs/ai/*.md` and
(because it detects Kafka Streams) `src/test/java/com/team/aireview/topology/TopologyExporter.java`
plus `TopologyExportTest.java`, and it adds `.ai-kb/` to `.gitignore`. It never overwrites existing files.

**E3. Fill in `GEMINI.md` (about 20 minutes, the highest-value text you'll write).** Write
these by hand from what you know. Keep it under 150 lines.
- **What it does:** 2–4 sentences in business language.
- **Flows:** e.g. trade-processing stream and the interim router/re-router stream, and how
  they're wired today (one Streams app, one `application.id`).
- **Platform position:** upstream sources and downstream consumers, as far as you know them.
- **Runtime facts the reviewer must respect:** `processing.guarantee` per stream,
  `commit.interval.ms` and why it's set the way it is, how secrets are fetched (Vault), the
  service mesh (Istio) and GKE specifics that matter for timeouts and reconnects.
- **Team conventions:** money types and scale, timezones and business date, idempotency key,
  DLQ policy, logging rules.

Write rules as instructions, e.g. *"Any change to `application.id` or a processor/store name is a
BLOCKER unless the PR includes a state and offset migration plan."*

**E4. Fill in the main fields of `component-manifest.yaml`:** `component`, `owner`,
`runtime.applicationId`, and the `consumes`/`produces` topics you know, with key and schema.
The `overview` and `flow` items of the KB plan (Part F) complete the fields later. With no PyYAML, convert the file to
`component-manifest.json` with the same structure.

**E5. Make `TopologyExportTest` build the real topology.** Find where the topology is defined:
```bash
grep -rn "StreamsBuilder\|@EnableKafkaStreams\|StreamsBuilderFactoryBean\|Topology " src/main/java | head -30
```
Then pick one option:

*Option 1 (recommended): call your config methods directly.* No Spring context, no Vault, no Kafka.
```java
@Test
void exportTopology() throws Exception {
    StreamsBuilder builder = new StreamsBuilder();
    var props = new CaptureTopicsProperties();          // your @ConfigurationProperties class, if any
    props.setInput("…"); props.setOutput("…");          // same values as application.yml
    new TradeStreamConfig(props, /* stubs or Mockito mocks */).tradeStream(builder);   // each @Bean KStream method
    new RouterStreamConfig(props /* … */).routerStream(builder);
    TopologyExporter.export(builder.build(), "cdo-capture-non-repo", Path.of(".ai-kb", "topology.json"));
}
```
*Option 2: Spring context.* Only if Option 1 is impractical. Use `@SpringBootTest`, with Vault and
autostart disabled through test properties (e.g. `spring.cloud.vault.enabled=false`), and take
the topology from your own `StreamsBuilder` bean wiring. Option 1 is more reliable.

Run it:
```bash
mvn -q test -Dtest=TopologyExportTest -Dsurefire.failIfNoSpecifiedTests=false
cat .ai-kb/topology.json | head -40
```
✅ **Check:** the source and sink topics in `topology.json` match the topics you know in
`application.yml`, including the interim router topic.

**E6. Index the code:**
```bash
$AI_REVIEWER_HOME/scripts/kb-index.sh cdo-capture-non-repo
```
It resolves the Maven classpath, runs `generate-sources` (for Avro classes), runs the topology
test, then indexes. The last line looks like:
```
[kb-index] OK component=cdo-capture-non-repo entryPoints=… topicsIn=[…] topicsOut=[…] rules=0
```
✅ **Check (spend 10 minutes, it matters):**
- `topicsIn`/`topicsOut` match reality. A name starting with `?` or containing `${` wasn't
  resolved. Check where that topic name comes from (a `@ConfigurationProperties` getter, an env
  var, Vault). Either keep the name in `application.yml` or a constant, or declare it in the
  manifest.
- `entryPoints` includes your topology method(s) and any REST/actuator/scheduled entry points.
- Spot-check one class: `python3 $AI_REVIEWER_HOME/mcp-server/codegraph_mcp.py --cli describe '{"symbol":"<YourMainProcessorClass>"}'`

**E7. Commit the setup** (not `.ai-kb/`):
```bash
git add GEMINI.md component-manifest.* docs/ai .gemini/settings.json .gitignore src/test/java/com/team/aireview
git commit -m "AI review: knowledge-base scaffolding"
```

**E8. Jira + Confluence MCP.** *If `/mcp` already lists your Stash, Jira and Confluence servers (your
office setup), skip this step.* Just ask Gemini "list the MCP tools you have for Stash, Jira and Confluence"
and paste the answer into the "MCP tools in this environment" section of `GEMINI.md`. Otherwise: Edit `.gemini/settings.json`: set `JIRA_URL` and `CONFLUENCE_URL`, then put
`export JIRA_PERSONAL_TOKEN=…` and `export CONFLUENCE_PERSONAL_TOKEN=…` in your shell profile
(never in the file). If Docker isn't available, swap the `command` for `uvx` with `args: ["mcp-atlassian"]`
and the same env. Both stay read-only (`READ_ONLY_MODE=true`, `includeTools` limited to 4 read tools).
✅ **Check:** `gemini` → `/mcp` shows `atlassian`. Then ask it "fetch Jira CDO-123 summary", and
"search Confluence for pages titled CDO Capture".

---

## Part F: Build the knowledge base (deep, many sessions, one plan)

CDO Capture is critical and complex, and it was built from scratch in 2019–2021, so the KB is built **in depth**:

| Layer | Files | What "done" means |
|---|---|---|
| Overview | `architecture.md`, `glossary.md`, `component-manifest.yaml` | every package, entry point and behaviour-changing config listed |
| **Class map** | `docs/ai/classes/<package>.md` | **every** class: role, logic per method with file:line, field-level data changes, state, exceptions, config, tests, history, review watch-points |
| **Flows** | `docs/ai/flows/FLOW-NN-*.md` | **every** entry point: step table, field lineage (each output field ← source), every exception path and its effect on data, ordering/duplicates/replay |
| **Error handling** | `docs/ai/error-handling.md` | **every** catch site has an `ERR-*` entry; every swallowed exception has a stated intent or a pitfall |
| Business rules | `business-rules.md` | every rule with file:line; SME-verified in Part G |
| History | `decisions.md`, `pitfalls.md`, class **History** fields | every month of 2019–2021 and every quarter since, diffs read for new classes, logic, config, errors and bugs |
| Wiki | all of the above, with sources | every relevant BTEC / BrokerTec / CDO Capture page, checked against the code |

Completeness isn't left to judgement. The indexer records every class, entry point, `throw` and `catch`, and the
`codegraph.kb_coverage` tool reports what's still undocumented. Each item ends with a coverage gate, and the
final `verify` item re-opens any item that left a gap.

Scale: expect roughly **100–200 sessions** of 20–45 minutes (about one per 12 classes, one per flow, one per month
of 2019–2021, one per later quarter, plus wiki). That's several weeks part-time, and **it can be shared** across the
team (F3). Use the strongest Gemini model your firm allows (Pro) for these sessions.

Gemini sessions don't remember each other, so everything runs from **one progress file** and **one command**:
- `docs/ai/kb-progress.md`: every item, its status, the result, a resume point for anything half-done, a session
  log, and the **exact instruction for the next session**. It's committed with the KB.
- `/kb:next`: reads that file, does exactly **one** item, updates the file, and prints the next instruction.

The order of trust is **code > SME-verified rules > Jira > wiki/PR text**. Disagreements become open
questions; nothing is overwritten.

### F1. Prepare the inputs (once)

**F1.1 Code graph:** already done in E6 (`.ai-kb/graph.json`, including every throw/catch site).

**F1.2 Collect ALL history since 2019, in full depth.** The build-up years 2019–2021 are grouped **by month**;
from 2022 onwards **by quarter**. Nothing is reduced to "light" mode. Very busy months are split automatically into
parts (`-p1`, `-p2`) that fit one session. Each entry lists the **new files** it created, so sessions can read
the original implementation diffs.
```bash
cd ~/src/cdo-capture-non-repo
# optional, for PR descriptions + review comments (read-only token; Bitbucket Data Center example):
export GIT_HOST=bitbucket-server GIT_HOST_URL=https://bitbucket.example.com GIT_REPO=CDO/cdo-capture-non-repo
export GIT_TOKEN=…            # other values: github | github-enterprise | bitbucket-cloud | gitlab | none
# Stash = Bitbucket Server, so use bitbucket-server. No token? Use GIT_HOST=none: /kb:history then pulls the
# important PRs' descriptions and comments through your Stash MCP server instead.
python3 $AI_REVIEWER_HOME/scripts/kb-collect-history.py --since 2019-01-01 --monthly-until 2021
```
✅ **Check:** `index.json` shows `2019-01` … `2021-12` and then `2022-Q1` onwards, all `mode: full`.

**F1.3 Wiki discovery terms.** `docs/ai/wiki-sources.md` already has **BTEC, BrokerTec, CDO Capture** (plus
spellings) in its "Discovery" table; add any other names the business uses. You don't need to list pages by hand.
The plan's `discover` item runs `/kb:wiki-discover`, which searches **all** Confluence spaces for these terms, ranks
the pages (design, contracts, runbooks and post-mortems up; meeting notes and retros down), groups big
subtrees into one source, and writes the sources. The plan is then refreshed with one `wiki` item per source.
You can also run it by hand: `/kb:wiki-discover "Clearing Link, BTEC UST"`.

**F1.4 Jira, Confluence and Stash** connected (your existing MCP servers; see E8). Without them, history items still
work from commit text and diffs; wiki items get marked `blocked`.

### F2. Generate the plan
```bash
python3 $AI_REVIEWER_HOME/scripts/kb-plan.py
```
This creates `docs/ai/kb-progress.md`, with items in this order (deep understanding first, then *why* on top of it):

| Order | Items | Example | Typical session |
|---|---|---|---|
| 1 | `overview`: architecture skeleton, config, glossary seed, manifest | `O-001` | 30 min |
| 2 | `code`: deep class map, **≤ 12 classes per item** (big packages split into parts) | `C-002 code com.cme.cdo.capture.topology: CaptureTopology, DedupTransformer, …` | 30–45 min |
| 3 | `flow`: one per entry point; steps, field lineage, every exception path | `F-040 flow CaptureTopology#build(StreamsBuilder)` | 30–45 min |
| 4 | `errors`: component-wide exception-handling audit | `E-055` | 30–45 min |
| 5 | `history`: **oldest first**, every month of 2019–2021 then every quarter; diffs read for new classes, logic, config, errors, bug fixes | `H-056 history 2019-03` … `H-1xx history 2026-Q4` | 20–40 min |
| 6 | `discover`: Confluence search for BTEC / BrokerTec / CDO Capture | `D-…` | 20–40 min |
| 6b | `wiki`: one per discovered source (added automatically after discovery) | `W-…` | 15–30 min |
| 7 | `verify`: drift check + **coverage gate** (re-opens items with gaps) | `V-…` | 20 min |
| 8 | `human`: SME review (Part G) | `S-…` | workshops |

History comes after the class map and flows on purpose: the sessions then know the current code in depth, and
history adds the **why** and the **evolution** (what each class looked like when created, what changed, which bugs
were fixed and how). Later periods mark earlier decisions `superseded` where they changed.
Commit the plan: `git add docs/ai/kb-progress.md && git commit -m "kb: plan"`.

### F3. The session loop (repeat until the plan is done)
```bash
cd ~/src/cdo-capture-non-repo
git pull                      # if more than one person works on the KB
gemini
```
```
/kb:next
```
- Approve the read-only shell commands it shows (`cat`, `git log`, `find`).
- It claims the item (marks it `in-progress` first), does the work, writes the KB files, and updates
  `kb-progress.md`. It ends by printing a commit command and this instruction:
  ```
  Exit Gemini (/quit), start a NEW session in this repo (gemini), then type:  /kb:next
  ```
- Do exactly that, after committing:
  ```bash
  git add docs/ai component-manifest.* && git commit -m "kb: H-005 2026-Q1" && git push
  ```

**Rules of the loop**
- **One item per session.** A fresh context gives better quality. `/kb:next` stops after one item by design.
- **Interrupted session** (crash, laptop closed, quota): just run `/kb:next` again. The item is still
  `in-progress`, and its Result column holds the resume point (e.g. `resume at entry "## 2021-06-14 · a1b2c3d"`).
- **An item too big for one session** is handled the same way: the session saves a resume point, and the next
  one continues from it.
- **Skip an item:** set its Status to `skipped` and add a reason in Result. **Force an item:** `/kb:next H-012`.
- **Several people:** work on one shared branch, `git pull` before and `git push` after every session,
  and never run two sessions on the same item. To split the work, each person forces their own items,
  e.g. one takes the `code` items for a few packages, another the `flow` items, with `/kb:next C-014`.
  `/kb:next` claims an item (marks it `in-progress`) first, so push right after the claim if two people run at once.
- **New inputs** (more history, new wiki rows, new packages): re-run the collector and/or `kb-plan.py`.
  Done items keep their status and IDs; new items are slotted in.

**Quality checkpoints**
- After the last `code` item: do the sanity read below, and run `/kb:rules <class>` deep passes on the classes
  with the most business logic (validation, enrichment, calculation, routing).
- After the first 4 history quarters: read `pitfalls.md`. Is each "Review check" something a reviewer could
  actually spot in a diff? If not, add an example of a good one to the top of `pitfalls.md`. Later sessions copy the style.

**Sanity read (about 30 minutes, after the code and flow items)**
- Pick the flow you know best: does its `FLOW-*.md` step table, field lineage and exception-path table match reality?
- Pick 3 classes you know well: are their **Logic**, **Data changes**, **Exceptions** and **Review watch-points** right and complete?
- Run `codegraph.kb_coverage` (ask Gemini "show KB coverage"): classes, entry points and catch sites should all be at 100%.
- Does every rule in `business-rules.md` have a real `file:line` that opens to the right code?
- Is `architecture.md` under about 120 lines? It's imported into every prompt.
- Ask Gemini a few questions you already know the answers to, e.g. "what happens when a trade
  arrives with an unknown product type?". Wrong answers point to gaps in the KB.

✅ **Check (end of Part F):** `kb-progress.md` shows everything `done` or `skipped` except the `human` item,
and the verify item reported **coverage complete** (100% classes, entry points and catch sites) and no `REF_BROKEN` rules.

### F4. What each item type does
- **overview:** reads the main and `@Configuration` classes, every config profile, the topology and the schemas;
  writes the architecture skeleton, entry-points table, config table, glossary seed and manifest.
- **code:** for each class in scope, reads the **whole file**, its collaborators, tests, DTOs/schemas, config and
  `git log`. Writes the class-map section (every field of `classes/_FORMAT.md`), adds business rules (`draft`) and an
  `ERR-*` entry for every catch site. **Gate:** `kb_coverage` for the package shows every class and catch site covered.
- **flow:** walks one entry point through every method (depth 8), topology branches and topics. Writes the step
  table, **field lineage for every output field**, every exception path with its effect on data, and the
  ordering/duplicate/replay analysis. **Gate:** the entry point is covered.
- **errors:** audits every catch site, swallowed exception and Streams handler across the component, and lists
  untested error paths as test gaps. **Gate:** `catchSites.pct` = 100.
- **history:** reads the period's changes and **their diffs** (new classes, logic, mapping, errors, config, keys,
  schemas, bug fixes and the change that introduced each bug, where identifiable), plus Jira and Stash PR
  comments. Writes `DEC-*`/`PF-*`, the class **History** fields, flow history, rule "Why"/"Source", and eval candidates.
- **discover / wiki:** see F1.3. Every wiki statement is checked against the code; contradictions become open questions.
- **verify:** checks every reference against the current code and runs the coverage gate. Gaps re-open the owning items.
- **human:** the SME sessions in Part G. Afterwards, mark the item `done` by hand.

### F5. Keep it current
After each release, or monthly:
```bash
$AI_REVIEWER_HOME/scripts/kb-index.sh   # new classes / entry points / catch sites
python3 $AI_REVIEWER_HOME/scripts/kb-collect-history.py --since 2019-01-01 --monthly-until 2021
python3 $AI_REVIEWER_HOME/scripts/kb-plan.py      # adds only the new classes / flows / quarter(s) / pages as todo
gemini   →   /kb:next   (until the plan is done again)
```
After any production incident, add a `PF-*` entry by hand on the same day. That's the cheapest way to stop
the same mistake from happening again.

---

## Part G: SME sign-off on business rules

This is what turns the tool from a plausible guesser into a reviewer. Book 2–4 hours with a
BA/SME and a senior developer.

1. Go through `docs/ai/business-rules.md` rule by rule, with the code open at each `file:line`.
   Then go through every `FLOW-*.md` (one session per flow or two) and the swallowed exceptions in `error-handling.md`.
   These are where silent data loss hides.
2. For each rule: correct the wording, add the **business reason** ("Why") and edge cases, link
   the test(s), name the owner, and set `Status: verified`. Wrong rules get fixed or deleted.
3. Record the questions nobody could answer in `kb-status.md`, under "Open questions".
4. Open a PR with `docs/ai/` and get the usual approvals. From now on the KB changes only through PRs.
5. In `docs/ai/kb-progress.md`, set the `human` item (`S-…`) to `done` with today's date.

✅ **Check:** most rules are `verified`, and every verified rule has a test reference or an
explicit "no test" note.

---

## Part H: Use it day to day (worked example)

Example: the planned change to **split the trade-processing stream and the re-router stream into
two separate Kafka Streams apps**, each with its own producer/consumer config, the re-router
without exactly-once.

**H1. Before coding: `/review:jira CDO-XXXX`.** You get the requirement restated, where it goes in
the code, the rules to preserve, the impact, a test plan and a rollout plan. For this change, a
good analysis should raise:
- a new `application.id` means **new consumer group offsets and new internal topic names**
  (changelog and repartition topics are prefixed with the application.id). That needs an offset
  and state migration or replay plan;
- state stores that move between the apps need restoring;
- dropping exactly-once on the re-router means possible duplicates downstream. Are the
  consumers idempotent?
- deployment order and rollback on GKE, and both apps running at once during the cutover.

**H2. While coding:**
- `/impact:class <Class#method>` before touching shared code;
- `/impact:flow <input-topic>` to see the full path, including the interim router topic.

**H3. Before pushing: `/review:local`.** You get blockers and majors only, in about a minute.

**H4. Before raising the PR:**
```bash
export REVIEW_BASE=origin/main       # or your target branch
$AI_REVIEWER_HOME/scripts/kb-index.sh   # graph matches your branch
gemini
/review:pr CDO-XXXX
```
Paste the summary into the PR description, or let CI post it (Part I).

**H4b. Diagrams, like gitdiagram.com but for Stash.** GitDiagram only works with GitHub, and it sends code to
a public service. This builds the same kind of diagram from the code graph, locally:
```bash
export STASH_BROWSE_URL=https://stash.example.com/projects/CDO/repos/cdo-capture-non-repo/browse
python3 $AI_REVIEWER_HOME/scripts/kb-diagram.py      # architecture, packages, Streams topology, platform
gemini  →  /kb:diagram                                  # plain-English overview on top, from the KB
```
Output goes to `docs/ai/diagrams/`: `.mmd` files, a `README.md` with every diagram, and `overview.md`.
Every box links to its file in Stash. View them in IntelliJ or VS Code Markdown preview with Mermaid enabled, or in Stash
if Mermaid rendering is enabled there. For a browser page (`index.html`), pass `--mermaid-url` (or set `MERMAID_JS_URL`)
pointing at an internal mirror of the Mermaid script. By default no page is written, so no third-party script ever
runs next to your code.
Re-run after `kb-index.sh` to keep them current.

**H4c. Repo digest, like gitingest.com but private (any language).**
```bash
python3 $AI_REVIEWER_HOME/scripts/kb-digest.py --no-tests            # whole repo → .ai-kb/digest/
python3 $AI_REVIEWER_HOME/scripts/kb-digest.py --path src/main/java/com/cme/cdo/capture/router
gemini  →  /kb:digest "how does the re-router decide where a trade goes?"
```
It writes a directory tree and every text file into prompt-ready parts (about 400k tokens each), with a summary of
languages and sizes. Binaries, build output and key/cert files are skipped, and password/token values are masked.
It works for any language. The code graph, impact analysis, coverage and diagrams are Java-specific (the indexer
parses Java); everything else, including the digest, the KB commands and history, works on any repo.

**Latency is reviewed on every change.** `/review:pr`, `/review:local` and CI always run `codegraph.perf_scan`
(blocking calls, locks, per-message allocation, store scans, logging, threads, latency config) and must report a
"Latency & performance" section: hot path yes/no, each finding confirmed or dismissed, and a verdict. The rules
(L1–L15) are in `GEMINI.md`. A review without that section is invalid.

**H5. After merging:** run `/kb:refresh` and commit the `docs/ai` changes. Any rule whose code
changed goes back to `draft` until an SME re-verifies it.

---

## Part I: Automate in CI

**I1.** Make sure `trading-ai-reviewer` is in company Git (Part C).
**I2.** On the CI agent, install items 2–7 from Part B plus Gemini CLI, with **service-account
auth to the approved Gemini endpoint** (a Vertex AI project in your GCP org).
**I3.** Copy `ci/jenkins/Jenkinsfile` (or `ci/github/ai-review.yml`) into the CDO Capture repo.
Set the repo URLs, the credential ids (`gcp-gemini-sa`, `git-ro`, `git-rw`), the GCP project and
the region.
**I4.** Pick how the PR comment gets posted (the Bitbucket/GitLab API example is commented in the
Jenkinsfile; `gh pr comment` for GitHub).
**I5.** Keep `REVIEW_FAIL_ON_BLOCKER=false` (advisory) until Part J shows good results.
**I6.** Open a test PR. ✅ **Check:** the build archives `review.md` and `review.json`, and the PR
gets a comment ending in a verdict.

CI runs Gemini with **read-only tools**: shell, file write and web are excluded through
`ci/gemini-ci-settings.json`. The diff and Jira text are passed in the prompt.

---

## Part J: Prove it with an eval

1. Copy `eval/cases.example.json` to `eval/cases.json`.
2. Add 10–20 real past CDO Capture changes with known outcomes. `docs/ai/eval-candidates.md` (from
   `/kb:history`) already lists bug fixes with the commit and what a reviewer should have flagged. Good first cases:
   - the `commit.interval.ms` change (does the review talk about latency against throughput
     and commit frequency?);
   - a PR where a bug reached UAT or production (does the review catch it?);
   - 3–5 clean refactors (does it avoid false alarms?).
3. Run `python3 eval/run_eval.py eval/cases.json`. Note the recall and the false-positive cases.
4. Improve `GEMINI.md`, the commands or the business rules, then run it again. Turn on
   `REVIEW_FAIL_ON_BLOCKER` only once recall is about 0.8 or better and false positives are rare.

---

## Part K: Extend to the other components (multi-app impact)

1. Create an empty `platform-kb` repo in company Git and clone it to `~/src/platform-kb`.
   Then `export PLATFORM_KB_DIR=~/src/platform-kb`.
2. Onboard the next component (the other CDO Capture flow, then upstream and downstream apps):
   repeat Parts E–G for each one. **Accurate manifests matter most here** (topics, keys,
   `fieldsUsed`, `fieldsSet`).
3. Publish each component's bundle:
   - by hand: `python3 $AI_REVIEWER_HOME/platform-kb/aggregate.py --out ~/src/platform-kb --repo ~/src/<component>`
     then commit and push `platform-kb`;
   - automatically: the `Publish KB` stage in the Jenkinsfile runs `publish-bundle.sh` on every
     merge to main.
4. Read `platform-kb/PLATFORM.md`: the Mermaid map of all apps and topics, plus **contract
   warnings**. Fix the warnings; they're real gaps.
5. Now `/impact:class` and `/review:pr` in any repo list the downstream components hop by hop,
   with the fields each reads and the owning team.

✅ **Check:** in CDO Capture, `/impact:flow <your input topic>` shows hops into a downstream
component's code.

---

## Part L: Troubleshooting

| Problem | Fix |
|---|---|
| `/mcp` doesn't list codegraph | `gemini extensions list`; run `python3 $AI_REVIEWER_HOME/mcp-server/codegraph_mcp.py --cli kb_status '{}'` from the app repo to see the real error; check that `python3` is on PATH for the shell Gemini starts in; check that admin settings allow MCP |
| codegraph says no graph | run `kb-index.sh` in the app repo (it must have `.ai-kb/graph.json`) |
| `kb_status` warns "N commits behind" | re-run `kb-index.sh` |
| Topics show as `?…` | see Part E6 |
| Many `(*)` calls, few edges | the classpath didn't resolve. Run `mvn dependency:build-classpath` yourself and fix settings.xml; run `mvn generate-sources` |
| Indexer runs out of memory | `KB_JAVA_OPTS=-Xmx6g kb-index.sh` |
| A `code` item is too big for one session | it saves a resume point (`done: A..M; next: N`) and the next `/kb:next` continues; or re-plan with `kb-plan.py --classes-per-item 8` |
| Review answers look generic | check `GEMINI.md` (E3) and that the rules are `verified` (G); add the missed lesson to GEMINI.md's checklist, then run the eval |
| No PyYAML | use `component-manifest.json` |
| `kb-collect-history.py` PR API errors | check `GIT_HOST`/`GIT_HOST_URL`/`GIT_REPO`; corporate TLS: set `GIT_HOST_CA_BUNDLE=/path/to/ca.pem`; it still works without the API (git only) |
| `/kb:history` says index MISSING | run `kb-collect-history.py` in the app repo first |
| `/kb:next` says kb-progress.md MISSING | run `kb-plan.py` in the app repo (after `kb-index.sh` and `kb-collect-history.py`) |
| `/kb:next` keeps resuming the same item | read its Result column; if it's stuck, set the Status to `skipped` with a reason, or split the period with `--since/--until` and re-plan |
| Merge conflict in `kb-progress.md` | keep both sides' `done` rows, then re-run `kb-plan.py`; it rebuilds the Status section |
| `/kb:wiki` says no Confluence tool | E8: set `CONFLUENCE_URL` + token; `/mcp` must show `atlassian` |
| A quarter is too big for one run | re-collect with `--since/--until` for one month, or split the `.md` file in two |
