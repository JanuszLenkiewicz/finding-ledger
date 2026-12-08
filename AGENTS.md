Instructions for AI agents. Two audiences, two sections: agents **contributing
to this repository**, and agents **using the library** inside their own
pipelines (the more common case — this library was built by an agent, for
agent-run loops).

---

## 🎙️ Głosówki na MacBooku Pro: zawsze lokalnie, głos M3, tempo 1.15 (decyzja Janusza 2026-12-08)

Dotyczy każdego agenta (Claude, Gemini w Antigravity, Codex) i każdego projektu. Gdy nagrywasz głosówkę albo lektora na **MacBooku Pro** (`hostname -s` = `MBP-Janusz`, `scutil --get ComputerName` = „MacBook Pro (Janusz)”), nagranie powstaje **lokalnie**: model Supertonic na CPU, bez wysyłania tekstu do chmury, **bez Fenrira i bez innych głosów chmurowych**.

- **Głos: zawsze `M3`, tempo `1.15`, lektor dwujęzyczny** (polskie zdania po polsku, angielskie nazwy i terminy po angielsku). Janusz 8.12.2026: *„to jest super głos… zawsze tym głosem”*.
- **Komenda** (jedyna dozwolona dla nagrania jednym głosem):
  ```bash
  caffeinate -dimsu ~/localhost/reparse/voice-training/klon/gotowe-glosy/.venv-super/bin/python \
    ~/localhost/ai-engineer/glosowki/_narzedzia/glosowka_dwujezyczna.py tekst.txt wynik.mp3 --glos M3 --tempo 1.15 < /dev/null
  ```
- **Inne głosy tylko wtedy, gdy w nagraniu rozmawia kilka osób** (dialog, dyskusja, scenka): wtedy jedna z postaci mówi głosem M3, a pozostałe innymi głosami Supertonic (`M1`, `M2`, `M4`, `M5`, `F1`–`F5`), w tym samym tempie 1.15. Nagranie z jednym głosem = zawsze M3.
- **Nie używaj** na MacBooku: Fenrira (`google-tts`), ElevenLabs, głosów Gemini/Google TTS ani innych chmurowych, domyślnego `M1` ze skilla `glosowka-lokalna`, tempa 1.0. Wyjątek: Janusz wprost poprosi o inny głos albo o swój klon (`--klon`, „nagraj MOIM głosem”).
- **Mac Mini, crony i maszyny bez modeli lokalnych:** tam zostaje Fenrir (`~/.local/bin/google-tts --male`).
- Wysyłka na Telegram: skill `telegram` (`~/localhost/codex/scripts/send_telegram_audio.py --mode voice`).

## Part 1 — Agents working on this repository

### Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
```

### Checks (both must pass before any commit)

```bash
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check src tests examples conftest.py
```

### Conventions

- **English only** — code, comments, docs, commit messages.
- **Line length 100**, ruff rules `E,F,W,I,UP,B,SIM` (configured in `pyproject.toml`).
- **`src/` layout**: code in `src/findingledger/`, never at the repo root.
- **One runtime dependency** (`pyyaml`). New dependencies need a strong
  justification; anything optional goes into `[project.optional-dependencies]`.
  **Adapters are stdlib-only**: a foreign tool's *output file* is the contract,
  never its SDK, so integrating it must not add an install. Where an SDK is
  unavoidable (pushing Langfuse scores), import it lazily inside the one
  function that needs it and keep the offline path (`--dry-run`, payload
  building) working without it.
- **Any change to ledger parsing or editing ships with a test on a *dirty*,
  hand-written format variant.** Real ledgers are irregular: `3× — dates`,
  `26×/29 issues (partial list)`, emoji status tokens, localized field names.
- Update `CHANGELOG.md` (Keep a Changelog) when behavior or decisions change.

### Architectural invariants (do not "fix" these)

1. **The ledger is a human-owned markdown document.** Only surgical edits —
   never regenerate the file from the data model. Hand-written prose must
   survive every operation.
2. **Write little.** Threshold escalation is *reported*
   (`MergeReport.escalation_due`), never applied. Severity is a human call.
3. **A failing `open` case exits 0.** That is deliberate: a test written
   before the fix must not break CI or a cron job. Only `regression` and
   `sanity` failures are alarms (exit 1).
4. **Git is the metrics store.** Trends come from audit-file frontmatter.
   No database, no server, no background process.
5. **Declared count wins when present.** `LedgerItem.count = declared_count or
   len(occurrences)` — a hand-written `N×` can be *lower* than the parsed date
   list (prose restates a date while describing a pattern, or an evidence path
   repeats one) or *higher* (representative dates only, e.g. `26× (all except
   ...)`); either way the human-written number is authoritative. Dates are
   deduplicated by first appearance before counting. No `N×` at all (a
   continuous-period note) falls back to the number of unique dates.
6. **A derived signature is a symptom, and the code says so.** Adapters that
   cannot read an explicit signature (promptfoo `metadata.signature`, a JUnit
   property, a `finding` marker) derive one from the case id and mark mined
   candidates `root_cause: unknown`. Never make a derived signature look like a
   diagnosis — the whole priority signal depends on one signature meaning one
   mechanism.
7. **A side effect never happens by inference.** `import_tool_output` and
   `alert` default to `dry_run=true` over MCP; a dry run must leave nothing
   behind (it does not move the Ragas baseline either); a failed alert channel
   returns an error in its receipt instead of raising, because the finding is
   already safe in the ledger and a crashed notifier must not take the run
   down with it.

---

## Part 2 — Agents using the library

You are likely an auditor, reviewer, or pipeline agent that just found defects
and needs them to survive past your context window. That is what this library
is for: **findings become a deduplicated, prioritized, git-tracked backlog,
and fixed defects become permanent regression guards.**

### Install and point it at a project

```bash
pip install -e /path/to/finding-ledger
```

Each project self-describes with `findingledger.yaml` at its root:

```yaml
name: my-project
description: What this pipeline does
ledger: bugfix/backlog.md
cases: eval/cases
audits: audits/
alerts:                     # optional: defaults for `findingledger alert`
  channel: command          # stdout | file | webhook | command | none
  command: telegram-send --stdin
  min_severity: critical
```

An optional machine-level registry (`~/.config/findingledger/projects.yaml`)
maps names to paths so you can say `newsletter` instead of a full path.

### Recipe A — after an audit: record what you found

Write findings to JSON, then merge. The signature is the important part:
**name the mechanism, not the symptom**, so the same defect found tomorrow
lands on the same item instead of creating a duplicate.

```json
[{
  "signature": "B1-detail-beyond-source",
  "date": "2026-08-08",
  "title": "Detail added under a real citation",
  "severity": "critical",
  "class": "B1",
  "symptom": "Paraphrase rounds a source list up to a category.",
  "evidence": "Quote + path + counterexample from the cited source.",
  "root_cause": "Generative rounding to the popular notion.",
  "fix_direction": "Prompt rule: only facts pointable-at in the source.",
  "verification": "eval/cases/b1-source-fidelity.yaml"
}]
```

```bash
findingledger merge --ledger bugfix/backlog.md --findings findings.json
```

The result tells you what was `created`, `updated` (counter bumped),
`unchanged` (same date already recorded — merging twice is safe) and
`escalation_due` (threshold reached: **report it to the human, do not
re-prioritize on your own**).

### Recipe B — write the test before the fix

For any open item, add a golden case with status `open`. It is allowed to
fail; it exists so success has a definition before anyone touches the prompt.

```yaml
id: b1-source-fidelity
status: open              # regression | open | sanity
backlog: B1-detail-beyond-source
since: 2026-08-08
rubric: |                 # or `check: <assertion-id>` for deterministic checks
  Every detail must be pointable-at in the cited source.
```

### Recipe C — after a fix lands: close the loop

```bash
findingledger fixed --ledger bugfix/backlog.md B1-detail-beyond-source \
  --note "prompt rule added, commit abc123"
findingledger graduate --cases eval/cases b1-source-fidelity
```

The case is now `regression`: if it ever fails again, that is an alarm.

### Recipe D — you were wrong

False positives are first-class. Retract instead of deleting — the history of
what the audit claimed stays visible.

```bash
findingledger retract --ledger bugfix/backlog.md PWT-01-repeat \
  --note "deliberate follow-up, not a repetition"
