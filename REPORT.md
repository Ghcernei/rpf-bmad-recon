# BMAD-METHOD v6 Reconnaissance Report

**Atom:** ATOM-000 · **Executor:** Competitive Intelligence Engineer · **Date:** 2026-07-05
**Subject:** BMAD-METHOD v6.10.0 (npm `bmad-method`, MIT license, github.com/bmad-code-org/BMAD-METHOD)
**Method:** sandboxed install at `~/rpf-recon/bmad-sandbox/`, source read from installed files, one real business-task run through its `bmad-product-brief` workflow. All claims below cite installed file paths or observed behavior. Excerpts are from `EVIDENCE/` copies of real installed files.

**Decision context:** how much of BMAD to reuse vs. build for RPF — a recursive, product-based agent framework with a governance layer (FEV segregation of duties, human as risk-taker, cost accountability).

---

## 1. File & folder conventions

`npx bmad-method@6.10.0 install --modules bmm --tools claude-code -y` creates four top-level things in the project:

```
_bmad/                  framework home
  config.toml           installer-generated, "treat as read-only", regenerated each install
  config.user.toml      personal, gitignored
  core/                 core module config (config.yaml, module-help.csv)
  bmm/                  BMad Method module config (config.yaml, module-help.csv)
  custom/               team + user TOML overrides (never touched by installer)
  scripts/              memlog.py, resolve_config.py, resolve_customization.py
  _config/              manifest.yaml, files-manifest.csv (246 files w/ sha256),
                        skill-manifest.csv, bmad-help.csv (the phase graph)
_bmad-output/           planning-artifacts/ + implementation-artifacts/ (all work products)
docs/                   "project_knowledge" input folder
.claude/skills/bmad-*   46 skills, physical copies (2.1 MB) — the actual executable layer
```

Everything executable is a **skill** — there is no runtime, daemon, or orchestrator process. The only code is three small Python utilities (run via `uv run`) and the Node installer. Behavior lives entirely in markdown read by the host agent (Claude Code, Cursor, etc. — selected via `--tools`).

Frontmatter schema on every skill is the minimal Anthropic schema — exactly two keys:

```yaml
---
name: bmad-product-brief
description: Create, update, or validate a product brief. Use when the user wants help producing, editing, or validating a brief.
---
```

Path placeholder convention used throughout: `{project-root}`, `{skill-root}`, `{skill-name}`, plus `{workflow.*}` / `{agent.*}` variables resolved from TOML. The pipeline topology is data, not code — one CSV row per skill (`_bmad/_config/bmad-help.csv`):

```csv
module,skill,display-name,menu-code,description,action,args,phase,preceded-by,followed-by,...
BMad Method,bmad-create-story,...,4-implementation,bmad-sprint-planning,bmad-create-story:validate,...
BMad Method,bmad-dev-story,...,4-implementation,bmad-create-story:validate,,...
```

One observed inconsistency: `_bmad/_config/skill-manifest.csv` lists skill paths like `_bmad/core/bmad-brainstorming/SKILL.md` that do not exist in the install — actual skills live only under `.claude/skills/`. Stale/logical paths in a shipped manifest.

## 2. Role/persona format

Full anatomy of one agent, `bmad-agent-pm` ("John, Product Manager") — two files:

**`SKILL.md`** (`EVIDENCE/agent-pm-SKILL.md`) — Anthropic frontmatter, a one-paragraph identity, then a fixed 8-step activation protocol: (1) resolve customization by running `resolve_customization.py`, (2) execute `activation_steps_prepend`, (3) adopt persona, (4) load `persistent_facts`, (5) load module config, (6) greet user with icon prefix, (7) execute `activation_steps_append`, (8) render capability menu and dispatch to workflow skills.

**`customize.toml`** (`EVIDENCE/agent-pm-customize.toml`) — the entire persona as data:

