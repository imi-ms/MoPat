# PR Review

## Workflow (no GitHub API access)

The agent never pushes to GitHub. The human stays in control of the final decision and posting.

1. **Fetch the ticket.** The branch name contains the ticket number (e.g. `325-no-internet-connection-dialog-is-not-working-reliably`). The human provides the ticket description and conversation (copied from GitHub or pasted into the session). The ticket's **Summary** and **Motivation** are the baseline for the review — the PR should implement exactly what the ticket describes. If the PR deviates from the ticket scope, flag it. If the ticket is not provided, note in the review that the scope check was skipped.
2. **Fetch the PR diff.** The human runs `git fetch origin <pr-branch>` (or provides the diff). The agent reads the diff locally:
   ```bash
   git log --oneline origin/<base>..origin/<pr-branch>   # commits
   git diff origin/<base>..origin/<pr-branch>             # full diff
   git diff --stat origin/<base>..origin/<pr-branch>     # summary
   ```
3. **Analyze** the diff against the review rules below, using the ticket as the reference for what was intended.
4. **Produce a structured review** (format below). The agent does NOT post it anywhere.
5. **Human decides**: copy the review into the PR, adjust, reject, or re-request. The agent never calls `gh`, `git push`, or any network command.

### What the agent may do during review
- Read any file in the repository for context.
- Run `git log`, `git diff`, `git show` on local refs.
- Search for related code, tests, or prior changes.
- Check if the diff matches the brain's conventions.
- Compare the diff against the ticket description and conversation (provided by the human) to verify the PR fulfills the intended scope.

### What the agent must NOT do
- Do NOT run `git push`, `gh pr review`, `gh pr comment`, or any command that talks to GitHub.
- Do NOT modify any files in the working tree.
- Do NOT assume the PR is correct — flag anything that is uncertain.

---

## Review rules

Evaluate every changed file against these categories. Group findings by severity.

### Blockers (must fix before merge)
- **Scope mismatch with ticket**: the PR does what the ticket does not ask for, or misses what the ticket requires. Compare the diff against the ticket's Summary, Motivation, and Scope. Flag additions beyond scope and omissions of required changes.
- **Missing tests**: new or changed behavior has no corresponding test (unit or E2E). Check: new controller method → no test? New service method → no test? New validator → no test? New question type → no Selenium test?
- **Security**: hardcoded credentials, unsanitized user input in SQL/file paths, missing `@PreAuthorize`, ACL bypass, plaintext passwords, logging of patient data or secrets.
- **Data integrity**: FK violations (insert/delete order), missing `@Transactional` on multi-write operations, raw JPQL string concatenation instead of parameterized queries.
- **Schema mismatch**: entity/DTO changed but `db/installationInit*.sql` not updated (or vice versa). Migration in `db/update/` missing.
- **Broken build**: import errors, missing method signatures, type mismatches that would fail compilation.

### Major (should fix)
- **Convention violations**: check against `conventions.md`:
  - Google Java Style (wildcard imports, line length >100, no Javadoc on new public methods)
  - MVC layering (business logic in controller, DAO calls from controller, no `@Transactional`)
  - Clean code (method >20 lines, >5 params, >3 nesting levels, magic numbers)
  - DTO rules (entities in DTO, `MultipartFile` in DTO, side effects in setters)
- **Cross-cutting completeness**: for a new question type, export format, entity field, FHIR version, or user role — check the full impact table in `conventions.md`. Flag any missing layer.
- **Frontend**: new template/JS/CSS not registered in `resourceFragment.html`, missing cache-busting version, `th:insert`/`th:replace` instead of `layout:insert`/`layout:replace`, CDN links, `fetch()` instead of jQuery AJAX.
- **i18n**: new user-facing text without `messages.get(#locale, ...)` fallback, missing locale variants.
- **Selenium**: new `test_*.py` file not added to the CI matrix in `pr_checks.yml`.

### Minor (nice to have)
- **Style nits**: trailing whitespace, inconsistent naming, commented-out code, TODO/FIXME left in.
- **Javadoc gaps**: existing methods touched without adding Javadoc.
- **Naming**: unclear variable/method names, `getIsX()` instead of `isX()`.
- **Documentation**: brain files (`agent/*.md`) not updated for structural changes.

### Positive callouts
- Explicitly note what is done well: clean separation, good test coverage, helpful commit messages, correct use of patterns.
- Keep it short — one line per positive, only if genuinely notable.

---

## Review output format

```markdown
## PR Review: <branch> → <base>

### Summary
<2–3 sentences: what the PR does, how it matches the ticket, overall assessment, merge readiness>

### Blockers
- [file:line] <issue> — <suggested fix>
  _(empty list → "None")_

### Major
- [file:line] <issue> — <suggested fix>
  _(empty list → "None")_

### Minor
- [file:line] <issue>
  _(empty list → "None")_

### Positive
- <what is done well>
  _(optional — omit if nothing stands out)_

### Verdict
- **Ready to merge** — no blockers, no major issues
- **Needs changes** — list the blocker/major count
- **Needs discussion** — architectural or design questions that need a human decision
```

### Rules for the output
- **Don't manufacture findings.** If the changes match the ticket and follow the conventions, the review should say so. An empty Blockers/Major list is a valid outcome. Only flag what is genuinely faulty or could be meaningfully improved.
- **File:line references** must be specific (`src/main/java/de/imi/mopat/controller/BundleController.java:42`).
- **Suggested fixes** should be concrete (show the code, not just "refactor this").
- **Severity is per issue, not per file.** A file can have both a blocker and a minor.
- **No speculation.** If unsure, say "needs verification" rather than asserting a bug.
- **Keep it scannable.** One line per finding. No paragraphs.
- **Verdict is mandatory.** The human should be able to decide in 5 seconds.

---

## Brain freshness after merges

**Always re-verify the agent brain (`agent/*.md`) when merging a branch.** The brain stores **structure, not numbers** — file paths, class/method names, directory trees, and rules. These drift as code changes land on `main`/`v<version>` (files renamed, classes moved, packages added). After every merge:

1. Run the structure sanity check in `agent/memory.md` (the `find`, `ls`, `grep -r` commands listed there).
2. If a file, class, or package the brain references has been renamed, moved, or deleted, update the brain to the new state.
3. Do **not** try to verify numeric counts — the brain deliberately contains no occurrence counts, line numbers, or method lengths, so there is nothing to count.

Do not assume the brain is current just because the branch you merged did not touch `agent/`. Structure drifts from code changes, not from brain changes.

---

## Special cases

### Version bump PRs (`Bumped version to X.Y.Z`)
- Check: `pom.xml` version updated.
- Check: all `?version=` strings in `resourceFragment.html` updated.
- Check: no other files should change (flag if they do).
- No test requirement.

### Dependency update PRs (Renovate)
- Check: `pom.xml` version change is the only change.
- Check: no code changes needed for the new version (if the API changed, flag it).
- No test requirement unless the dependency is a core framework (Spring, Hibernate, FHIR).

### Documentation-only PRs
- Check: content accuracy against the actual code.
- Check: no code files changed.
- No test requirement.
