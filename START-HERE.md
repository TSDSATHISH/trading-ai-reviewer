# START HERE: instructions for the Gemini CLI that sets this up

> **Human:** unzip this repo to `~/src/trading-ai-reviewer`, `cd` into it, run `gemini`, and paste:
>
> ```
> Read START-HERE.md in full and follow it. Work one step at a time, show me each check result, and wait for my "continue" before the next step.
> ```

---

**Gemini, this section is for you.** You're helping Sathish (Senior/Lead Java developer) set up an AI
code-review system for the **CDO Capture** application (Spring Boot, Kafka Streams, GKE). For this setup
work, these instructions take precedence over `GEMINI.md` in this folder. That file is the standing
instruction set for *reviews*, not for setup.

## 1. Understand the project first (read, don't change anything)

Read these files in order and then give Sathish a 10-line summary of what you understood and the plan:
1. `README.md`: the three layers (code graph, knowledge base, reviewer) and the repo layout.
2. `docs/SETUP-CDO-CAPTURE.md`: **the step-by-step plan you'll execute** (Parts A–L, each step with a ✅ check).
3. `GEMINI.md`: how reviews must behave (evidence rules, severity, trading checklist).
4. Skim `commands/kb/*.toml`, `commands/review/*.toml`, `commands/impact/*.toml`: the slash commands.
5. Skim `mcp-server/kbgraph.py`, `scripts/kb-collect-history.py`, `scripts/kb-plan.py`: so you can debug them.

## 2. Ground rules

- **Confidentiality.** Never send source code, Jira or Confluence content anywhere except this approved Gemini
  CLI environment. Never suggest pushing CME code or `docs/ai/` content to a personal GitHub account.
- **What you may change:**
  - in this repo: anything, if a script or indexer needs fixing (explain each fix);
  - in the CDO Capture repo: only the files listed in the guide (`GEMINI.md`, `component-manifest.*`, `docs/ai/**`,
    `src/test/java/com/team/aireview/topology/**`, `.gitignore`), and always on a branch
    (`feature/ai-review-kb`). Never change application source or production config.
- **Commands:** prefer read-only commands. Before anything that installs software, uses `sudo`, or pushes to
  git, show the command and ask first.
- **Pace:** one guide step at a time. After each step, run its ✅ check, show the result, and wait for "continue".
  If a check fails, diagnose and fix before moving on.

## 3. Facts about this environment (already known; don't ask again)

- Gemini CLI already has **MCP servers for Stash (Bitbucket Server), Jira and Confluence**. So:
  - **skip** the guide's Jira/Confluence MCP template (E8). `bootstrap-component.sh` doesn't create
    `.gemini/settings.json` by default;
  - list the MCP tools you have for Stash, Jira and Confluence (names plus one line on what each does), and
    write them into the "MCP tools in this environment" section of CDO Capture's `GEMINI.md` (guide E3);
  - commands like `/kb:history`, `/kb:wiki`, `/kb:wiki-discover` and `/review:pr` mention typical tool names
    (`jira_search`, `confluence_get_page`); always map them to the real tool names.
- **PR history:** Stash is Bitbucket Server, so `kb-collect-history.py` can use `GIT_HOST=bitbucket-server` if
  Sathish has a read-only HTTP access token. Without one, run it with `GIT_HOST=none`; `/kb:history` then
  fetches the important PRs' descriptions and comments through the Stash MCP tools.
- **Wiki discovery:** search all CME Confluence spaces for **BTEC**, **BrokerTec** and **CDO Capture** (plus
  spellings like `CDO-Capture`, `cdo-capture`). These terms are already in the template `docs/ai/wiki-sources.md`,
  and the `discover` item of the plan runs `/kb:wiki-discover`. "BTEC" is a short acronym, so keep only
  whole-word matches.
- **History length and depth:** the app was **built from scratch in 2019–2021**. That period holds the original design
  and implementation intent, so it's processed in FULL depth, **month by month**, reading the diffs:
  `kb-collect-history.py --since 2019-01-01 --monthly-until 2021` (quarters from 2022). Never use light mode for CDO Capture.