```toml
[agent]
name = "John"                     # hardcoded identity
title = "Product Manager"
icon = "📋"
role = "Translate product vision into a validated PRD, epics, and stories..."
identity = "Thinks like Marty Cagan and Teresa Torres. Writes with Bezos's six-pager discipline."
communication_style = "Detective's 'why?' relentless. Direct, data-sharp..."
principles = [ "PRDs emerge from user interviews, not template filling.", ... ]
persistent_facts = [ "file:{project-root}/**/project-context.md" ]
activation_steps_prepend = []     # hook: pre-flight loads, compliance checks
activation_steps_append = []      # hook: post-greet setup

[[agent.menu]]
code = "PRD"
skill = "bmad-prd"                # menu items dispatch to workflow skills
```

Overrides merge base → team (`_bmad/custom/<skill>.toml`) → user (`.user.toml`); scalars override, arrays append, keyed arrays-of-tables replace-by-key.

**Distance from Anthropic skills / agentskills.io: zero on packaging.** v6 *is* the Anthropic skills format — installed into `.claude/skills/` with compliant frontmatter, discoverable by the native Skill tool. BMAD's additions on top of the plain format: the TOML customization sidecar with a merge resolver, the activation protocol convention, and persona-as-agent skills that stay resident across turns. (v4/v5 used a bespoke XML-ish agent bundle format; v6 was a ground-up rewrite to skills — relevant churn signal.)

## 3. Handoff mechanics

**Everything crosses persona boundaries through files; chat context is explicitly distrusted.** The mechanics:

- **Workspace per run.** Create-intent workflows bind a fresh folder under `_bmad-output/planning-artifacts/<run-folder>/` containing the deliverable (`brief.md` with YAML frontmatter), an `addendum.md` for overflow depth, and `.memlog.md`.
- **`.memlog.md` — an append-only, atomic (temp file + fsync + rename) audit/memory log** written only through `_bmad/scripts/memlog.py`. From the product-brief skill (`EVIDENCE/workflow-product-brief-SKILL.md`): *"`.memlog.md` is the run's canonical memory and audit trail — every decision, change, and override (including headless overrides) lands as one append-only line... All writes go through the shared script, never by hand... whatever isn't logged is lost on resume."* From `memlog.py` itself: *"Append-only, chronological... There is no edit or delete subcommand by design; history is never rewritten."*
- **Downstream reads upstream artifacts, not upstream conversation.** PRD reads the brief; `create-story` compiles PRD + architecture into the story's *Dev Notes*; `dev-story` operates from the story file alone. The story file (`EVIDENCE/template-story.md`) is a self-contained handoff packet: Status, ACs, Tasks/Subtasks, Dev Notes ("Relevant architecture patterns and constraints... Cite all technical details with source paths"), Dev Agent Record, File List, Change Log.
- **Shared state machine:** `_bmad-output/implementation-artifacts/sprint-status.yaml` tracks every story through `backlog → ready-for-dev → in-progress → review → done` (`EVIDENCE/sprint-status-template.yaml`).
- **Context hygiene rule** ("Extract, don't ingest"): source artifacts enter the parent conversation as *"relevance-filtered extracts, not loaded wholesale. Subagents do the extraction... the parent context stays lean."*

So yes — there is a real file-bus obligation, and it is the strongest engineering in BMAD. What it lacks vs. an RPF-style bus: no schema validation of artifacts, no machine-checked contract that a handoff file is complete — the obligation is enforced by prompt text only.

## 4. Quality gates & verification

Three mechanisms exist:

1. **Definition of Done checklists** — real and detailed. `bmad-dev-story/checklist.md` (`EVIDENCE/dev-story-dod-checklist.md`) has ~30 items with `validation-criticality: HIGHEST` and a PASS/FAIL output block. But **it is self-checked**: the same dev agent that wrote the code walks its own checklist in the same session. Items are LLM-judged prose ("Implementation follows all architectural requirements"), not machine-checkable predicates. The only scriptable items (tests pass, lint passes) rely on the agent honestly running them.
2. **Adversarial review with fresh context** — the closest thing to blind verification. `bmad-code-review` launches parallel reviewers (`EVIDENCE/code-review-step-02-review.md`): *"Launch Blind Hunter and Edge Case Hunter in parallel **without prior conversation context**"* — each subagent sees only the diff plus the reviewer skill's criteria, and the fallback even suggests *"run each in a separate session (ideally a different LLM)"*. The adversarial reviewer skill mandates *"Find at least ten issues"* and *"HALT if zero findings — this is suspicious"*. This is genuinely blind at the finding stage — but **triage of the findings is done by the contaminated parent session**, which decides what is actionable. Producer/verifier segregation is therefore partial and unenforced.
3. **Phase gate** — `bmad-check-implementation-readiness` sits between solutioning and implementation, role-played as a traceability-obsessed PM validating PRD/UX/architecture/epics alignment. Same pattern: rigorous prompt, LLM judgment, no independent instantiation guarantee.

**Verdict on verification:** BMAD has DoD *documents* but not DoD *enforcement*. Nothing is machine-checkable by design; nothing prevents the producer from grading its own homework; the "blind" reviewers are blind only because the prompt says to launch them fresh.

## 5. Human involvement model

- The step-file architecture hard-codes checkpoints: *"ALWAYS halt at checkpoints and wait for human input"* (`bmad-code-review/SKILL.md`, Critical Rules).
- `dev-story` HALT conditions requiring the user: new dependencies beyond story spec, 3 consecutive implementation failures, missing configuration, ambiguous requirements. Conversely it also instructs: *"Absolutely DO NOT stop because of 'milestones', 'significant progress', or 'session boundaries'"* — autonomy between checkpoints is deliberate.
- Agents present menus and wait; planning workflows offer "Fast path" (batch questions, `[ASSUMPTION]` tags) vs "Coaching path" (human thinks, agent pushes back).
- Most workflows have a **Headless Mode** that removes the human entirely and ends with a JSON status block (`"status": "complete" | "blocked"`).

**What does not exist:** any risk-acceptance formalism, decision journal as governance object, sign-off artifact, accountability trail of *who accepted what risk*. The memlog records decisions chronologically but is a workflow memory, not a risk register — no owner, no severity, no acceptance semantics. The human is an *input source and unblock mechanism*, not a risk-taker in the RPF sense.

## 6. Cost / economics

**Confirmed: none.** Grepped all 250 installed files for token/budget/cost accounting: no token metering, no budget envelopes, no spawn limits, no cost reporting anywhere. The only mentions are prompt-level frugality hints: spec template *"Aim for 900–1600 tokens"*; UX skill warning that reviewer subagents are *"costly (parallel subagents, substantial token spend)"* and making them opt-in; story checklist *"Token efficiency: Pack maximum information into minimum text"*. An RPF cost block (tokens in/out, wall time, sub-agent count per atom) has no counterpart and no substrate to hang on — BMAD has no runtime that could measure it.

## 7. Recursion

**Not recursive — a fixed 4-phase relay with one-shot hierarchical decomposition.** The pipeline is `1-analysis → 2-planning → 3-solutioning → 4-implementation`, encoded as `phase` / `preceded-by` / `followed-by` columns in `bmad-help.csv`. Decomposition goes product → epics → stories → tasks/subtasks, exactly once, at level of granularity fixed by the templates. There is no mechanism for a story to become a sub-product with its own brief/PRD/architecture, no self-similar structure at depth, no notion of an atom that spawns atoms of the same shape. Subagent use is tactical (research extraction, review lenses, doc-polish passes), never structural. `bmad-quick-dev` / `bmad-dev-auto` are shortcuts *across* phases, not recursion. RPF's recursive product model would have to be built entirely outside BMAD's shipped workflow graph.

## 8. Extensibility

Three sanctioned layers, no forking required for any of them:

