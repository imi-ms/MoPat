# MoPat Architecture

Spring MVC WAR app (Java 17, Tomcat 10, EclipseLink JPA + c3p0, Thymeleaf). Layered: `controller` → service/helper → `dao` (JPA). No REST API; server-rendered pages plus form POSTs.

## Directory tree
```
pom.xml                     Maven build (WAR), all deps and versions
src/main/java/de/imi/mopat/
  config/       Spring wiring (AppConfig, MVC initializer, security, JPA data sources)
  controller/   MVC controllers; per-page Thymeleaf views
  controller/strategy/  Per-question-type answer strategies (create/update answer per type)
  service/      Transactional services (SurveyService — the only class in this package)
  helper/controller/  Domain services, DTO mappers, utilities
  helper/model/   DTO mappers (*DTOMapper), QuestionnaireFactory, JSON/UUID helpers
  dao/          JPA DAO interfaces + impl/; dao/user/ + dao/user/impl/ for auth-related DAOs
  model/        JPA entities, dto/, dto/export/, enumeration/, score/, conditions/, user/
  model/user/   Auth/ACL entities: User, AclEntry, AclClass, Invitation, PinAuthorization
  io/           Export engine: EncounterExporter, template importers, io/impl/ per format
  io/serializer/  JPA/JSON serializers (SliderIconSerializer)
  validator/    Bean-Validation validators for DTOs and entities
  auth/         Spring Security: LDAP/AD, PIN, peppered bcrypt
  cron/         @Scheduled jobs (statistics, cleanup, session invalidation)
src/main/resources/         application.properties, mopat*.properties, logback.xml, fhir XSDs
src/main/webapp/            Thymeleaf templates (WEB-INF/), static js/, css/, XSDs
db/                         installationInit.sql, installationInitTest.sql, update/
selenium/                   Python E2E tests (Selenium + Selenoid, per-test files)
data/                       Local docker mounts: db, images, upload, export/{FHIR,HL7,ODM}
.github/workflows/          PR checks: unit tests + parallel Selenium matrix
```

## Entry points
- `config/MvcWebApplicationInitializer.java` — registers root `AppConfig`, filters (charset, multipart, security chain); servlet mapped to `/`.
- `webapp/WEB-INF/web.xml` — legacy descriptor.
- `controller/IndexController.java` — `/` redirects to `/mobile/user/login`.
- `Dockerfile` / `docker-compose.yml` — Tomcat 10 + MariaDB containers.

## Core modules
| Path | Responsibility | Key members |
|---|---|---|
| `controller/SurveyController.java` | Saves/finishes questionnaire answers (submit logic lives inline in this controller) | `updateEncounter` |
| `helper/controller/QuestionnaireService.java` | Questionnaire/condition/score domain logic | questionnaire CRUD, versioning, `getUniqueLanguages` |
| `helper/controller/BundleService.java` | Bundle domain logic | `getAvailableBundlesSplitIntoAssignedAndUnassigned`, `getBundlesByNameAndId` |
| `dao/impl/EncounterDaoImpl.java` + `dao/EncounterDao.java` | Encounter + answer persistence | save, load by case/pseudonym |
| `helper/controller/UserService.java` | User management, ACL, roles | invite, ACL checks |
| `auth/PinAuthorizationFilter.java` | PIN-based auth flow | filter chain, `PinAuthorizationService` |
| `helper/controller/ApplicationContextService.java` | Bridges Spring beans to Thymeleaf | bean access from templates |
| `helper/controller/HtmlUtilities.java` | HTML text extraction for validation | `getVisibleText` (strips tags, preserves line breaks, decodes entities) |
| `io/impl/EncounterExporterTemplateFhirR4b.java` (+ R4/R5/Dstu3, HL7v2, ODM, REDCap) | Format-specific export templates | `EncounterExporter` orchestration |
| `io/MetadataExporter.java` (+ `io/impl/MetadataExporter*` per format) | Export template/metadata export | per-format metadata exporters |
| `validator/` | Input validation for all DTOs | `*Validator` bean-validation classes with text-length checks |
| `cron/` | Scheduled maintenance | `StatisticFiller`, `FrequentEncounterDeletor`, `EncounterScheduledExecutor` |
| `controller/RootController.java` | Global model attributes + demo mode flag | `isDemoInstance` (from `mopat.properties`) |

