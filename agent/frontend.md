# Frontend — MoPat

## Overview

MoPat is a classic **server-rendered Spring MVC + Thymeleaf** web application, packaged as a **WAR** (deployed to Tomcat, not a Spring Boot fat jar). There are **two distinct UI surfaces**:

1. **Admin/Manager** (`/admin/*`, `/bundle/*`, `/questionnaire/*`, etc.) — desktop-first, Bootstrap 5 grid, left navigation sidebar.
2. **Mobile/Survey** (`/mobile/*`) — patient questionnaire app, responsive down to phones, PWA manifest.

**No SPA, no React/Angular/Vue.** All views are Thymeleaf templates. JavaScript is vanilla + jQuery for interactivity.

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Server framework | Spring Framework (MVC) | 6.2.19 |
| Security | Spring Security | 6.5.11 |
| Templating | Thymeleaf | 3.1.5.RELEASE |
| Layout system | Thymeleaf Layout Dialect | 4.0.1 |
| Security dialect | thymeleaf-extras-springsecurity6 | 3.1.5.RELEASE |
| CSS framework | Bootstrap 5 | (vendored, minified) |
| CSS build | LESS → CSS (Maven plugin) | lesscss-maven-plugin 1.2.1 |
| JavaScript | jQuery | 3.7.1 |
| Icons | Bootstrap Icons | (vendored) |
| WYSIWYG | Summernote (Bootstrap 5) | (vendored, minified) |
| Data tables | DataTables (jQuery) | (vendored, minified) |
| File upload | Bootstrap FileInput | (vendored, minified) |
| Drag & drop | Sortable + jQuery Sortable | (vendored) |
| Barcodes | ZXing + jQuery Barcode | (vendored) |
| Feature detection | Modernizr | 3.6.0 (custom build) |
| SVG | svg.min.js | (vendored) |
| i18n | Spring MessageSource + CookieLocaleResolver | 18 locales + default |

**No Node/npm/webpack/gulp.** No CDN. No WebSockets. All static assets are locally vendored.

---

## Thymeleaf Configuration

Configured in `src/main/java/de/imi/mopat/config/AppConfig.java`:

- **Template resolver** (`SpringResourceTemplateResolver`):
  - `prefix = /WEB-INF/`
  - `suffix = .html`
  - `templateMode = HTML`
  - `cacheable = false`
  - `charset = UTF-8`
- **Template engine** (`SpringTemplateEngine`):
  - `LayoutDialect` + `SpringSecurityDialect` registered
  - `enableSpringELCompiler = true`
- **View resolver** (`ThymeleafViewResolver`): `order = 1`
- **Content negotiating view resolver** (`ContentNegotiatingViewResolver`): `order = 0`, delegates to Thymeleaf resolver for HTML/JSON

> **Note:** `src/main/resources/application.properties` contains `spring.thymeleaf.*` properties, but these are **not consumed** by any Spring Boot auto-configuration. The app is not Spring Boot; the properties are inert. The `mode=LEGACYHTML5` in the properties does **not** match the actual `HTML` mode set in `AppConfig.java`.

### View name → file path

Controller return strings map directly: `return "bundle/list"` → `/WEB-INF/bundle/list.html`. Convention is `<domain>/<action>.html`.

### Global model attributes

`RootController` (`@ControllerAdvice`) injects into **every** view model:
- `parameterHelper`, `htmlUtilities`, `dumper` (ThymeleafDumper)
- `vars` — a fresh `HashMap` used by `helper/var.html` for passing values between fragments
- `messages` (`ThymeleafMessageHelper`) — used as `messages.get(#locale, 'key', 'fallback')`
- `counter` (`CounterBean`) — for manual loop indices in nested forms
- `configurationDao`, `localeHelper`, `contextPath`, `queryString`, `requestURL`, `realPath`, `requestURI`, `servletPath`
- `isDemoInstance` — boolean flag from `mopat.properties` (`de.imi.mopat.isDemoInstance`); when `true`: login form is pre-populated, configuration nav item hidden, password inputs hidden