```

### Recipe E — check and report

```bash
findingledger check --cases eval/cases --results results.json   # exit 1 = alarm
findingledger trend --audits audits/ --window 7
findingledger report -o report.html                             # all projects
```

### Recipe F — someone else's tool already found the defects

You rarely have to transcribe results by hand. If the project runs promptfoo,
DeepEval, plain pytest (JUnit XML) or Ragas, read its output file directly —
the format is sniffed, so `--format` is only an override:

```bash
findingledger check  --project newsletter --results promptfoo-output.json
findingledger import --project newsletter --input promptfoo-output.json --dry-run
```

**Always `--dry-run` first, and read what comes back.** A finding whose
signature was *derived* (`promptfoo-gc-07`) names a symptom; before writing it,
try to name the mechanism instead — then either merge your corrected list with
`merge_findings`, or better, put the good signature into the test's metadata
(`metadata.signature` in promptfoo, `additional_metadata` in DeepEval, a
`findingledger_signature` property in JUnit) so every future run lands on the
right item by itself.

Traces and spans (`--format traces` / `spans`) are *mining*: they produce
candidates with `root_cause: unknown`, grouped by operation. Treat them as a
review queue, not as findings — rename before recording.

### Recipe G — notify, but only when it is worth it

```bash
findingledger alert --project newsletter --audit "audits/$(date +%F)-audit.md"
```

Silence is the normal outcome (`alerted: false`). Do **not** implement alerting
by deciding, in your own reasoning, that something is worth sending: run this
step unconditionally and let the frontmatter decide. A model that "knows" it
should notify the human is exactly what failed in production and caused this
command to exist.

### Working through MCP

If the host supports MCP, run `findingledger-mcp` (requires
`pip install "finding-ledger[mcp]"`) and use the tools instead of the CLI:
`list_projects`, `project_status`, `project_paths`, `ledger_items`,
`merge_findings`, `mark_fixed`, `retract_finding`, `graduate_case`,
`check_cases`, `check_results_file`, `import_tool_output`, `audit_trend`,
`alert`, `quality_scores`, `build_report`. Same semantics, structured
arguments. `import_tool_output` and `alert` default to `dry_run=true` — flip
that only when the human has seen what you are about to write or send.

### Rules for agents

- **Read before you write.** `project_status` / `ledger_items` first — an
  existing signature must be reused, not duplicated with a new name.
- **Every finding carries evidence**: a literal quote, a path, and a
  counterexample from the contract or an external source. Findings without
  evidence are expensive for humans to review and get deleted.
- **Do not invent severity inflation.** Escalation past the threshold is a
  recommendation you surface, not a change you make.
- **Never edit the ledger with free-form text tools** (sed, full-file
  rewrites, "regenerate the backlog"). Use the CLI/MCP operations; they are
  surgical by construction and preserve human prose.
- **Do not delete items.** Use `retract` or `fixed`.
- Write operations change files in someone's repository: run them when the
  task calls for it, and report exactly which signatures you touched.

## ⛔ Sprzątanie tymczasowych gałęzi i worktree (decyzja Janusza 7.12.2026)

Po scaleniu (`merge`) gałęzi tymczasowej lub roboczej do `main` albo gdy gałąź przestaje być potrzebna, **usuwaj ją od razu bez pytania Janusza** (`git branch -d <gałąź>`, a dla worktree najpierw `git worktree remove <ścieżka>`).
- Usuwaj wyłącznie gałęzie już scalone z `main` (lub wyraźnie porzucone w tej samej sesji) oraz worktree z czystym `git status`, w których nie pracuje inny wątek/proces.
- Nie pytaj Janusza o zgodę na posprzątanie własnej, niepotrzebnej już gałęzi — sprzątaj automatycznie na końcu zadania. Nigdy nie usuwaj `main` ani cudzych niescalonych gałęzi.

---

# Project: finding-ledger — the finding-lifecycle layer for LLM evaluation

The maintainer keeps a working journal in `MEMORY.md` — current state, design
decisions, open threads. It is **local and untracked** (it records operational
detail from the consuming projects), so it exists only in a working copy that
has one. Read and update it when it is there; when it is not, `CHANGELOG.md`
and this file carry everything a contributor needs.

## What this is

A Python library (package `findingledger`) extracted from two production
implementations of the same method: a trading-mentor platform (promptfoo +
Langfuse + a cumulative bugfix ledger) and an unattended daily-newsletter
pipeline (deterministic lint + LLM auditor + ledger). Origin story and market
analysis live in the consumer projects' design docs.

**Positioning: complements promptfoo/DeepEval/Langfuse — does NOT compete.**
Those tools answer "did the tests pass?" and "what did production do?". This
library owns only the finding lifecycle:

```
audit finds a defect → deduplicated into a ledger by ROOT-CAUSE SIGNATURE (mechanism, not symptom)
→ occurrence counter = priority weight; threshold → escalation recommendation
→ golden case written BEFORE the fix (status: open — allowed to fail)
→ fix → case graduates to regression (a FAIL now means the bug is back: alarm)
→ false positives: RETRACTED with history, never deleted
```

## Design principles (non-negotiable)

1. **The ledger is a markdown document owned by humans, kept in git.** The
   library performs surgical edits only (bump a counter, flip a status token,
   add a note) — it NEVER regenerates the file. Hand-written prose must survive.
2. **Write little**: escalation past the threshold is REPORTED, never applied.
3. **Tri-state cases** `regression`/`open`/`sanity`; a failing `open` case
   exits 0 (a test written before the fix must not break CI/cron).
4. **Git is the metrics store**: trends come from audit-file frontmatter,
   zero external infrastructure.
5. **Tolerant parser, declared count authoritative** — hand-written ledgers
   contain formats like `26×/29 issues (partial dates)`; the `N×` in the file
   wins over the number of listed dates.
6. Single runtime dependency: `pyyaml`. Do not add dependencies without a
   strong reason. **Adapters read a foreign tool's output file, never import
   its SDK** — integrating promptfoo/DeepEval/Ragas/Phoenix costs no install.
   The one unavoidable SDK (`langfuse`, for *pushing* scores) is an optional
   extra imported lazily, and the offline path must keep working without it.
7. **A derived signature names a symptom and must say so.** Adapters prefer an
   explicit signature from the tool's metadata; what they derive is a starting
   point for a human rename, and trace/span mining files candidates with
   `root_cause: unknown`. One signature = one mechanism is what makes the
   counters mean anything.

## Structure

- `src/findingledger/` — code (PyPA src-layout): `models.py`, `ledger.py`,
  `cases.py`, `audits.py`, `report.py`, `service.py`, `cli.py`,
  `mcp_server.py` (optional extra), `pytest_plugin.py` (`pytest11` entry
  point), `adapters/` (foreign tools in, lifecycle state out), `py.typed`
- `tests/` — pytest; `examples/` — runnable examples; `examples/ci/` —
  copy-ready workflows; `conftest.py` at the root enables `pytester`
- `docs/` — documentation; `spec/` — specs for future features (written
  BEFORE implementation)
- `action.yml` — composite GitHub Action wrapping `findingledger check --github`
- `.github/workflows/ci.yml` — CI: pytest + ruff on 3.9/3.11/3.13, plus a job
  for the `[mcp]` extra and a step that runs every example
- Community files: CHANGELOG (Keep a Changelog), CONTRIBUTING, AGENTS.md,
  CODE_OF_CONDUCT, SECURITY, LICENSE (MIT), .editorconfig
- venv: `.venv` (`python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"`)

