# Selenium E2E Tests — MoPat

## Overview

Python `unittest` (stdlib, not pytest) with Selenium WebDriver 4.24.0 via Selenoid (remote Chrome). Each test runs as a **separate process** in its own Docker Compose stack. Tests run **in parallel** in CI (one job per test file, max 21 concurrent).

**No page-object pattern** — instead a **two-tier helper architecture**:
- `helper/<Feature>.py` — selectors class + Helper class + AssertHelper subclass
- `base_test.py` (293 lines) — base classes, driver setup, helper initialization
- `test_<feature>.py` (21 files) — one class per file, each inheriting `CustomChromeTest`

**No direct DB access.** Test data is created in the UI with timestamp-suffixed names and cleaned up in `finally` blocks.

---

## File Structure

```
selenium/
├── config/browsers.json            — Selenoid browser capabilities
├── docker-compose.yml              — selenoid + mariadb + webapp stack (pulls prebuilt image from GHCR)
├── helper/
│   ├── Authentication.py           — AuthHelper, AuthAssertHelper, selectors
│   ├── Bundle.py                   — BundleHelper, BundleSelectors
│   ├── Clinic.py                   — ClinicHelper, ClinicSelectors
│   ├── Condition.py                — ConditionHelper/AssertHelper, ConditionSelectors
│   ├── config.py                   — get_config() (mostly unused)
│   ├── Configuration.py            — ConfigurationHelper, ConfigurationSelectors
│   ├── Dashboard.py                — DashboardHelper, DashboardSelectors
│   ├── Encounter.py                — EncounterHelper, EncounterSelectors, enums
│   ├── ExportMapper.py             — ExportHelper, ExportSelectors
│   ├── Language.py                 — LanguageHelper, LanguageSelectors
│   ├── Login.py                    — LoginHelper (used in base_test.py)
│   ├── Navigation.py               — NavigationHelper, nav-bar/table selectors
│   ├── Preview.py                    — PreviewHelper, PreviewAssertHelper, PreviewSelectors, PREVIEW_PRESETS
│   ├── Question.py                 — QuestionHelper/AssertHelper, QuestionType enum (1594 lines)
│   ├── Questionnaire.py            — QuestionnaireHelper/AssertHelper
│   ├── Score.py                    — ScoreHelper/AssertHelper, ExpressionType
│   ├── SeleniumUtils.py            — Core utilities + Error/SearchBox selectors
│   ├── Statistic.py                — StatisticSelector (selectors only)
│   ├── Survey.py                   — SurveyHelper/AssertHelper, SurveySelectors
│   ├── User.py                     — UserHelper, UserSelector, EmailSelectors, UserRoles
│   └── test_images/                — test_logo.png, test_upload_image.png
├── resources/odm_mapping.xml       — ODM 1.3.2 template for export test
├── secrets/secret.json             — admin/admin123, user/user1234
├── requirements.txt                — selenium==4.24.0, webdriver-manager==4.0.2
├── base_test.py                    (293 lines) — shared base: IMISeleniumBaseTest, CustomTest,
│                                             IMISeleniumChromeTest, CustomChromeTest, CustomTestResult
└── test_*.py                       (21 files)   — one test class per file
```

---

## Test Architecture

### Base classes (in `base_test.py`)

| Class | Role |
|---|---|
| `IMISeleniumBaseTest` (ABC) | Driver lifecycle: `setUpClass` (load URL + secrets), `setUp` (create remote Chrome session per test), `tearDown` (quit driver), `run()` (Markdown output), helper initialization |
| `CustomTest(IMISeleniumBaseTest)` | Stub subclass — all test files inherit from this |
| `IMISeleniumChromeTest(IMISeleniumBaseTest)` | Driver factory: creates `RemoteWebDriver` with Selenoid capabilities (1920x1080, timestamped session name, **video recording enabled**, browser logs) |
| `CustomChromeTest(CustomTest, IMISeleniumChromeTest, unittest.TestCase)` | The actual executed base class (multiple inheritance) |
| `CustomTestResult` | Markdown summary printer (total/success/failed/errored + time) |

