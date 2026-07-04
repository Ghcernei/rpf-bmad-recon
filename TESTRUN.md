# BMAD-METHOD v6 Test Run Log — bmad-product-brief (headless)

- Date: 05.07.2026
- Sandbox: `/Users/ghcernei/rpf-recon/bmad-sandbox` (BMAD installer v6.10.0 per config header)
- Task: headless Create-mode product brief for a hypothetical "Health Pay Later" BNPL feature (medical-bill installments at point of payment)
- Runner: Claude Code acting as the skill runtime, following SKILL.md literally

## (a) Chronological command log

| # | Command | Outcome |
|---|---------|---------|
| 1 | `Read .claude/skills/bmad-product-brief/SKILL.md` + `ls` sandbox root / `_bmad` | OK — skill and BMAD tree present |
| 2 | `uv run _bmad/scripts/resolve_customization.py --skill .claude/skills/bmad-product-brief --key workflow` | **OK (exit 0)** — returned workflow JSON: empty prepend/append steps, `persistent_facts: ["file:{project-root}/**/project-context.md"]`, `brief_output_path: {planning_artifacts}/briefs`, `run_folder_pattern: brief-{project_name}-{date}`, doc_standards = 2 editorial skills, empty external_sources/handoffs, empty on_complete |
| 3 | `Read _bmad/bmm/config.yaml` | OK — user_name=<local-username>, project_name=bmad-sandbox, language=English, planning_artifacts=`{project-root}/_bmad-output/planning-artifacts` |
| 4 | `find . -name project-context.md` (persistent_facts glob) | **No matches** — fact set empty (noted, not an error) |
| 5 | `ls _bmad/bmm/config.user.yaml` | Not present (skill says "if present" — OK) |
| 6 | `ls` skill assets + scripts; `Read assets/brief-template.md` | OK — template loaded; memlog.py/resolve_config.py/resolve_customization.py present |
| 7 | `mkdir -p .../briefs/brief-bmad-sandbox-2026-07-05` + `uv run _bmad/scripts/memlog.py init --workspace <ws> --field topic="Health Pay Later (BNPL for medical bills)"` | **OK** — `{"ok": true, "entries": 0}`, `.memlog.md` created with YAML header |
| 8 | Write `brief.md` (YAML frontmatter: title/status draft/created/updated) | OK |
| 9 | 8× `uv run _bmad/scripts/memlog.py append --workspace <ws> --type <event/decision/assumption> --text ...` | **All OK** — entries 1–8, atomic appends confirmed by JSON output |
| 10 | Write `addendum.md` (risk-carrier options, regulatory checklist, parked ideas, evidence-quality note) | OK |
| 11 | `ls .claude/skills/` — verify doc_standards + bmad-help skills exist | OK — `bmad-editorial-review-structure`, `bmad-editorial-review-prose`, `bmad-help` all installed |
| 12 | `cat .memlog.md` (read-back audit, permitted "to resume or audit") | OK — 8 entries + header |
| 13 | Read both editorial SKILL.md files; spawned **2 parallel subagents** (structure pass, prose pass) per Finalize step 2 | OK — structure pass: 5 recommendations; prose pass: 1 fix (jargon in addendum), brief clean |
| 14 | 4× `Edit` applying accepted editorial fixes (ES paragraph split + [ASSUMPTION] legend, UX differentiator tightened, Scope regulatory detail condensed to one line, addendum "headless" jargon fix) | OK |
| 15 | 3× `memlog.py append` logging polish results + declined recommendations + empty-handoffs note; `wc -w brief.md` → 740 words (~1 printed page) | OK — entries 9–11 |
| 16 | Emitted final JSON status block (status=complete, intent=create) | OK |

**No script failures.** No fallback paths (customize.toml direct read) were needed.

## (b) Files created

All under `/Users/ghcernei/rpf-recon/bmad-sandbox/_bmad-output/planning-artifacts/briefs/brief-bmad-sandbox-2026-07-05/`:

1. `brief.md` — the product brief, YAML frontmatter, `status: draft`, 740 words, 8 template sections, 4 [ASSUMPTION] tags
2. `.memlog.md` — 11 append-only entries (3 assumptions, 4 decisions, 4 events), all via `memlog.py`, never by hand
3. `addendum.md` — downstream detail: risk-carrier options matrix, regulatory scoping checklist, parked v2+ ideas, evidence-quality caveat

Plus this log: `/Users/ghcernei/rpf-recon/testrun-log.md` (outside skill scope, per test instructions).

## (c) Deviations, failures, friction

