# Conventions

## Coding style (Java)
- IntelliJ Google-based style (`.idea/codeStyles/`); 4-space indent, 120-col.
- Javadoc on all public/protected methods (existing convention — keep it).
- Constructor injection for services (e.g. `SurveyService`); field `@Autowired` is the older pattern seen in `SurveyService` — prefer constructor injection for new code. Note: the encounter submit logic lives inline in `SurveyController.updateEncounter()` (no separate service).
- Class names `PascalCase`, methods `camelCase`, constants `UPPER_SNAKE_CASE`.
- Packages: `de.imi.mopat.{layer}` — never introduce new top-level layers.
- Entities in `model/`, request payloads in `model/dto/`, maps via `helper/model/*DTOMapper` (JPA entities never cross controller boundaries).
- Logging: SLF4J, `private static final Logger LOGGER = LoggerFactory.getLogger(ClassName.class);`.
- Frontend (Prettier, `.prettierrc`):
  - **HTML/Thymeleaf** (`*.html`): 4-space indent, no tabs, `printWidth: 100`, one attribute per line, `bracketSameLine: false`.
  - **JavaScript** (`*.js`): **tabs** for indentation, `tabWidth: 4`, `printWidth: 100`.
  - Run `npx prettier --write <file>` (or the editor's Prettier integration) before committing any `.html`/`.js` change. The IDE code style (`.idea/codeStyles/intellij-java-google-style.xml`) is aligned to these values so IntelliJ's auto-format matches Prettier.

## Google Java Style (apply to all new code)
The codebase currently **violates** most Google Java Style rules. Existing code should be refactored to comply when touched. New code must follow these rules from the start:

### Import rules
- **No wildcard imports.** The codebase has 35 files with `import *.java` (e.g. `SurveyController`, `ODMv132ToMoPatConverter`). Replace with explicit imports.
- **Import ordering**: static imports first (sorted alphabetically), then non-static (sorted alphabetically). The codebase has inconsistent ordering in many files.
- **No unused imports.** Remove them when touching a file.

### Javadoc
- **Javadoc on all public/protected methods.** Currently 49% (1,208 of 2,439) lack Javadoc. Add Javadoc to every public/protected method when touching the class.
- **No empty Javadoc blocks** (`/** */`). Currently 95 exist. Either fill them or remove them.
- Javadoc should describe *what* the method does, not *how*. Include `@param` and `@return` for methods with parameters or return values.

### Formatting
- **Line length: max 100 chars.** Currently 2,120 lines exceed 100. Break long lines at natural boundaries (after commas, operators, before method arguments).
- **No trailing whitespace.** Currently 119 lines have trailing spaces.
- **No double blank lines.** Use exactly one blank line between methods. No blank line after `{` or before `}`.
- **Braces on all `if`/`else`/`for`/`while`/`do`.** No single-line `if (x) return;` — always use braces.

### Naming
- **Consistent casing.** The codebase has inconsistent naming:
  - `EMail` (`UserDao.java:62`) vs `Email` (`UserDTOMapper.java:25`) — use `Email` (camelCase, not PascalCase in the middle).
  - `Mailadress` (`EncounterScheduledExecutor.java:170`) — misspelling, use `Email`.
  - `Mopat` (`MopatCompleteQuestionnaireImporter.java:47`) vs `MoPat` — use `MoPat`.
- **Boolean getters**: use `isX()` for `boolean`, `getX()` for `Boolean`. Currently 14 places use `getIsEnabled()` — use `isEnabled()`.
- **Mixed `final`/non-`final` params**: 69 methods mix them. Choose one convention: either all params `final` or none. Prefer no `final` on parameters (Google style).

### Other
- **No `System.out.println` in production code.** Currently 2 instances (`AnswerDaoImpl.java:29-33`). Use SLF4J. `QuestionController` uses a `Logger` (correct pattern).
- **No commented-out code.** Remove it or leave a Javadoc note explaining why it was removed. Currently 20+ sites.
- **No TODO/FIXME in production code.** Currently 35+ (30 in `ODMv132ToMoPatConverter`). Either fix the issue or create a ticket.

## Clean code (apply to all new code)
The codebase has significant clean code violations. Existing code should be refactored when touched. New code must follow these rules:

### Method length
- **Max 20 lines of logic per method.** Currently the longest is 901 lines (`ODMv132ToMoPatConverter.java`), with 10+ methods over 200 lines.
- **Extract methods** when a method does more than one thing. Each method should have a single, clear responsibility.
- **Name extracted methods** to describe *what* they do, not *how*: `calculateDisplayDates()`, `validateFhirVersion()`, `buildExpressionTree()`.

### Parameter lists
- **Max 5 parameters.** Currently 27 methods have >5 params (max 14 in `SurveyController`). Group related parameters into a DTO or command object. `QuestionController.previewDTO` is another multi-param controller method.
  - Example: `ExportMappingController.handleUpload(MultipartFile file, String url, ExportTemplateType type, String name, ...)` → create a `TemplateUploadRequest` DTO.

### Nesting
- **Max 3 levels of nesting.** Currently the deepest is 9 levels (`ODMv132ToMoPatConverter.java:434`). Use early returns, guard clauses, or extract methods to flatten.
  - Instead of `if (a) { if (b) { if (c) { ... } } }`, use `if (!a || !b || !c) return;` then `...`.

### Magic numbers
- **No hardcoded numbers** (except 0, 1, -1, 2) without a named constant.
  - Example: `QuestionnaireService.java:603` `resizeImage(uploadImage, 300)` → `private static final int MAX_LOGO_PIXELS = 300;`
  - Example: `SurveyController.java:1103` `Thread.sleep(5000L)` → `private static final long EXPORT_WAIT_MS = 5000;`

### God classes
- **Max ~300 lines per class.** Currently 13+ classes exceed 500 lines:
  - `ODMv132ToMoPatConverter.java` (2,015 lines) → split by FHIR version or by conversion step.
  - `SurveyController.java` (~1,360 lines) → extract service.
  - `QuestionnaireService.java` (855 lines) → split into `QuestionnaireCopyService`, `LogoService`, `QuestionnaireSorter`.
  - `FhirR4bToMoPatConverter.java` / `FhirR5ToMoPatConverter.java` / `FhirDstu3ToMoPatConverter.java` (~1,370 lines each, near-identical) → extract common base class or shared methods.
- **One class, one responsibility.** If a class name needs "and" to describe it, split it.

### Duplication
- **Extract shared logic into base classes or helper methods.** The three `Fhir*ToMoPatConverter` classes are ~90% identical. The three `Fhir*Helper` classes (657-665 lines each) are near-identical.
- **When touching one of a duplicated set**, check if the fix should also apply to the others. If so, extract the common logic first.

## MVC layering (apply to all new code)
The codebase has a **fundamentally inverted layering**: controllers are fat god classes that talk directly to DAOs, while the service layer is thin and incomplete. This is the single most important architectural violation to fix.

### Controller rules (what controllers SHOULD do)
- **Only handle**: HTTP request parameters, validation, model attributes, redirects, view names.
- **No business logic.** If a controller method has >5 lines of logic beyond parameter extraction and view setup, move it to a service.
- **No DAO calls.** Controllers must NOT inject or call `*Dao` directly. Inject services instead.
- **No file I/O.** File upload/download/deletion belongs in a service or dedicated `FileStorage` component.
- **No external HTTP calls.** API integrations belong in a service.
- **No JPA entity construction.** Controllers should not call `new Questionnaire()`, `new Bundle()`, etc. Create DTOs and let the service construct entities.
- **No JPA entities in the model.** Controllers must not put raw entities in `model.addAttribute()`. Use DTOs.
- **No `@Transactional` on controllers.** Transactions belong on service methods.

### Current violations (what to fix when touching)
When touching any of these, refactor to follow the rules above:

| Controller | Lines | Violation | Fix |
|---|---|---|---|
| `SurveyController.java` | ~1,360 | 15 DAOs injected, **245-line `updateEncounter` with inline submit logic**, writes without transactions, `Thread.sleep` in request path | Extract submit logic to a service, remove DAOs, move file I/O to service |
| `ExportMappingController.java` | 955 | 140-line `handleUpload` with file I/O + FHIR validation + rollback | Extract to `ExportTemplateService`, separate file storage from validation |
| `QuestionnaireController.java` | 691 | 8+ DAO calls in `removeQuestionnaire` cascade, no `@Transactional` | Move cascade to `QuestionnaireService.removeQuestionnaire` with `@Transactional` |
| `EncounterController.java` | 800 | Entity construction + `encounter.sendMail()` in controller, no transaction | Extract to `EncounterService`, move mail sending to service |
| `QuestionController.java` | ~800 | 4-nested-loop reposition with N+1 DB access, image file deletion, `previewDTO` POST endpoint, `applyPreviewImage`, `toDataUri`, `setLocalizedBodyPartLabels` — all inline in controller | Extract to `QuestionService`, fix N+1 with batch query, move preview logic to service |
| `ScoreController.java` | 321 | JPA `Expression` tree construction in controller | Extract to `ScoreService` |
| `ClinicController.java` | 637 | Labeled-loop bundle filtering, DTO↔entity transformation | Extract to `ClinicService` |
| `UserController.java` | 847 | Direct `UserDao`/`AclEntryDao`, token & LDAP logic | Extract to `UserService` |
| `ConditionController.java` | 345 | 140-line GET handler with 5 DAO calls | Extract to `ConditionService` |
| `StatisticController.java` | 204 | Date-interval computation in controller | Extract to `StatisticService` |
| `PseudonymizationController.java` | 137 | Raw `httpClient.execute()` in controller | Extract to `PseudonymizationService` |

### Service rules (what services SHOULD do)
- **All business logic** lives in services.
- **`@Transactional` on service methods** that perform multi-step writes. Currently zero service methods have `@Transactional` (the encounter submit logic lives in the controller without a transaction).
- **`@Transactional(readOnly = true)`** on all read-only service methods. Currently zero in the codebase.
- **Services call DAOs**, not other services (unless necessary for orchestration).
- **Services return DTOs**, not raw entities (when the caller is a controller).
- **Services must not contain presentation logic** (string formatting for views, HTML generation, view model construction).

### Current service violations
| Service | Lines | Violation | Fix |
|---|---|---|---|
| `QuestionnaireService.java` | 855 | God class: CRUD + versioning + file I/O + sorting + HTML cleanup | Split into `QuestionnaireService` (CRUD), `QuestionnaireCopyService` (versioning), `LogoService` (file I/O), `QuestionnaireSorter` (sorting) |
| `BundleService.java` | 361 | No `@Transactional` on `saveOrUpdateBundle`, spans two persistence units | Add `@Transactional`, handle cross-unit transaction manually |
| `SurveyService.java` | 286 | No `@Transactional` despite writing (`startEncounterIfFirstAccess`) | Add `@Transactional` to write methods |
| `QuestionnaireVersionGroupService.java` | 208 | No transactions on multi-write ops | Add `@Transactional` |
| `UserService.java` | 198 | No `@Transactional` on `updateUserClinicRights` (N grant/revoke ops) | Add `@Transactional` |
| `ConditionService.java` | 138 | 100-line `mergeCondition` if/else cascade, no transaction | Extract logic, add `@Transactional` |

### DAO rules
- **DAOs are thin CRUD.** No business logic, no side effects, no other DAO calls.
- **No file I/O in DAOs.** `ConfigurationDaoImpl.getLogo()` (lines 113-127) reads a file and base64-encodes it — move to service.
- **No audit writes from reads.** `EncounterDaoImpl.getFinishedEncounterOlderThan` (lines 54-79) writes audit entries from a read query — move to service.
- **No SQL string concatenation.** `ConfigurationDaoImpl` (lines 26-28) and `MoPatDaoImpl` (lines 76-77, 90-91) concatenate parameters into JPQL — use parameterized queries.
- **`@Transactional(readOnly = true)`** on all read methods. Currently all reads use write transactions.
- **No swallowing exceptions.** `MoPatDaoImpl.merge` (lines 148-152) catches all exceptions and logs — let them propagate.

### DTO rules
- **DTOs must not hold JPA entities.** `QuestionnaireDTO.exportTemplates` holds `Set<ExportTemplate>` — replace with `List<ExportTemplateDTO>`.
- **DTOs must not hold servlet types.** `AnswerDTO.imageFile` holds `MultipartFile` — accept the file in the controller, pass the processed data to the service.
- **DTOs must not have side effects.** `EncounterDTO.setEncounterScheduledDTO` (line 210) sets `isAtHome` as a side effect — separate the concerns.
- **DTOs must not do serialization.** `EncounterDTO.getJSON()` (line 295) uses a fresh `ObjectMapper` — use a dedicated mapper.
- **Max ~100 lines per DTO.** `AnswerDTO` is 617 lines with 59 methods — split by question type.

## Cross-cutting changes
MoPat features span multiple layers. When making a change, trace the full impact:

### New questionnaire question type
| Layer | File(s) | What to change |
|---|---|---|
| DB | `db/installationInit*.sql` | Add new row to `question_type` table |
| Model | `model/enumeration/QuestionType.java` | Add enum constant + `iconPath` (SVG path under `/images/form-svgs/`) |
| Model | `model/Question.java`, `model/Answer.java` | Add type-specific fields if needed |
| DTO | `model/dto/AnswerDTO.java` | Add type-specific DTO fields |
| Controller | `QuestionController.java` | Handle new type in edit/display; add to `previewDTO` if it has preview-relevant content |
| Frontend | `WEB-INF/question/edit.html` | Add form fields for new type |
| Frontend | `WEB-INF/fragments/tabOptions.html` | Question type tabs will pick up the new icon via `QuestionType.getIconPath()` |
| Frontend | `src/main/webapp/images/form-svgs/` | Add SVG icon for the new type |
| Frontend JS | `js/mobile/survey/selector.js` | Add answer selection logic |
| Frontend JS | `js/mobile/survey/survey.js` | Add rendering logic |
| Frontend | `WEB-INF/question/previewModal.html` | Add preview rendering for the new type (if applicable) |
| Export | `io/impl/EncounterExporter*.java` | Add export mapping for new type |
| Mapping | `model/dto/export/` | Add export DTO if needed |
| Tests | `QuestionTest.java`, `QuestionDaoImplTest.java` | Unit tests |
| Tests | `selenium/` | E2E test for new type (new `test_*.py` file or extend existing) |

### New export format
| Layer | File(s) | What to change |
|---|---|---|
| Model | `model/enumeration/ExportTemplateType.java` | Add enum constant |
| Export | `io/impl/EncounterExporter<Format>.java` | New exporter class |
| Export | `io/MetadataExporter<Format>.java` | Metadata exporter |
| Controller | `ExportMappingController.java` | Handle new type in upload/display |
| Frontend | `WEB-INF/mapping/map.html` | Add mapping UI for new format |
| Frontend | `WEB-INF/fragments/configurationTypes.html` | Add type to config types |
| DB | `db/installationInit*.sql` | Add type to `export_template_type` |
| Tests | `io/impl/EncounterExporter<Format>Test.java` | Export test |

### New field on an entity
| Layer | File(s) | What to change |
|---|---|---|
| DB | `db/installationInit*.sql` + `db/update/v<version>.sql` | ALTER TABLE |
| Model | `model/<Entity>.java` | Add field + getter/setter |
| DTO | `model/dto/<Entity>DTO.java` | Add DTO field |
| Mapper | `helper/model/<Entity>DTOMapper.java` | Map new field |
| Controller | `<Entity>Controller.java` | Pass field to view |
| Frontend | `WEB-INF/<entity>/edit.html` | Add form field |
| Tests | `<Entity>Test.java`, `<Entity>DaoImplTest.java` | Unit tests |
| Tests | `selenium/` | E2E test if user-facing |

### New user role / ACL change
| Layer | File(s) | What to change |
|---|---|---|
| Model | `model/enumeration/UserRole.java` | Add role |
| Security | `auth/` | Update filter chain |
| DAO | `dao/user/Acl*.java` | Update ACL logic |
| Controller | `UserController.java` | Role management UI |
| Frontend | `WEB-INF/user/rights.html` | Role checkboxes |
| Tests | `AclEntryTest.java`, `UserServiceTest.java` | Unit tests |

### New FHIR version
| Layer | File(s) | What to change |
|---|---|---|
| Model | `model/enumeration/FhirVersion.java` | Add version constant |
| Import | `io/importer/fhir/Fhir<Version>ToMoPatConverter.java` | New converter |
| Import | `io/importer/fhir/Fhir<Version>Helper.java` | New helper |
| Import | `io/importer/fhir/FhirImporter.java` | Register new version in `getAdapterForVersion` |
| Export | `io/impl/EncounterExporterFhir<Version>.java` | New exporter |
| Controller | `QuestionnaireController.java` | Version selection in import |
| Frontend | `WEB-INF/questionnaire/import/upload.html` | Version dropdown |
| Webapp | `webapp/fhir-<version>-xsd/` | XSD schemas |
| Tests | `io/importer/fhir/Fhir<Version>ToMoPatConverterTest.java` | Import test |

### How to trace a cross-cutting change
1. **Start from the DB** — what columns/tables are affected?
2. **Follow the model** — which entity, DTO, and mapper?
3. **Follow the controller** — which controller handles CRUD for this entity?
4. **Follow the frontend** — which template and JS file?
5. **Follow the export** — which exporters need to handle the new data?
6. **Check tests** — which unit tests and Selenium tests need updating?
7. **Check the brain** — update `agent/architecture.md` search hints if the structure changed.

### Database migration pattern
- **Schema changes**: create `db/update/v<version>.sql` with `ALTER TABLE` statements.
- **Seed data changes**: update `db/installationInit.sql` (production) and `db/installationInitTest.sql` (test) to match.
- **Both must be kept in sync.** If you change the schema in `installationInit.sql`, also update `installationInitTest.sql` and create the migration in `db/update/`.
- **Check `db/update/`** for existing migrations to understand the current schema state.

### Frontend cache-busting
- All CSS/JS references use `?version=<current-version>` (hardcoded in `fragments/resourceFragment.html`).
- When adding new CSS/JS files, add them to `fragments/resourceFragment.html` with the same `?version=` parameter.
- When changing the app version, update the version string in `fragments/resourceFragment.html` and `pom.xml`.

## Validation & errors
- Validate at the boundary with the bean-validation classes in `validator/` (`*DTOValidator`); add a validator for any new DTO.
- **Text-length validation**: Validators enforce maximum text lengths using `HtmlUtilities.getVisibleText()` (strips HTML tags, preserves line breaks, decodes entities). Limits: `description`/`personalText`/`questionText` = 2,000 chars; `welcomeText`/`finalText` = 5,000 chars. Constants are `public static final` in each validator class for test access. Frontend mirror: `js/helper/htmlUtilities.js`.
- Importers must validate before persisting: `FhirImporter.performImport` rejects a converted FHIR questionnaire that has no name before any DB merge; `MoPatQuestionnaireImporter.createQuestionnaire` throws an `IOException` when a JSON questionnaire has no name; `ODMv132ToMoPatConverter` falls back to the OID (then underscore-padding) when the FormDef name is null — never write an incomplete `questionnaire` row. The FHIR converters (`setDescriptionText`) guard against a null `Narrative.getDivAsString()` before calling `.trim()`.
- Entity `assert` statements are disabled at runtime; they are not validation. Add explicit null checks in production paths.
- To make a class testable without Spring, widen a private helper to package-private (e.g. `FhirImporter.getAdapterForVersion` is package-private so `FhirImporterTest` can substitute a mocked `FhirImporterVersionAdapter`).
- `FhirImporterVersionAdapter` is an abstract class, not an interface — mock it with `mock(FhirImporterVersionAdapter.class)`.
- `QuestionnaireDTO.getQuestionnaireVersionGroupName()` delegates to `QuestionnaireVersionGroupDTO.getGroupName()`; `QuestionnaireVersionGroupDTO` uses `setGroupId`/`setGroupName` (not `setId`/`setName`).
- Encounter submit errors are handled inline in `SurveyController.updateEncounter()` with direct model attribute error messages (no dedicated exception type). If a new exception type is needed for the submit flow, create it and use it consistently.
- Audit writes go through `AuditEntryDao` — log user, entity, and action on state changes.

## Commit messages
- **Past tense, concise** — no `type(scope):` prefix.
  Examples from the actual history:
  - `Fixed broken maven version`
  - `Bumped version to 3.3.9`
  - `Added helper to reliably transform date from db`
  - `Removed que-7 validation for stu3 for now`
  - `Refactored Backend to be more readable; Added EncounterSubmitResponseDTO to handle encounter update status`
  - `Reworked mapping logic to make it comply with FHIR guidelines`
  - `Adjusted container for testing Dockerfile`
  - `Updated docker base container to Ubuntu 26.04`
- One sentence per logical change. Use a semicolon (`;`) to separate multiple related changes in one commit.
- Capitalize the first letter. No trailing period.
- Keep messages short (≤ ~80 chars). If a commit does multiple things, prefer splitting it — but a semicolon-separated summary is acceptable for tightly coupled changes.
- No PRs without updated tests for behavior changes.
- Version bumps: `Bumped version to X.Y.Z` (no prefix, no scope).
- Dependency updates: `Updated several dependencies` or `Upgraded dependencies` (no `chore(deps):`).

## Branching & PR workflow
- **Branch naming**: `<issue-number>-<kebab-case-description>` (e.g. `325-no-internet-connection-dialog-is-not-working-reliably`). The issue number is the GitHub issue number.
- **Release branches**: `v<MAJOR.MINOR.PATCH>` (e.g. `v3.3.9`). Created from the previous release branch (or `main` for a new minor/major), not from a feature branch.
- **Feature branches are created from `main`** (or from a release branch if the work targets a specific release).
- **PRs target `main`** for bug fixes and features. **Release branches** are merged into `main` as a separate PR (e.g. `Merge pull request #337 from imi-ms/v3.3.9`).
- **Merge style**: standard merge commits (not squash, not rebase). The history shows `Merge pull request #NNN from imi-ms/<branch>` commits.
- **Renovate** (`renovate.json`) manages dependency updates automatically — its branches follow `renovate/<dep-name>` naming.
- **Branch cleanup**: feature branches are typically deleted after merge. Release branches are kept.
- **PR description**: include a brief summary of what the PR does. For bug fixes, reference the issue number. For releases, list the changes included.
- **CI gates**: every PR runs unit tests (MariaDB service), builds a webapp image (GHCR), and runs Selenium E2E tests as a **matrix of 21 parallel jobs** (one per test file). All must pass before merge.

## Testing
- JUnit in `src/test/java/de/imi/mopat/`, mirroring the main package layout.
- Tests run against the real MariaDB loaded from `db/installationInitTest.sql` — no mocking the DAO layer; use `src/test/java/de/imi/mopat/utils/Helper.java` for random data.
- New DAO → add `*DaoImplTest`; new service → add a service test; new export format logic → test in `src/test/java/de/imi/mopat/io/`.
- User-facing flows: add a Selenium test under `selenium/` as a new `test_<feature>.py` file (Python, Selenoid, one class per file). Register it in the CI matrix in `pr_checks.yml`.
- Run: `mvn -B test`.
