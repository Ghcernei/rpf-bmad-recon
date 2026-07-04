# rpf-bmad-recon

Reconnaissance of **BMAD-METHOD v6.10.0** as decision input for the RPF build-vs-reuse gate (ATOM-000).

**Verdict headline: build the RPF harness standalone; steal BMAD's skeleton wholesale.**
BMAD's content layer is mature and MIT-licensed (46 workflows, excellent Anthropic-skills packaging, TOML customization, append-only memlog). But RPF's three differentiators — recursive product decomposition, enforced blind FEV verification, and cost accountability — are exactly BMAD's three structural holes, and two of them cannot be enforced from inside it: all BMAD hooks run as prompts in the producer agent's own session, and there is no runtime to meter or gate anything. A governance module on top would be advisory theater. Recommended: Option 1 — standalone harness, vendored BMAD conventions, optional interop with BMAD skills as leaf executors.

- [REPORT.md](REPORT.md) — full findings (9 topics + verdict), all claims file-cited
- [TESTRUN.md](TESTRUN.md) — log of a real headless run of `bmad-product-brief` on a hypothetical BNPL business task
- [EVIDENCE/](EVIDENCE/) — copied real files from the installed sandbox (agent def, workflow, templates, DoD checklist, memlog.py)
- [RESULT.md](RESULT.md) — atom completion report with cost block

Test content is hypothetical; sandbox at `~/rpf-recon/bmad-sandbox/`, nothing installed globally.