---

## Template Structure

All 87 templates live under `src/main/webapp/WEB-INF/`. No templates exist outside this directory.

### Layout templates (`WEB-INF/layout/`)

| File | Used by | Purpose |
|---|---|---|
| `main.html` | Admin views (31 files) | Full admin layout: header, nav, content, footer, scripts |
| `admin.html` | `admin/index.html` | Admin-specific (swaps nav) |
| `error.html` | Error views (6 files) | Error page layout |
| `mobile.html` | Mobile views (6 files) | Mobile layout with zxing barcode |
| `mobileQuestionnaire.html` | `mobile/survey/questionnaire.html` | Survey-specific layout |
| `mobileUser.html` | `mobile/user/*` | User management layout |
| `login.html` | `mobile/user/login.html`, `pinlogin.html` | Login layout |
| `pinlogin.html` | PIN login | PIN login layout |
| `editQuestion.html` | Question edit | Question edit layout |

### Layout dialect usage

The **Thymeleaf Layout Dialect** is the only fragment system used. There are **zero** occurrences of `th:insert` or `th:replace` in the entire codebase.

- `layout:decorate="~{layout/main}"` — view decorates a base layout
- `layout:fragment="content"` — named slot in the base layout
- `layout:insert="~{fragments/deleteModal :: deleteModal(type=..., id=..., name=...)}"` — include a fragment with named parameters
- `layout:replace="~{...}"` — replace a placeholder with a fragment

**Named fragment parameters** are a core idiom. Examples:
- `deleteModal(type='bundle', id=${item.id}, name=${item.name}, deleteUrl='remove?id=...')`
- `newOrPersistedLocalableBlock(collection=..., path=..., ...)`
- `mobileOptionsMenu(itemName=${item.name}, id=|${item.id}_offcanvas|)`
- `inputWithLabel(for='name', required=true, path='name', ...)`

### Fragment directories

- **`WEB-INF/fragments/`** (18 files) — reusable UI components:
  - `header.html`, `footer.html` — admin header/footer (markup only, no `<link>` tags)
  - `mobileHeader.html`, `mobileFooter.html` — mobile header/footer
  - `resourceFragment.html` — resource registry for **custom LESS-compiled CSS** (`/css/admin/`, `/css/mobile/`) and **custom JS**. Vendored libraries (Bootstrap, DataTables, Summernote, FileInput) and jQuery are included directly in the layout templates (`layout/main.html`, `layout/mobile.html`, etc.) — see below.
  - `forms.html` — form field generators (`inputWithLabel`, `textareaWithLabel`, `checkbox`, `errorField`)
  - `structures.html` — structural fragments (`newOrPersistedLocalableBlock`, `mobileOptionsMenu`)
  - `deleteModal.html` — delete confirmation modal
  - `surveyMessages.html` — i18n message array for the JS survey layer
  - `configurationTypes.html`, `clinicConfigurationTypes.html`, `processConfigurations.html`, `processClinicConfigurations.html`
  - `selectOptions.html`, `showExpression.html`, `downloadQuestionnaireModal.html`
  - `tabOptions.html` — horizontally scrollable question-type selector with drag-to-scroll, arrow navigation and collapsible descriptions; used instead of a dropdown on `question/edit.html`. Fragment signature: `tabOptions(path, items, itemValue, itemLabel, itemIcon, localize, onChangeFunction, id, clazz, currentValue)`
- **`WEB-INF/question/`** (3 files) — `edit.html`, `list.html`, `previewModal.html` (642-line modal that renders the full mobile survey UI at various screen sizes; fragment `previewModalButton` provides the button + dropdown for size presets)
- **`WEB-INF/navigation/`** (3 files) — nav bars: `admin.html`, `mobileAdmin.html`, `mobileNavigation.html`
- **`WEB-INF/helper/`** (6 files) — tiny functional fragments:
  - `var.html` — `add(key=..., value=...)` / `remove(key=...)` for the global `vars` map
  - `localeHelper/` — localized text display, flag names, default text