- **No hard failures.** Both BMAD scripts (`resolve_customization.py`, `memlog.py`) ran cleanly under `uv run` on first try; JSON outputs are clear and machine-checkable.
- **Web-research subagents skipped** by test instruction (Discovery says to spawn them "during the dump"). Logged as memlog event; evidence-quality caveat placed in addendum. In a real headless run this materially weakens the brief — the skill has no explicit headless policy for whether research fan-out is mandatory or optional.
- **Discovery is conversation-shaped; headless mode hollows it out.** The section's core mechanics (brain dump, "anything else?", stakes read, Fast/Coaching path offer) assume a human. Headless mode says "do not ask" but never says which Discovery obligations survive. I auto-selected Fast path by inference — reasonable, but the skill leaves it to the runtime's judgment.
- **Placeholder resolution is entirely convention-based.** `{project-root}`, `{skill-root}`, `{doc_workspace}`, `{date}` are resolved by the reader, not by any script. `{date}` format for `run_folder_pattern` is unspecified — I chose ISO (2026-07-05); another runtime might produce `05.07.2026` and fracture resume-by-folder-name continuity.
- **`persistent_facts` glob matched nothing** (`**/project-context.md` absent in a fresh install). Silent no-op; fine, but a first-time user gets no signal that the mechanism exists and is idle.
- **`bmad-help` invocation (Finalize step 4) not executable headless** — it is an interactive next-steps menu. Deviation: noted suggested next steps inline (bmad-prd, bmad-market-research) instead of invoking.
- **memlog init created the workspace file but not the brief skeleton** — "Persistence is real-time" (workspace + skeleton + memlog exist at intent confirmation) is a prose constraint the runtime must remember to enforce; nothing scripts it.
- **Minor ambiguity:** Create-mode says seed memlog with `--field topic="<product>"`; Update-mode omits the field. Whether `--field` accepts arbitrary keys is undocumented in the SKILL (worked fine here).
- **Editorial subagents disagreed with the length target definition** ("1 page" = 500 words vs ~740 words printed page). SKILL says "1-2 pages" so I kept 740 and logged the declined recommendation — but a stricter runtime could loop on this.

## (d) Final JSON status block

```json
{
  "status": "complete",
  "intent": "create",
  "brief": "/Users/ghcernei/rpf-recon/bmad-sandbox/_bmad-output/planning-artifacts/briefs/brief-bmad-sandbox-2026-07-05/brief.md",
  "addendum": "/Users/ghcernei/rpf-recon/bmad-sandbox/_bmad-output/planning-artifacts/briefs/brief-bmad-sandbox-2026-07-05/addendum.md",
  "memlog": "/Users/ghcernei/rpf-recon/bmad-sandbox/_bmad-output/planning-artifacts/briefs/brief-bmad-sandbox-2026-07-05/.memlog.md",
  "open_questions": [
    "Regulatory scoping (consumer-credit licensing, medical-debt rules, health-adjacent data privacy) is a gating pre-build workstream",
    "Attach-rate target X% must be set from platform checkout baseline data",
    "Risk-carrier choice (partner lender vs own regulated entity) assumed, not decided",
    "No web research performed — market/competitor claims unvalidated"
  ],
  "external_handoffs": []
}
```

## (e) Honest assessment

- **The scaffolding genuinely added value for a non-coding business task.** The template's "drop sections that don't earn their place / don't fabricate moats" ethos produced a more honest brief than a naive "write me a brief" prompt would — the forced [ASSUMPTION] tagging and the addendum split (brief = decision surface, addendum = downstream depth) are the two highest-value mechanics.
- **The memlog is the standout engineering idea.** An append-only, script-mediated audit trail of decisions/assumptions/overrides makes the run resumable and auditable, and the "whatever isn't logged is lost on resume" framing correctly disciplines the runtime. The scripts worked flawlessly.
- **Headless mode is under-specified relative to the skill's soul.** 80% of the SKILL's prose is coaching philosophy ("make them sweat", stakes reading, path choice) that evaporates headless; what remains is a solid but thin pipeline. A dedicated headless checklist (which Discovery steps are mandatory, research policy, path default) would remove most judgment calls.
- **Activation ceremony was cheap and worked, but is mostly indirection for a vanilla install.** With empty prepend/append/external_sources/handoffs and a no-match persistent_facts glob, 4 of 6 activation steps were no-ops. The layering pays off only in a customized org install; in a fresh one it reads as overhead.
- **Doc-standards-as-parallel-subagents felt forced for a 740-word document.** Two subagents (~126K tokens combined) to propose an ES paragraph break and one jargon fix is poor economics at this size; it would earn its keep on a 5-page brief or when org style guides are wired in.
- **Placeholder-by-convention is the fragility point.** Nothing validates `{date}` format, workspace naming, or that the runtime actually wrote frontmatter — two different runtimes could produce incompatible workspaces for the same project. A tiny `workspace init` script (like memlog.py) would close this.
- **Nothing broke.** Zero script failures, zero fallbacks; the framework's file layout, config resolution, and output conventions were coherent end-to-end.
- **Net verdict:** for business/strategy artifacts, BMAD's value is discipline (assumptions surfaced, decisions logged, scope split), not automation — headless it behaves like a well-structured prompt pack with a good audit trail, and it is at its best when a human is in the loop to be coached.
