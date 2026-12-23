# Tools & Commands

## Environment
- JDK 17, Maven, MariaDB/MySQL. Timezone: `Europe/Berlin`.
- App config: `src/main/resources/mopat.properties` (env-var placeholders), overridable at `/etc/mopat/config.properties`.

## Build
```bash
mvn clean install                 # full build; WAR at target/MoPat.war
mvn clean package -DskipTests     # skip tests
```

## Unit tests
Require a running MySQL with test data loaded first:
```bash
mysql -u root -p < db/installationInitTest.sql   # creates moPat_test etc.
mvn -B test                                       # runs all surefire tests
mvn test -Dtest=EncounterDaoImplTest              # single test class
```
Credentals for the test DB come from `src/test/resources` (`mopat-test.properties`); CI uses MariaDB with user `mopat`/`mopat` on localhost:3306.

## Run locally (Docker)
```bash
docker-compose up                  # app + DB, volumes under ./data
# app at http://localhost:8080 (initial admin: admin / admin123)
```

## Run manually (Tomcat 10+)
- Deploy `target/MoPat.war` (rename to `ROOT.war` for root path).
- Set `MOPAT_SMTP_HOST`, `MOPAT_SMTP_FROM`, `MOPAT_SMTP_TO` in `$CATALINA_BASE/bin/setenv.sh`.
- Raise `maxPartCount`/`maxParameterCount` to 2000 in `server.xml`.

## E2E (Selenium)
```bash
pip install -r selenium/requirements.txt
# Start the stack (pulls prebuilt webapp image from GHCR, or builds locally):
docker compose -f selenium/docker-compose.yml up -d
# Run a single test:
python3 selenium/test_login_admin.py
# Run all tests (each in its own process):
for f in selenium/test_*.py; do python3 "$f"; done
```
Each test file is self-contained: one `CustomTest(CustomChromeTest)` class per file. The `base_test.py` provides the driver lifecycle and helper initialization. Video recording is enabled via Selenoid's `selenoid/video-recorder`.

## CI
`.github/workflows/pr_checks.yml`: on every PR runs three jobs:

1. **`unit-tests`** — Maven test with MariaDB service, posts JUnit report as PR comment.
2. **`build-webapp-image`** — Builds and pushes `ghcr.io/imi-ms/mopat-testenv:pr-<number>` (Docker buildx with registry build cache `mopat-testenv:buildcache-v2`).
3. **`selenium-tests`** — **Matrix strategy**: one job per test file, `max-parallel` = number of test files, `fail-fast: false`. Each job pulls the prebuilt image from GHCR, starts Docker Compose with `--no-build --pull never`, runs the single test file, and uploads per-test artifacts (result log, browser logs, video recording — retained 7 days).

- **Concurrency group**: `test-pr-<PR number>` with `cancel-in-progress: true` (new pushes cancel running runs).

## Branching & PR workflow
- **Branch naming**: `<issue-number>-<kebab-case-description>` (e.g. `325-no-internet-connection-dialog-is-not-working-reliably`).
- **Release branches**: `v<MAJOR.MINOR.PATCH>` (e.g. `v3.3.9`). Created from the previous release branch or `main`.
- **Feature branches** are created from `main`. PRs target `main`.
- **Release PRs** merge a `vX.Y.Z` branch into `main` (e.g. `Merge pull request #337 from imi-ms/v3.3.9`).
- **Merge style**: standard merge commits (not squash, not rebase).
- **Renovate** (`renovate.json`) manages dependency updates automatically.
- **Version bump**: `pom.xml` + all `?version=` strings in `resourceFragment.html` and layout templates. Commit message: `Bumped version to X.Y.Z`.
- **Branch cleanup**: feature branches are deleted after merge. Release branches are kept.

## Useful one-liners
- Check app health: `curl -s -o /dev/null -w '%{http_code}' http://localhost:8080`
- DB dump: `mysqldump -u mopat -p moPat`
- Logs: `<TOMCAT_ROOT>/logs/` (logback: info/warn/error/debug split)