### `resourceFragment.html` — the central resource registry

This fragment defines five named fragments that are included by the layout templates:

- **`adminCSS`**: `/css/admin/{dataTables,elements,error,footer,header,layout,mapping,iconpicker}.css?version=<current-version>`
- **`adminJS`**: `dialog.js`, `dragNDropList.js`, `image.js`, `application.js`, `localization.js`, `pseudonymization.js`, all `model/*.js` (all `defer`)
- **`previewCSS`**: `/css/mobile/previewModal.css` + `/css/mobile/{layout,style,survey}.css` + full mobile JS stack (loaded only by `question/edit.html` via `layout:fragment="links"`)
- **`mobileCSS`**: `/css/mobile/{layout,style,survey}.css?version=<current-version>`
- **`mobileJS`**: full mobile survey stack (login, user, footer, pseudonymization, mobileApplication, selectBundle, helpMode, questionStyleEnhancer, navigation, selector, survey.js, all model/*.js, stepsizeRounding, freeTextCleaner)

All resources use a **hardcoded cache-busting version** `?version=<current-version>`.

### Where CSS and JS are included (which file to edit)

Two separate mechanisms — **do not confuse them**:

| Kind of asset | Where it is loaded | How to add |
|---|---|---|
| **Vendored libraries** (Bootstrap, bootstrap-icons, FileInput, DataTables, Summernote, jQuery, Modernizr, Sortable, svg.min.js) | Hardcoded `<link>`/`<script>` tags in the **layout templates** (`WEB-INF/layout/main.html` for admin, `layout/mobile.html`, `layout/login.html`, `layout/pinlogin.html`, `layout/error.html` for mobile/error) | Add the vendored file to `src/main/webapp/css/` or `src/main/webapp/js/`, then add a `<link th:href="@{/css/...?version=<current>}" />` / `<script th:src="@{/js/...?version=<current>}">` to the **every** layout that needs it (there is no shared include for these — duplicate the tag per layout). |
| **Custom MoPat CSS** (compiled from LESS in `src/main/resources/less/`) | `fragments/resourceFragment.html`, fragment `adminCSS` (admin views) / `mobileCSS` (mobile views) / `previewCSS` (question edit preview) | Add a new `.less` file under `src/main/resources/less/admin/` or `less/mobile/`, then add a `<link rel="stylesheet" th:href="@{/css/admin/<name>.css?version=<current>}">` to the matching fragment in `resourceFragment.html`. |
| **Custom MoPat JS** | `fragments/resourceFragment.html`, fragment `adminJS` (admin views) / `mobileJS` (mobile views) | Add the file under `src/main/webapp/js/helper/` (admin) or `js/mobile/...` (mobile), then add a `<script defer th:src="@{/js/...?version=<current>}">` to the matching fragment in `resourceFragment.html`. |

**Summary of "where to add CSS":**
- New **custom** CSS → new file in `src/main/resources/less/admin/` or `less/mobile/` + a `<link>` line in `fragments/resourceFragment.html` (`adminCSS` or `mobileCSS` fragment).
- New **vendored** CSS (third-party library) → place in `src/main/webapp/css/<lib>/` + a `<link>` line in **each** layout template that should load it (`main.html`, `mobile.html`, `login.html`, `pinlogin.html`, `error.html`).
- Never create raw `.css` files under `src/main/webapp/css/` for MoPat code — LESS sources in `src/main/resources/less/` are the source of truth; `target/MoPat/css/` and the compiled copies in `webapp/css/admin|mobile` are build output.

---

## Thymeleaf Attribute Usage (counts across all 87 files)

| Attribute | Count | Usage |
|---|---|---|
| `th:block` | 2247 | Structural blocks (most common) |
| `th:text` | 993 | Text rendering with i18n |
| `th:if` | 354 | Conditional rendering |
| `th:href` | 204 | URLs with `@{...}` |
| `th:value` | 190 | Form field values |
| `th:each` | 169 | Iteration |
| `th:name` | 152 | Manual form field names (nested lists) |
| `th:id` | 155 | Element IDs |
| `th:src` | 94 | Static resource URLs |
| `th:field` | 95 | Spring form binding (`*{...}`) |
| `th:attr` | 88 | Data attributes, dynamic attributes |
| `th:data-*` | 88 | Data attributes |
| `th:with` | 82 | Local variable declarations |
| `th:title` | 69 | Tooltip titles |
| `th:unless` | 67 | Inverse conditional |
| `th:case` | 48 | Switch cases |
| `th:classappend` | 41 | Conditional class appending |
| `th:inline` | 39 | Inline JavaScript expressions |
| `th:object` | 30 | Spring form object binding |
| `th:utext` | 24 | Unescaped text (rich HTML) |
| `th:onClick` | 19 | Inline click handlers |
| `th:action` | 7 | Form action (most use plain `action="edit"`) |

### Form binding patterns

**Simple fields** — via `fragments/forms.html` helpers:
```html
th:object="${bundleDTO}"
~{fragments/forms :: inputWithLabel(for='name', required=true, path='name', ...)}
```
The `inputWithLabel` fragment uses `th:field="*{__${path}__}"` internally.

**Nested/list fields** — manual `th:name` with `CounterBean`:
```html
th:name="|bundleQuestionnaireDTOs[${counter.get()}].position|"
< th:block th:text="${counter.increment()}" />
< th:block th:text="${counter.clear()}" />
```

**i18n text** — everywhere:
```html
th:text="${messages.get(#locale, 'bundle.heading.title', 'Bundles')}"
```

**Security** — Spring Security dialect:
```html
sec:authorize="hasRole('ROLE_ADMIN')"
```

**Inline JavaScript** (38 files):
```html
<script th:inline="javascript">
  var contextPath = /*[[${contextPath}]]*/ "";
  var currentLanguage = /*[(${#locale.language.toString()})]*/ "en";
</script>
```

---

## CSS & Styling

### Framework

**Bootstrap 5** (vendored, minified, no CDN) with a hand-written **LESS** layer on top.

### Build pipeline

- **Source**: `src/main/resources/less/` (15 source `.less` files, 24 total including build-generated `includes/` copies)
- **Compiled output**: `target/MoPat/css/` (generated at Maven `compile` phase)
- **Plugin**: `biz.gabrys.maven.plugins:lesscss-maven-plugin:1.2.1`
- **No Gulp, no Webpack, no Sass, no CSS preprocessors other than LESS**
- `maven-resources-plugin` copies `less/includes/*` into `less/admin/includes` and `less/mobile/includes` before compilation
- The `includes/` subdirectories inside `admin/` and `mobile/` are **build-generated, gitignored**

### LESS file structure

```
src/main/resources/less/
├── includes/          (shared partials, copied to admin/ and mobile/ at build)
│   ├── variables.less    — transitions, shadows, breakpoints, mixins
│   ├── colors.less       — MoPat color palette
│   ├── material-colors.less — full Material Design 2017 palette
│   └── sizes.less        — BS5 screen breakpoint constants
├── admin/             (8 files → css/admin/*.css)
│   ├── layout.less, header.less, elements.less, footer.less
│   ├── error.less, dataTables.less, mapping.less, iconpicker.less
│   └── includes/       (build-generated copies of includes/)
└── mobile/            (4 files → css/mobile/*.css)
    ├── layout.less, style.less, survey.less, previewModal.less
    └── includes/       (build-generated copies of includes/)
```

Each top-level `.less` file does:
```less
@import "includes/colors";
@import "includes/sizes";
@import "includes/variables";
```

### Color scheme

"MoPat Blue" — Material Design-derived:

| Token | Value | Usage |
|---|---|---|
| `@color-blue-dark` | `#254c7e` | Dark blue (sidebar, headers) |
| `@color-blue-light` | `#377cbf` | Base "MoPat blue" (buttons, links) |
| `mdc-mopat-blue-100` | `#bfdff5` | Blue tint (hover, backgrounds) |
| `@color-black` | `#3E3E3B` | Brand black (not pure black) |
| Body text | `rgb(33,37,41)` | Bootstrap gray-900 |
| Background | `#f5f5f5` | Bootstrap gray-100 |
| Success | `#E6EFC2 / #C6D880 / #264409` | Alerts (bg/border/text) |
| Failure | `#FBE3E4 / #FBC2C4 / #8a1f11` | Alerts |
| Conflict | `#fcf8e3 / #f5e79e / #eb9316` | Alerts |

All theming is via **LESS variables (`@var`)**, not CSS custom properties. Only 4 references to `var(--...)` exist (Bootstrap's `--bs-gutter-x` in `layout.less`).

### Design tokens (LESS variables)

- Transitions: `0.25s ease-in-out`
- Border radius: `10px` (cards) / `5px` (controls)
- `@border-width: 0`
- Breakpoints: `@element-breakpoint: 768px`, `@phone-breakpoint: 500px`
- Survey font sizes: `@ui-font-size: 150%`, `@standard-survey-text-size: 150%`
- Material-style elevation: `@box-shadow-material-sm` through `@box-shadow-material-xxl`
- `.gradient()` mixin — blue vertical gradient for admin sidebar

### Vendored CSS (in `src/main/webapp/css/`)

- `bootstrap/bootstrap.min.css`
- `bootstrap/bootstrap-icons.min.css`
- `bootstrap/fileinput.min.css`
- `jQuery/dataTables/datatables.min.css`
- `wysiwyg/summernote-bs5.min.css`

### Icons

- **Bootstrap Icons** — primary, `bi`/`bi-*` classes, `@font-face` in `bootstrap-icons.min.css`
- **Font Awesome 4** — vendored webfonts + icon data in `js/iconsets/fontawesome4.json`, used by the iconpicker
- **Glyphicons Halflings** — vestigial BS3 files, not referenced in templates
- **Question-type SVGs** — 12 inline SVG files in `/images/form-svgs/`: `barcode.svg`, `body.svg`, `checkboxFreetext.svg`, `date.svg`, `dropdown.svg`, `image.svg`, `info.svg`, `multipleChoice.svg`, `numbered.svg`, `numbers.svg`, `slider.svg`, `text.svg`. Referenced by `QuestionType.getIconPath()` and rendered in `tabOptions.html`.

### Fonts

- `css/bootstrap/fonts/bootstrap-icons.woff` / `.woff2` (used)
- `css/fonts/fontawesome-webfont.*` (used by iconpicker)
- `css/fonts/glyphicons-halflings-regular.*` (vestigial, unused)
- `css/wysiwyg/font/summernote.*` (used)
- No custom webfonts for body text; default font stack

---

## JavaScript

### Architecture

**jQuery 3.7.1** is the foundation of virtually all custom JS. No React/Angular/Vue. No ES modules except `iconpicker.js`.

### Custom JS files

**Admin side:**

| File | Purpose |
|---|---|
| `js/application.js` | App bootstrap: datepickers, DataTables, Summernote init, BS5 `data-bs-*` patches |
| `js/helper/dialog.js` | Dialog overlay (jQuery Mobile-style events) |
| `js/helper/dragNDropList.js` | Admin drag-and-drop lists (clinic assignment) |
| `js/helper/htmlUtilities.js` | Frontend text-length validation: `HtmlUtilities.getVisibleText(html)` mirrors the backend `HtmlUtilities.getVisibleText()`; `HtmlUtilities.updateWysiwygTextLengthValidation()` for live WYSIWYG editor feedback |
| `js/helper/image.js` | Image upload validation (jpg/png only) |
| `js/helper/localization.js` | Multi-language form editing UI (add/delete/collapse language blocks) |
| `js/iconpicker.js` | **Only ES module** — searchable icon dropdown (fork of dogukanakkaya/iconpicker) |

**Mobile/Survey side:**

| File | Purpose |
|---|---|
| `js/mobile/survey/survey.js` | **Core survey engine** (1,153 lines): question rendering, AJAX submission, debounce, retry |
| `js/mobile/survey/navigation.js` | Nav bar title, progress, prev/next buttons |
| `js/mobile/survey/selector.js` | Answer selection per question type |
| `js/mobile/survey/selectBundle.js` | Bundle selection UI, language lists |
| `js/mobile/survey/helpMode.js` | Help mode overlay config |
| `js/mobile/survey/model/*.js` (10 files) | JS model objects mirroring backend DTOs: `Bundle`, `BundleQuestionnaire`, `Encounter`, `Questionnaire`, `Question`, `Answer`, `Response`, `Condition`, `Configuration`, `PointOnImage` |
| `js/mobile/helper/survey/mobileApplication.js` | Internet probe (sync `$.get` on `/images/logo.svg`), canvas → base64 |
| `js/mobile/helper/pseudonymization.js` | Sync AJAX to pseudonymization service |
| `js/mobile/helper/user.js` / `login.js` / `footer.js` | Mobile page init (jQuery Mobile-style events) |
| `js/mobile/helper/survey/questionStyleEnhancer.js` | Question label/widget centering |
| `js/mobile/helper/survey/stepsizeRounding.js` | Slider step size rounding |
| `js/mobile/helper/selector/freeTextCleaner.js` | Emoji stripping (mathiasbynens/emoji-regex) |

### AJAX

**No `fetch()`, no `XMLHttpRequest`** — all network calls use **jQuery AJAX** (`$.ajax`, `$.get`).

Key endpoints (from `survey.js`):
- `$.ajax` → `scores` (draft/interim submit)
- `$.ajax` → `encounter` (final encounter submit)
- `$.ajax` → `finishQuestionnaire?questionnaireId=...` (final submit)
- `$.get` → `/pseudonymization/pseudonym` (sync, with retry)

### Static resource serving

Configured in `AppConfig.addResourceHandlers()`:

| Path | Location | Cache |
|---|---|---|
| `/css/**` | `/css/` (webapp) | 7 days |
| `/js/**` | `/js/` (webapp) | 7 days |
| `/images/**` | `/images/` (webapp) | 7 days |
| `/configuration/**` | `/configuration/` | 0 (no cache) |
| `/conf/**` | `/conf/` (webapp) | 7 days |

### PWA

`conf/app.webmanifest` — PWA manifest for the mobile survey.

---

## i18n (Internationalization)

### Server-side (primary)

- **MessageSource** `.properties` bundles in `src/main/resources/message/`:
  - `messages.properties` (default/fallback) + 18 locale variants: `ar`, `dari`, `de_DE`, `en_GB`, `es_ES`, `fa_IR`, `fr_FR`, `hi_IN`, `it_IT`, `ku`, `nl_NL`, `no_NO`, `pl_PL`, `pt_PT`, `ru_RU`, `sq_AL`, `sv_SE`, `tr_TR`
  - `message/language/countryCodes_*.properties` and `languageCodes_*.properties`
  - `message/validation/validationMessages_*.properties`
- **Locale resolver**: `CookieLocaleResolver` (default `de_DE`)
- **Locale change**: `LocaleChangeInterceptor` (paramName=`lang`)

### Frontend

- `localization.js` — UI for editing content per language (localized form fields)
- `application.js` — maps server locale codes to widget locale codes (Summernote, datepicker)
- FileInput locales: `js/bootstrap/locales/de.js`, `es.js`
- Summernote locales: `summernote-de-DE.min.js`, `summernote-es-ES.min.js`
- `#localeChanger` dropdown in mobile UI (read by `selectBundle.js`/`user.js`)

### Thymeleaf message pattern

```html
th:text="${messages.get(#locale, 'key', 'Fallback text')}"
```

---

## Webapp Directory Structure

```
src/main/webapp/
├── conf/           — app.webmanifest (PWA)
├── css/            — vendored CSS (bootstrap, jQuery, wysiwyg, fonts)
├── fhir-dstu3-xsd/ — FHIR DStu3 XSD schemas
├── fhir-r4-xsd/    — FHIR R4 XSD schemas
├── fhir-r4b-xsd/   — FHIR R4B XSD schemas
├── fhir-r5-xsd/    — FHIR R5 XSD schemas
├── images/         — logos, favicons, body-part SVGs, flagicons/
├── js/             — all JavaScript (see structure below)
├── META-INF/       — context.xml (Tomcat)
└── WEB-INF/
    ├── web.xml
    ├── admin/      — admin/index.html
    ├── bundle/     — edit.html, list.html
    ├── clinic/     — edit.html, list.html
    ├── condition/  — edit.html, listQuestion.html
    ├── configuration/ — edit.html
    ├── encounter/  — completed, list, mailCanceled, mailReactivated, schedule, show
    ├── error/      — accessdenied, clinicNotFound, internalservererror, maintenance, pagenotfound, sessionTimeout
    ├── fragments/  — 18 fragment files (header, footer, forms, structures, resourceFragment, tabOptions, bodyImages, etc.)
    ├── helper/     — var.html, localeHelper/ (5 files)
    ├── invitation/ — edit.html, list.html
    ├── layout/     — 9 layout templates (main, admin, error, mobile, mobileQuestionnaire, mobileUser, login, pinlogin, editQuestion)
    ├── mapping/    — list.html, map.html, uploadtemplate.html
    ├── mobile/
    │   ├── survey/ — bundleScheduled, bundles, bundleTest, check, questionnaire
    │   └── user/   — edit, login, password, passwordreset, pinlogin, register
    ├── navigation/ — admin.html, mobileAdmin.html, mobileNavigation.html
    ├── question/   — edit.html, list.html, previewModal.html
    ├── questionnaire/ — edit.html, list.html, import/result.html, import/upload.html
    ├── score/      — edit.html, list.html
    ├── statistic/  — index.html, onetimestatistic.html
    └── user/       — edit.html, list.html, mailtoall.html, rights.html
```

### JS directory structure

```
src/main/webapp/js/
├── application.js          — admin bootstrap
├── iconpicker.js           — ES module (only modern JS)
├── iconsets/               — JSON icon data (bootstrap5.json, fontawesome4.json, bootstrap_subset.json)
├── bootstrap/              — bootstrap.min.js, fileinput.min.js, locales/
├── helper/                 — dialog.js, dragNDropList.js, htmlUtilities.js, image.js, localization.js
├── jQuery/                 — jquery.min.js, jquery-barcode.min.js, dataTables/
├── mobile/
│   ├── helper/
│   │   ├── survey/         — mobileApplication.js, questionStyleEnhancer.js, stepsizeRounding.js
│   │   ├── selector/       — freeTextCleaner.js
│   │   └── footer.js, login.js, pseudonymization.js, user.js
│   └── survey/
│       ├── model/          — answer.js, bundle.js, bundleQuestionnaire.js, condition.js,
│       │                     configuration.js, encounter.js, pointOnImage.js, question.js,
│       │                     questionnaire.js, response.js
│       ├── helpMode.js, navigation.js, selectBundle.js, selector.js, survey.js
├── modernizr/              — modernizr-custom.js
├── sortable/               — Sortable.min.js, jquery-sortable.js
├── svg/                    — svg.min.js
├── wysiwyg/                — summernote-bs5.min.js, summernote-de-DE.min.js, summernote-es-ES.min.js
└── zxing/                  — zxing.min.js
```

---

## Known Issues

1. **Typo in template**: `src/main/webapp/WEB-INF/mapping/map.html:907` contains `th:unleass=` (should be `th:unless`).
2. **Orphan view name**: `return "mobile/survey/encounter"` in `SurveyController` has no matching template file `WEB-INF/mobile/survey/encounter.html`. The survey page is `questionnaire.html`.
3. **Stray image**: `src/main/webapp/images/flagicons/ NC.png` has a leading space in the filename.
4. **Inert properties**: `spring.thymeleaf.*` in `application.properties` are not consumed (no Spring Boot). `LEGACYHTML5` mode in properties doesn't match `HTML` mode in `AppConfig.java`.
5. **Vestigial fonts**: `glyphicons-halflings-regular.*` (BS3) in `css/fonts/` are not referenced in any template.
6. **Stale version string**: `resourceFragment.html` line 28 references `/css/mobile/previewModal.css` with a version that does not match the rest of the resources. Update it when bumping the next version.

---

## Conventions for New Frontend Work

### Adding a new admin view

1. Create `src/main/webapp/WEB-INF/<domain>/<action>.html`
2. Start with `layout:decorate="~{layout/main}"`
3. Set title: `th:with="title=${messages.get(#locale, 'key', 'Default')}"`
4. Content in `layout:fragment="content"`
5. Use `~{fragments/forms :: inputWithLabel(...)}` for form fields
6. Use `${messages.get(#locale, 'key', 'fallback')}` for all text
7. Use `sec:authorize="hasRole('ROLE_ADMIN')"` for admin-only actions
8. For nested list forms, use `th:name="|list[${counter.get()}].path|"` with `counter.increment()`/`counter.clear()`

### Adding a new fragment

1. Create in `src/main/webapp/WEB-INF/fragments/` (or `helper/` for utility fragments)
2. Use named parameters: `~{fragments/myFragment :: myFragment(param1=..., param2=...)}`
3. For form fields, follow the `fragments/forms.html` pattern with `th:field="*{__${path}__}"`

### Adding a new CSS class

1. Add to the appropriate `.less` file (`admin/` or `mobile/`)
2. Use LESS variables for colors/sizes, not hardcoded values
3. Follow existing naming: `btn-mobile`, `btn-lowEmphasis`, `d-bp-flex`, `d-bp-none`, `bi-large`, `bi-xlarge`
4. The LESS build runs automatically at `mvn compile`

### Adding a new JavaScript file

1. Place in the appropriate directory:
   - Admin: `js/helper/` or top-level `js/`
   - Mobile: `js/mobile/survey/` or `js/mobile/helper/`
2. Use jQuery (not `fetch`, not ES modules — except `iconpicker.js`)
3. Register in `fragments/resourceFragment.html` in the appropriate fragment (`adminJS` or `mobileJS`)
4. Use the current `?version=` cache-busting string (match the other resources in `resourceFragment.html`)
5. For i18n messages consumed by JS, use the `fragments/surveyMessages.html` pattern (a `strings` array built from `th:inline="javascript"`)

### Adding a new i18n message

1. Add to `src/main/resources/message/messages.properties` (and all 18 locale variants)
2. Use in templates: `${messages.get(#locale, 'key', 'Fallback')}`
3. For JS: add to the `strings` array in `fragments/surveyMessages.html`

### Do NOT

- Do NOT use `th:insert` or `th:replace` — always use `layout:insert`/`layout:replace` (Layout Dialect)
- Do NOT use CDN links — all assets are local
- Do NOT use `fetch()` or `XMLHttpRequest` — use jQuery AJAX
- Do NOT use ES modules (except `iconpicker.js`)
- Do NOT add Node/npm/webpack/gulp — the build is Maven-only
- Do NOT add CSS variables (`--var`) — use LESS variables (`@var`)
- Do NOT create CSS/JS files outside `src/main/resources/less/` (LESS) or `src/main/webapp/js/` (JS)
