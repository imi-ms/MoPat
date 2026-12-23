# Safety

## Prohibited actions
- Do not delete files, branches, or database tables without explicit user approval.
- Do not modify `pom.xml`, `docker-compose.yml`, `Dockerfile`, or CI workflows without approval.
- Do not modify `db/installationInit*.sql` silently — schema changes need an entry in `db/update/` plus approval.
- Do not touch `target/`, `data/`, `mopat_*.log`, or `.idea/` shelf files.
- Do not commit, push, or create branches (the user handles git).

## Security
- No hardcoded secrets. Credentials live in env vars / `.env` / `/etc/mopat/config.properties`; never copy real values into code, tests, or logs.
- Never log patient data, answers, or passwords (production logs may contain sensitive info — keep messages generic).
- Validate and sanitize all user input via `validator/` classes; never concatenate user input into SQL or file paths.
- Respect the ACL model (`dao/user/Acl*.java`): check permissions before exposing data to a user; do not bypass `AuthService`/security filter chain.
- Passwords: use `PepperedBCryptPasswordEncoder` only; never store plain-text.

## Scope
- Modify only files inside the MoPat repository root.
- Keep changes minimal and inside the existing layer boundaries (controller / service / dao / model / io / validator).
- Medical data context: MoPat is NOT a certified medical device (research use only) — do not add clinical-safety claims, and preserve the disclaimer wording in documentation.