## Data flow
Form POST → controller → validator (bean validation) → service/helper → DAO (EclipseLink, 3 DBs: `moPat`, `moPat_user`, `moPat_audit`) → response or file.
Export: `EncounterExporter` → per-format template in `io/impl/` → file under `data/export/{FHIR,HL7,ODM}` or HTTP push.
Scheduled jobs (`cron/`) refresh statistics and clean up encounters.

## State management
- MySQL/MariaDB: 3 databases (`moPat` main, `moPat_user` auth/ACL, `moPat_audit` audit trail); c3p0 pooled, EclipseLink JPA.
- Files: `data/upload` (questionnaire media), `data/images`, `data/export/*`.
- Session: HTTP session, invalidated by `CustomSessionInvalidator` cron.
- Config: `mopat.properties` (defaults, env-var placeholders) overridable by `/etc/mopat/config.properties`.

## Search hints
| Topic | Location |
|---|---|
| Auth / LDAP / PIN | `auth/`, `helper/controller/AuthService.java`, `dao/user/` |
| Questionnaire / question / condition | `helper/controller/QuestionnaireService.java`, `model/Question*.java`, `model/conditions/` |
| Encounter / answers / submit | `controller/SurveyController.updateEncounter` (submit logic inline in controller), `dao/EncounterDao.java`, `model/Answer*.java` |
| Export FHIR/HL7/ODM/REDCap | `io/`, `io/impl/`, `io/importer/`, `model/dto/export/` |
| Import questionnaire (FHIR/ODM/MoPat JSON) | `controller/QuestionnaireController.java` (`/questionnaire/import/upload`), `io/importer/fhir/FhirImporter.java`, `io/importer/odm/OdmQuestionnaireImporter.java`, `io/importer/MopatCompleteQuestionnaireImporter.java` |
| Import null-name guard | `FhirImporter.performImport` (rejects before merge), `MoPatQuestionnaireImporter.createQuestionnaire` (throws on null name), `ODMv132ToMoPatConverter.convertToQuestionnaire` (OID fallback + underscore padding) — never persist a `questionnaire` row with a null name |
| Bundle sort | `BundleService.getAvailableQuestionnaires` sorts by version-group name (case-insensitive), then version-group ID, then version |
| Bundle assigned/unassigned split | `BundleService.getAvailableBundlesSplitIntoAssignedAndUnassigned` (returns `Pair<Map<String,Long>, Map<String,Long>>`) |
| Questionnaire deletion FK order | `QuestionnaireController.removeQuestionnaire` deletes conditions → export templates → scores → bundle questionnaires → version group → questionnaire (existing, correct order — no code change needed) |
| Question type icons | `model/enumeration/QuestionType.java` (`getIconPath()` returns `/images/form-svgs/<type>.svg`) |
| Question preview | `controller/QuestionController.previewDTO` (POST `/question/previewDTO`), `WEB-INF/question/previewModal.html`, `js/mobile/survey/model/question.js` (`getHTML(el, isPreview, language)`) |
| Text length validation | `helper/controller/HtmlUtilities.getVisibleText` (backend), `js/helper/htmlUtilities.js` (frontend), `validator/*DTOValidator` (limits defined as `MAX_*_LENGTH` constants in each validator) |
| Demo mode | `mopat.properties` (`de.imi.mopat.isDemoInstance`), `controller/RootController.isDemoInstance`, `WEB-INF/navigation/admin.html`, `WEB-INF/mobile/user/login.html` |
| ACL / permissions | `dao/user/Acl*.java`, `helper/controller/UserService.java` |
| Cron jobs | `cron/`, schedule values in `resources/mopat.properties` |
| Templates / frontend | `webapp/WEB-INF/`, `webapp/js/` — see `agent/frontend.md` for full details |
| Validation | `validator/` |
| DB schema / migration | `db/installationInit*.sql`, `db/update/` |
| Tests | `src/test/java/de/imi/mopat/`, E2E in `selenium/` (per-test files, see `agent/selenium.md`) |
| Configuration | `resources/application.properties`, `resources/mopat.properties`, `config/` |