### Per-test-file pattern

Each `test_*.py` file follows this template:

```python
#!/usr/bin/env python3
import datetime, json, os, re, sys, time, traceback, unittest
from selenium.webdriver.common.by import By
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait
from selenium import webdriver

from base_test import CustomChromeTest
from helper.Login import LoginHelper
from helper.<Feature> import <Feature>Helper, <Feature>AssertHelper, <Feature>Selectors

loginHelper = LoginHelper()

class CustomTest(CustomChromeTest):
    def test_<feature>(self):
        # arrange: login, create data
        # act: perform action
        # assert: verify state
        # cleanup in finally block
```

Each file defines exactly one `CustomTest(CustomChromeTest)` class with one or more `test_*` methods. The class name is always `CustomTest` — the file is the unique identifier.

### Connection

- **URL**: `webapp-container:8080/` (Docker hostname, works inside the selenoid network; CI relies on this)
- **Credentials**: `secrets/secret.json` — `admin-username`/`admin-password`/`user-username`/`user-password`
- **Driver**: New remote Chrome session per test (no state sharing between tests)
- **Video**: Each session records a video via Selenoid's video recorder (`selenoid:options: {enableVideo: true, videoName: ...}`)
- **Browser logs**: Captured via `goog:loggingPrefs: {browser: "ALL"}`

### Helper pattern

Each `helper/<Feature>.py` contains:

```python
class <Feature>Selectors:
    """(By, value) tuples. Dynamic ones are lambda factories."""
    INPUT_NAME = (By.ID, "name")
    BUTTON_SAVE = (By.ID, "saveButton")
    ROW_ID = lambda row_id: (By.ID, f"row-{row_id}")

class <Feature>Helper:
    """Actions: create, edit, delete, navigate."""
    def __init__(self, driver, utils):
        self.driver = driver
        self.utils = utils

    def create_<feature>(self, name, ...):
        # Fill form, click save, return entity ID (from URL or DOM)

    def delete_<feature>(self, id):
        # Navigate to list, search, click delete, confirm modal

class <Feature>AssertHelper(<Feature>Helper):
    """Assertions: check visibility, validate fields, verify state."""
    def assert_<feature>_exists(self, name):
        # Wait for element, assert text
```

### Cross-wired utilities

`SeleniumUtils` (from `SeleniumUtils.py`) is the shared workhorse:
- `click_element(selector, timeout=20)` — wait → scroll → click, JS-click fallback on interception
- `fill_text_field` / `fill_number_field` / `clear_text_field`
- `fill_editable_div` — WYSIWYG: click, Ctrl+A+Delete, JS `innerHTML=''` fallback
- `toggle_checkbox(selector, enable)` — checks `is_selected()` first
- `select_dropdown(selector, value, method=VISIBLE_TEXT|VALUE|INDEX)`
- `search_item(name, type)` / `search_and_delete_item(name, id, type)` — the cleanup workhorse
- `check_visibility_of_element` / `check_presence_of_element` / `check_interactability_of_element`
- `handle_popup_alert(accept=True, timeout=2)`
- `set_value(name, steps)` — ARROW_UP presses for condition thresholds
- `drag_and_drop` — ActionChains for question reordering
- `scroll_to_element` / `scroll_to_bottom`

### `Preview.py` helper (486 lines)

Dedicated helper for the question preview modal:

- `PREVIEW_PRESETS` — dict of screen size presets: `phone-portrait`, `phone-landscape`, `tablet-portrait`, `tablet-landscape`, `laptop`, `desktop`, `fit`
- `PreviewSelectors` — selectors for `#previewButton`, `#preview-sizes-dropdown`, `#previewModal`, `#previewModalDialog`, `#previewFrame` (the iframe), all question type elements within the iframe
- `PreviewHelper` — actions: open preview, select size preset, interact with the rendered survey inside the iframe
- `PreviewAssertHelper(PreviewHelper)` — assertions on preview content (question title, options, body part image, etc.)
- `PreviewHelper` and `PreviewAssertHelper` are instantiated in `base_test.py` as `self.preview_helper` and `self.preview_assert_helper`

