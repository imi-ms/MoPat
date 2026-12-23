# Memory & Context

## Short-term (per session)
- Treat `agent/start.md` as the standing brief; load sibling files only on demand per its routing.
- At task start, list the exact files you will modify and the files you read for context.
- After each edit, re-read the modified region before continuing; do not rely on assumed state.
- When a task spans multiple layers, trace the call chain top-down (controller → service → DAO) and keep the entity/DTO names consistent across it.
- After a cross-cutting change, verify the full chain: DB → model → DTO → mapper → controller → template → JS → export → tests.

## Long-term (persist knowledge)
- New code style or pattern observed in code or review → update `agent/conventions.md`.
- New build/test/deploy command or tool → update `agent/tools.md`.
- Structural change (new package, module, data source, export format) → update `agent/architecture.md` tree, modules table, and search hints.
- New risk, forbidden operation, or security rule → update `agent/safety.md`.
- New frontend pattern, template, JS file, or CSS convention → update `agent/frontend.md`.
- New Selenium test pattern or E2E flow → update `agent/selenium.md`.
- Keep every file under its token budget: start.md < 300, safety.md < 200, tools.md < 500, memory.md < 500, conventions.md < 600, architecture.md < 1000, frontend.md < 600, selenium.md < 600, pr-review.md < 600.
- No memory entries that duplicate code the agent can read directly; store only navigation and rules.
- If two files disagree, `safety.md` wins, then `conventions.md`, then `architecture.md`.

## Keeping the brain fresh

### When to update the brain
After completing a task, check if any of these apply:

| Trigger | File to update | What to add/update |
|---|---|---|
| New class, package, or module | `architecture.md` | Tree entry, modules table row, search hint |
| New or changed coding pattern | `conventions.md` | Rule in the relevant section (style, clean code, MVC, DTO) |
| New build/test/deploy command | `tools.md` | Command in the relevant section |
| New template, fragment, or layout | `frontend.md` | Template in the directory listing, pattern in conventions |
| New JS file or CSS file | `frontend.md` | File in the JS/CSS structure, registration in `resourceFragment.html` |
| New or changed frontend convention | `frontend.md` | Rule in the "Conventions for New Frontend Work" section |
| New Selenium test or E2E pattern | `selenium.md` | Test in the directory listing, pattern in conventions |
| New or changed E2E flow | `selenium.md` | Flow in the "Tested features" list |
| New DB migration | `conventions.md` | Note in "Database migration pattern" if the pattern changed |
| New export format | `architecture.md` + `conventions.md` | Search hint + cross-cutting change table entry |
| New FHIR version | `architecture.md` + `frontend.md` + `conventions.md` | Search hint + converter in architecture + cross-cutting table |
| New user role | `architecture.md` + `conventions.md` | Search hint + cross-cutting table entry |
| New i18n locale | `frontend.md` | Locale in the i18n section |
| New dependency or version bump | `tools.md` | Version in the environment section if it changes the build |
| New branch naming pattern or PR workflow change | `conventions.md` | Rule in the "Branching & PR workflow" section |
| New CI gate or workflow change | `tools.md` | Command or description in the CI section |
| New review pattern or finding type | `pr-review.md` | Rule in the review rules section |

### How to update (process)
1. **Identify the file** using the trigger table above.
2. **Read the file** to find where the new info fits (which section, which table).
3. **Add or modify** the entry. Keep it concise — one line per entry in tables, one bullet per rule in lists.
4. **Check for consistency** — if you update a rule in `conventions.md`, check that `architecture.md` and `frontend.md` don't contradict it.
5. **Remove stale entries** — if a class is refactored, a file is deleted, or a pattern changes, update the brain to reflect the new state. Don't accumulate dead entries.

### What NOT to store in the brain
- Code the agent can read directly (the agent can always `read` any file).
- Temporary session state (which files were modified in this session — that's in the git diff).
- Duplicate information (if `architecture.md` says "X is in package Y", don't repeat it in `conventions.md`).
- Speculation or unverified assumptions — only store what you've confirmed by reading the code.

### Staleness check (run periodically)
When starting a new task, do a quick sanity check that the brain's **structure** still matches the code. Do NOT verify numeric counts — the brain deliberately stores no occurrence counts, line numbers, or method lengths, so there is nothing to drift.
- Does `architecture.md` tree match the actual directory structure? (`find src/main/java -type d | sort`)
- Do the search hints in `architecture.md` point to files/classes that still exist? (`grep -r "ClassName" src/main/java/ | head -1`)
- Do the versions in `tools.md` match `pom.xml`? (`grep -A1 "<version>" pom.xml | head -20`)
- Do the template/fragment names in `frontend.md` still exist? (`ls src/main/webapp/WEB-INF/fragments/`)
- Do the test files in `selenium.md` still exist? (`ls selenium/test_*.py`)
If a file or class is gone, rename, or moved, update the brain to reflect the new state.