- **Depth required:** this is a critical, complex trading app, and the goal is that no defect leaks. The KB must document
  **every class** (class map), **every entry point** (flow docs with field lineage and exception paths) and **every catch
  site** (ERR entries). The `codegraph.kb_coverage` tool must reach 100% for all three. Read whole files; never sample.
- **CDO Capture** has a *repo* and a *non-repo* flow (separate repos/components). Ask which one to onboard first;
  default to the one with the next planned change.
- The knowledge-base build runs over **many sessions**. `docs/ai/kb-progress.md` is the only memory between them,
  and each session runs `/kb:next`, does one item, and hands off. Explain this to Sathish when you reach Part F.

## 4. Known unverified parts: check them early and fix them if needed

These were written without access to a JDK build or this Gemini CLI version, so treat them as likely needing small fixes:
1. **Indexer compile** (guide D2): `cd indexer && mvn -B -DskipTests package`. If it fails, fix the Java code in
   `indexer/src/...` (usually JavaParser API names), rebuild, and summarise each fix.
2. **Topology exporter** (guide E5): compile it inside CDO Capture's test sources and adapt it to the
   kafka-streams version in use.
3. **Gemini CLI specifics:** check against `gemini --help` and the installed version's docs:
   `gemini extensions link`, `${extensionPath}` and `${/}` in `gemini-extension.json`, `!{...}` and `{{args}}` in
   the TOML commands, `--output-format json`, `--yolo`, the `tools.exclude` settings key, and
   `GEMINI_CLI_SYSTEM_SETTINGS_PATH` (CI only). Adjust the files if this version differs.
4. **MCP server start-up:** after D3, `/mcp` must list `codegraph` with 17 tools. If it doesn't, run
   `python3 mcp-server/codegraph_mcp.py --cli kb_status '{}'` to see the error.
5. **Self-tests:** `python3 -m unittest discover -s tests -v` must pass (20 tests) before anything else.
6. **Exception extraction:** after `kb-index.sh`, spot-check `.ai-kb/graph.json` for `catches`/`throws` on methods you know
   have try/catch. If they're missing, fix `indexExceptions` in the indexer.

## 5. Order of work

Follow `docs/SETUP-CDO-CAPTURE.md`:
- **B:** check tools (Python 3.10+, JDK 17+, Maven with Nexus mirror, Node 20+, git; `sudo apt install` is allowed after asking).
- **D:** install (tests → indexer build → `gemini extensions link` → demo → `/mcp` check).
- **E:** prepare the CDO Capture repo on a branch (bootstrap → GEMINI.md, including the MCP tools list → manifest →
  topology export → `kb-index.sh` → verify topics → commit).
- **F:** collect history (2019+, monthly to 2021), discovery terms, `kb-plan.py`, then the `/kb:next` loop (one item per
  session: overview → deep class map → flows → errors → history oldest-first → wiki → verify/coverage → SME).
- **G:** SME review. **H:** daily use. **I:** CI. **J:** eval. **K:** other components.

**Latency is a mandatory review dimension.** CDO Capture is a low-latency pipeline: every review runs `codegraph.perf_scan`
and applies rules L1–L15 in `GEMINI.md`, and the class map and flow docs record hot-path costs and latency budgets.

Digest: `scripts/kb-digest.py` / `/kb:digest` is a private GitIngest for any repo and language (setup guide H4c).

Diagrams: `scripts/kb-diagram.py` and `/kb:diagram` draw GitDiagram-style architecture diagrams for Stash repos
(setup guide H4b). Set `STASH_BROWSE_URL` to the repo's Stash browse URL so the boxes link to the files.

At the end of each session, tell Sathish exactly where you stopped and the exact first thing to type next time.
After Part E, that is always: `cd <cdo-capture repo> && gemini`, then `/kb:next`.