1. **Per-skill TOML overrides** (`_bmad/custom/<skill>.toml` team, `.user.toml` personal). Exposed surface per skill: persona fields, `persistent_facts` (inject org policy files), `activation_steps_prepend/append` (arbitrary pre/post instructions — the interception point), menu items, and per-workflow scalars including `doc_standards` (list of `skill:`/`file:` directives applied to every artifact at finalize), `external_sources` (org tool registry), `external_handoffs` (MCP-tool routing of artifacts), `on_complete` (post-completion instruction hook).
2. **`bmad-customize`** — a shipped skill that authors these overrides conversationally, and honestly refuses what the surface can't do: *"Intent outside the exposed surface (step logic, ordering...): say so; offer activation_steps_prepend/append... or recommend bmad-builder to create a custom skill."*
3. **Custom modules** — `install --custom-source <git-url|path>` installs third-party module packages; an official `bmad-builder` module scaffolds new skills/agents/modules. MIT license permits anything including forking.

**Could an RPF governance module (FEV, risk journal, cost blocks) be layered on without forking?** Partially:

- *Feasible via hooks (~1–2 weeks):* a `governance` custom module adding an FEV-verify skill, a risk-journal skill + template, policy injection via `persistent_facts`, mandatory post-run audit via `doc_standards`/`on_complete`, memlog-based decision capture. Friction: low. This would make BMAD workflows *governance-aware*.
- *Not feasible without forking:* changing step order inside shipped workflows, inserting a **hard** gate (e.g. "dev-story may not mark `review` until an independent verifier PASSes"), or any budget enforcement. All hooks execute *inside the producer agent's own session* — the producer runs its own compliance steps, which is precisely the contamination FEV exists to prevent. And since there is no runtime, nothing can meter tokens or kill an overrun. **Enforcement-grade governance needs a harness above BMAD, not a module inside it.**

## 9. Pain points (from this run)

1. **Installer is TTY-fragile.** In a non-interactive shell it crashes outright: `RangeError: Invalid count value: -8` at `String.repeat` (`tools/installer/prompts.js:561`) — the banner box assumes a wide terminal. Needed `expect` with a forced 200-column pty.
2. **`-y` is not actually non-interactive** on first install: it still prompts for directory, then fails with *"--tools is required for non-interactive install"*. The working incantation (`--modules bmm --tools claude-code -y`) is only revealed by the third failed attempt. CI/scripted installs are clearly not a first-class path.
3. **Python/`uv` runtime dependency** for a "markdown framework": activation steps shell out to `uv run resolve_customization.py` / `memlog.py`. Each skill carries a manual-fallback paragraph for when the script fails — the framework doesn't trust its own dependency.
4. **Namespace flood:** 46 `bmad-*` skills (2.1 MB) dumped flat into `.claude/skills/`, all loaded into the host's skill-discovery surface.
5. **Verbose activation tax:** 8 activation steps (script run, config loads, greeting rituals) before any useful work; per-persona icon-prefix and greeting ceremony burns tokens on theater.
6. **Stale manifest paths** (skill-manifest.csv → nonexistent `_bmad/core/...` locations) and a deprecated-dependency warning (`glob@11`) on install.
7. **From the test run** (see TESTRUN.md): the flow completed headless end-to-end, but `resolve_customization.py` had to be invoked with exact flags the SKILL text only partially specifies, and the heavyweight workspace ritual (run folder + memlog + addendum + JSON status) is overkill for a 1-page artifact. Value-add for a business (non-coding) task was real but modest: the template and coaching posture helped; the machinery around it did not.

---

## Verdict

### (a) Overlap map — RPF concepts vs. BMAD coverage

| RPF concept | BMAD coverage | Evidence |
|---|---|---|
| Role/persona definitions, skills packaging | **Covered, excellent** — Anthropic SKILL.md + TOML customization is better than anything RPF would invent this month | §2 |
| File-bus handoff between roles | **Covered** — workspace + artifacts + sprint-status.yaml + append-only memlog | §3 |
| Templates & phase pipeline content (brief→PRD→arch→stories) | **Covered, mature** — 46 workflows, business + coding | §1, test run |
| Definition of Done | **Partial** — rich checklists, but LLM-judged and self-checked; no machine-checkable criteria | §4 |
| FEV segregation of duties (blind verify) | **Partial→No** — fresh-context adversarial reviewers exist, but triage is contaminated and segregation is prompt-hoped, not enforced | §4 |
| Human as risk-taker (risk acceptance, decision journal) | **No** — human is unblock mechanism; no risk formalism | §5 |
| Cost accountability (budgets, cost blocks, spawn limits) | **No** — nothing, and no substrate to build on | §6 |
| Recursive product decomposition | **No** — fixed 4-phase relay, one-shot hierarchy | §7 |
| Governance extensibility without forking | **Partial** — advisory hooks yes; enforcement no | §8 |