---

## Test Data

### Creation (in UI, not DB)

- **Unique names**: timestamp-suffixed — `Questionnaire {YYYY-MM-DD HH:MM:SS}`, `Test Bundle {timestamp}`, `Test Clinic {timestamp}`
- **IDs harvested from DOM**: row `id` attribute or `href` `id=` param after save
- **Static artifacts**: `helper/test_images/test_upload_image.png`, `test_logo.png`, `resources/odm_mapping.xml`

### Cleanup (`finally` blocks)

Dependency order: questionnaire → bundle → clinic (reverse of creation). `delete_scheduled_encounter` for encounter tests. Exception: `test_questionnaire_export_automatic_mapping` has no cleanup.

### No fixtures/factories

Data is created at runtime through the UI. No test DB, no SQLAlchemy, no pymysql.

---

## Waits & Timeouts

| Scenario | Timeout |
|---|---|
| Most explicit waits | 10s |
| URL change after save | 15s |
| `document.readyState == "complete"` | 30s |
| WYSIWYG editor ready | 30s |
| Negative existence check | 2s |
| `click_element` | 20s |

- **No retry decorators/loops.**
- **Page-load sync**: `WebDriverWait(...).until(lambda d: d.execute_script("return document.readyState") == "complete")` before manipulating dynamic sections.
- **DataTables**: search-box filter input → wait for `tbody tr` → `EC.url_changes` after save → extract ID from URL.
- **Sliders/dates**: JS `dispatchEvent` (`mousedown`/`mouseup`, `blur`, `change`, `valueAsDate`).

---

## Navigation

- **Admin view**: Click nav-bar items via `NavigationHelper` (IDs: `questionnaireDropdownLink`, `bundleLink`, `clinicLink`, `surveyDropdownLink`, `userDropdownLink`, `statisticDropdownLink`). Never direct URL (except initial `driver.get(base_url)`).
- **Mobile view**: Via "Execute Survey" nav link (`navigate_to_execute_survey()`).
- **Logout**: Context-aware — tries `#adminLogoutButton` then `#logoutButton` (mobile).

---

## Tested Features (21 test files)

| Area | File |
|---|---|
| Auth | `test_login_admin.py`, `test_admin_interface_login.py`, `test_admin_interface_index.py` |
| Questionnaires/Questions/Scores | `test_admin_interface_questionnaire_question_types_score.py` (all question types, table functionality, scores) |
| Conditions | `test_admin_interface_conditions.py` (threshold & trigger conditions, list+search, delete) |
| Bundles | `test_bundle_list.py`, `test_bundle_fill.py` (form fields, assign/remove, validation) |
| Clinics | `test_clinic_list.py`, `test_clinic_fill.py` (config options, assign bundles & users) |
| Encounters | `test_encounter_list.py`, `test_encounter_schedule.py` (schedule form, schedule a case, delete) |
| Users/Invitations | `test_user_list.py`, `test_invitation_edit.py`, `test_user_mail_to_all.py`, `test_invitation_list.py` |
| Configuration | `test_configuration_edit.py` (element-existence sweep over entire config page) |
| Statistics | `test_one_time_statistic.py` |
| Mobile survey | `test_mobile_encounter_interface_test.py` (full end-to-end survey flow) |
| Dashboard | `test_git_info.py` (git build version/branch/commit) |
| Export | `test_questionnaire_export_automatic_mapping.py` (ODM mapping, auto-map, clear, save) |
| Question preview | `test_question_preview_modal.py` (preview modal at multiple screen sizes, question type rendering) |

---

## Conventions for New Tests

### Adding a new test