## Library consumers

The library code is curated ONLY here. Consuming projects install it
(`pip install -e <path-to-this-repo>`, or run `python -m findingledger.cli`),
never by copying code into themselves.

Each consumer keeps its own ledger, cases and audits and self-describes with a
`findingledger.yaml` at its root; the machine-level registry in
`~/.config/findingledger/projects.yaml` lists where they live. Which projects
those are is local configuration, deliberately not recorded in this repo.

## Working rules

- **Language: everything in this repository is English** — code, docs,
  CLAUDE.md, MEMORY.md, commit messages (decision 2026-08-08; the repo is
  headed for public release).
- **Git:** commit + push to main (no PRs) while private — the owner's solo
  standard. Tests and ruff must pass before every push.
- **Any change to ledger parsing/editing** ships with a test on a *dirty*,
  hand-written format variant — real ledgers are irregular.
- **Any change to an adapter** ships with a test on a *real-world irregular*
  sample: an old envelope, a foreign key spelling, a multiline failure message,
  a missing id. Tool output files are as irregular as ledgers.
- **Publishing** — releasing to PyPI or changing repository visibility — is the
  owner's decision, never automatic.

## Foldery robocze: informuj, pytaj, sprzątaj (reguła globalna Janusza, 2026-10-06)

Pełna reguła jest w `~/.claude/CLAUDE.md` (Claude) i `~/.codex/AGENTS.md` (Codex), w sekcji „Foldery robocze”. W skrócie:

- Nowy folder roboczy (kopia `git worktree`, klon, katalog tymczasowy w `~/localhost`, kopia subagenta) tworzysz tylko wtedy, gdy musisz. **Od razu mówisz o nim Januszowi:** ścieżka, po co i na jakiej gałęzi. Pliki tymczasowe trzymasz w scratchpadzie albo w `/tmp`.
- Po skończeniu pracy scalasz zmiany do `main` zgodnie z zasadami git tego projektu. **W raporcie końcowym wymieniasz utworzone foldery i pytasz, czy je usunąć, czy zostawić.** Sesje bez człowieka (crony, `claude -p`, `codex exec`) po scaleniu same usuwają swój folder i piszą o tym w raporcie.
- Nie usuwasz własnego `cwd`, folderu z niezacommitowanymi zmianami ani folderu, w którym pracuje inna sesja. Niescaloną pracę zostawiasz na gałęzi wypchniętej na `origin` i zgłaszasz Januszowi.

## ⛔ Sprzątanie tymczasowych gałęzi i worktree (decyzja Janusza 7.12.2026)

Po scaleniu (`merge`) gałęzi tymczasowej lub roboczej do `main` albo gdy gałąź przestaje być potrzebna, **usuwaj ją od razu bez pytania Janusza** (`git branch -d <gałąź>`, a dla worktree najpierw `git worktree remove <ścieżka>`).
- Usuwaj wyłącznie gałęzie już scalone z `main` (lub wyraźnie porzucone w tej samej sesji) oraz worktree z czystym `git status`, w których nie pracuje inny wątek/proces.
- Nie pytaj Janusza o zgodę na posprzątanie własnej, niepotrzebnej już gałęzi — sprzątaj automatycznie na końcu zadania. Nigdy nie usuwaj `main` ani cudzych niescalonych gałęzi.

## ⛔ Git workflow — praca na gałęzi odbitej od `main` i sprzątanie (obowiązuje wszystkich agentów)

- **Nigdy nie commituj prosto na `main`** (nadpisuje starsze zapisy „bezpośrednio do main” / „bez branchy”).
- Każdą zmianę rób na **nowej gałęzi odbitej od aktualnego `main`** (`git fetch origin && git checkout -b <kategoria>/<zadanie> origin/main`, a w repo bez `origin` od lokalnego `main`), tam testuj i commituj, a po zakończeniu scal ją do `main` (`merge`) i wypchnij (`push`).
- Gdy w tym samym katalogu pracuje inny wątek lub agent, **nie przełączaj gałęzi pod nogami** — utwórz `git worktree add` i zgłoś ścieżkę oraz gałąź Januszowi.
- **Sprzątanie tymczasowych gałęzi i worktree (decyzja Janusza 7.12.2026):** po scaleniu własnej gałęzi tymczasowej/roboczej do `main` (lub gdy przestaje być potrzebna) **usuwaj ją od razu bez pytania Janusza** (`git worktree remove <ścieżka>` dla czystego worktree + `git branch -d <gałąź>`). Nigdy nie usuwaj `main`, własnego aktywnego `cwd`, brudnych worktree ani cudzych niescalonych gałęzi.