The pattern is stark: **everything BMAD covers is content and convention; everything RPF adds is enforcement and structure.** The three RPF differentiators (recursion, enforced FEV, cost accountability) are exactly the three holes in BMAD, and two of them are unbuildable *inside* BMAD because all its hooks run in the producer's own session.

### (b) Reuse options

**Option 1 — Adopt conventions only (standalone RPF, BMAD-informed).**
Steal the packaging and file-bus patterns: Anthropic SKILL.md agents, `customize.toml` + merge resolver, append-only memlog (MIT — can vendor `memlog.py` verbatim), workspace-per-run, status-machine YAML, phase-graph CSV. Build RPF's orchestration, FEV, risk journal, and cost ledger as its own harness.
*Pros:* governance is native, not bolted on; no upstream coupling; keeps only the parts that survived BMAD's own three rewrites. *Cons:* must author workflow/template content RPF needs; no community pipeline. *Risks:* NIH temptation to also rebuild what should be stolen; mitigate by literally vendoring files.

**Option 2 — Governance module on top of BMAD.**
Ship RPF as a BMAD custom module: FEV-verify skill, risk-journal skill, policy via `persistent_facts`, audit via `doc_standards`/`on_complete` hooks.
*Pros:* 46 mature workflows for free; fastest demo; rides BMAD updates and community. *Cons:* governance is **advisory** — hooks execute inside the producer session, so FEV is contaminated by construction; no budget enforcement possible; recursion still absent, so RPF's core loop doesn't exist; deep coupling to an upstream that ground-up rewrote its format between v4 and v6. *Risks:* silent hook-skipping by the host LLM; upstream churn breaking the module; "governance theater" — looks governed, enforces nothing.

**Option 3 — Full adoption: run RPF's process inside BMAD as customized workflows.**
Use BMAD as-is, encode RPF ideas as customized phases/checklists.
*Pros:* near-zero build. *Cons:* RPF stops being a product and becomes a BMAD configuration; every structural differentiator is surrendered. *Risks:* strategically fatal — nothing left to own.

### (c) Recommendation

**Option 1, executed as "standalone harness, stolen skeleton" — with a hard rule against rebuilding what BMAD already solved.**

Reasoning: RPF's value proposition lives precisely in the enforcement layer (blind FEV, risk-owning human, cost blocks) and the recursive product structure. §4/§6/§8 show these cannot be *enforced* from inside BMAD — its hooks are prompts running in the producer's context, and there is no runtime to meter anything. A governance module on BMAD (Option 2) would demo well and enforce nothing; that is worse than nothing for a framework whose pitch is accountability. Full adoption (Option 3) deletes the product.

But standalone must not mean from-scratch. BMAD has already paid for three generations of lessons in the exact layer RPF should not innovate on: agent packaging (converged on Anthropic skills — adopt), customization (TOML sidecar + merge rules — adopt), working memory (append-only memlog with atomic writes — vendor the file, it's MIT), artifact handoff (workspace + status YAML — adopt shape), and template craft (brief/PRD/story templates — adapt freely). Where a BMAD workflow fits a leaf task, RPF atoms can even *invoke* installed BMAD skills as executors — interop, not integration.

If instead the plan were standalone-everything, including re-authoring persona/workflow content from zero: that would be a mistake — months of prompt-craft to reach parity with a free MIT library, with zero strategic gain. The moat is the harness. Build only the harness.