1. Create a new file `selenium/test_<feature>.py`.
2. Copy the standard header: imports, `from base_test import CustomChromeTest`, `from helper.Login import LoginHelper`, `loginHelper = LoginHelper()`.
3. Define `class CustomTest(CustomChromeTest):` with one or more `test_*` methods.
4. Use existing helpers for setup (create questionnaire, bundle, clinic, etc.).
5. Use timestamp-suffixed names for uniqueness.
6. Wrap cleanup in a `finally` block.
7. Use `SeleniumUtils` methods for clicks, fills, and assertions.
8. Use explicit waits (`WebDriverWait`) — no raw `time.sleep` except for known flaky scenarios.
9. Assert specific error messages (German UI strings are expected).
10. Register the file in the `matrix.test_file` list in `.github/workflows/pr_checks.yml`.
11. Follow the existing pattern: arrange (login + create data) → act (perform action) → assert (verify state) → cleanup.

### Adding a new helper

1. Create `selenium/helper/<Feature>.py`.
2. Add `<Feature>Selectors` class with `(By, value)` tuples (use `lambda` for dynamic selectors).
3. Add `<Feature>Helper` class for actions (create, edit, delete, navigate).
4. Add `<Feature>AssertHelper(<Feature>Helper)` for assertions.
5. Import and instantiate in `base_test.py` `_initializeHelpers()`.
6. Use in test files via `self.<feature>_helper` / `self.<feature>_assert_helper`.

### Adding a new question type to tests

1. Add the type to the `QuestionType` enum in `helper/Question.py`.
2. Add selectors for the new type's form fields.
3. Add a `create_<type>_question()` method to `QuestionHelper`.
4. Add an `assert_<type>_question()` method to `QuestionAssertHelper`.
5. Include in the `test_admin_interface_questionnaire_question_types_score` loop (if not already excluded).
6. Add a mobile survey test for the new type in `SurveyHelper`.
7. Optionally add a preview test in `test_question_preview_modal.py` (using `PreviewAssertHelper`).

### Selector conventions

- Module-level plain classes of `(By, value)` tuples.
- Dynamic selectors are `lambda` callables: `ROW_ID = lambda row_id: (By.ID, f"row-{row_id}")`.
- Prefer `By.ID` over `By.CSS_SELECTOR` when possible.
- Use DataTable filter inputs for searching: `#<table>_filter input[type='search']`.
- Delete buttons: `remove<Thing>_{id}` (e.g., `removeQuestionnaire_123`).

### Error handling

- Helpers catch `TimeoutException`/`Exception` and re-raise as `Exception(f"Failed to ...: {e}")`.
- Tests wrap arrange/act steps in `try/except: self.fail(f"Failed to ...")`.
- Use `check_visibility_of_element(selector, message)` for existence assertions.

### CI

- Runs on every PR via `.github/workflows/pr_checks.yml`.
- Three jobs: `unit-tests` → `build-webapp-image` (pushes to GHCR) → `selenium-tests` (matrix: one job per test file, max 21 parallel).
- Each Selenium job pulls the prebuilt image from GHCR (`ghcr.io/imi-ms/mopat-testenv:pr-<number>`).
- Docker Compose stack: Selenoid (with video recorder) + MariaDB (with `db/` init scripts) + prebuilt webapp image.
- Readiness gates: `curl -f http://localhost:8080` and `curl -f http://localhost:4444/status`.
- Python 3.13, `pip install -r selenium/requirements.txt`.
- Each test file runs as a separate `python3 selenium/test_<name>.py` process.
- Per-test artifacts uploaded: results log, browser logs, video recording (retained 7 days).
- Concurrency group: `test-pr-<PR number>`, cancels in-progress runs on new pushes.

### Known issues

- `Login.py` is used (in `base_test.py` for `loginHelper`), but most test files use `AuthenticationHelper` instead.
- `helper/config.py` reads `secret.json` from CWD (unused).
- `Statistic.py` has no helper class (selectors only).
- `MAPPED_NODES` defined twice in `ExportMapper.py`.
- IMAGE, BODY_PART, BARCODE question types excluded from the per-type test loop.
- `test_questionnaire_export_automatic_mapping` has no cleanup.
- `CustomTest.tearDown` in `base_test.py` is a no-op stub (driver quit happens in `IMISeleniumBaseTest.tearDown`).
