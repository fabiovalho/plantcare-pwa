# PlantCare Testing Environment: Current State

## Purpose and evidence limits

This inventory records what the checked-out repository and its existing engineering documentation establish about PlantCare. It is intended to inform later testing-environment design; it does not define a target architecture.

Evidence labels used below:

- **Verified here**: directly visible in this checkout or its local Git metadata.
- **Reported in existing documentation**: asserted by the architecture assessment from a separately inspected source copy or screenshots; the underlying evidence is not present here.
- **Inference**: a technical conclusion drawn from the stated evidence.
- **Unknown**: not established by the available evidence.

The checkout is on branch `starting-project` at `a9a3ee2`; `origin/starting-project` is its upstream tracking ref. Local source files do not establish which revisions are deployed. No production service was contacted during this inventory.

## 1. Component inventory

| Component | Responsibility and evidence | Status |
|---|---|---|
| `index.html` | Italian-language single page; declares a textarea (`textInput`), microphone and submit buttons, status area, and links `style.css` and `app.js`. | Verified here: `index.html:1-37` |
| `app.js` | Looks up the page elements, optionally initializes `webkitSpeechRecognition` in `it-IT`, handles speech results/errors, validates nonempty text, sends JSON to a fixed endpoint, and updates status. | Verified here: `app.js:1-77` |
| `style.css` | Page, container, textarea, buttons, and status-area presentation. No application state or network behavior is present. | Verified here: `style.css:1-60` |
| Browser speech recognition | Optional browser-provided `webkitSpeechRecognition`; absent support is surfaced in the status area. | Verified in frontend source: `app.js:11-42`. Browser availability and speech service behavior are environment-dependent. |
| Google Apps Script web app | Existing assessment describes `doPost(e)` as request entry point and parser helpers as business logic. | Reported in existing documentation only; external source `~/Documents/dev/codigo.gs` is not in this checkout. See `docs/architecture/current-state-assessment.md:140-179`. |
| Google Sheets | Existing assessment describes `Piante` lookup and `Registro` append persistence via Apps Script. | Reported in existing documentation only; no spreadsheet or backend source is in this checkout. See `docs/architecture/current-state-assessment.md:146-179`. |
| GitHub Pages | Existing assessment reports a static-site source on branch `master`, repository root. | Screenshot-reported in existing documentation (`docs/architecture/current-state-assessment.md:9,64`); not verified against GitHub settings here. |

## 2. Component interaction map

```mermaid
flowchart LR
    User -->|types text or requests speech input| Browser
    Browser -->|optional webkitSpeechRecognition| Speech[Browser speech API]
    Browser -->|loads local HTML, JS, CSS| Hosting[Static hosting]
    Browser -->|POST application/json: {text}| GAS[Google Apps Script /exec]
    GAS -->|reported: reads Piante, appends Registro| Sheets[Google Sheets]
```

The browser request is verified in `app.js:1-2,44-76`: `POST`, `Content-Type: application/json`, a JSON object with `text`, and `mode: "no-cors"`. The service-side operations and hosting node are based on the existing assessment and are not independently verified from this checkout. In particular, `no-cors` prevents the frontend code from reading the response, and the UI reports success whenever `fetch` resolves; it does not inspect a backend success field (`app.js:57-71`).

### Interface contract visible in the frontend

| Field | Observed value |
|---|---|
| Endpoint | Hard-coded Apps Script `/exec` URL in `app.js:1-2` |
| Method and mode | `POST`, `no-cors` (`app.js:57-60`) |
| Header | `Content-Type: application/json` (`app.js:60-62`) |
| Body | `{ "text": trimmedInput }` (`app.js:44-45,63-65`) |
| Response handling | No body or status interpretation; resolved fetch leads to success UI and clears input (`app.js:66-71`) |

Existing documentation reports backend JSON branches for empty input, no matched plants, appended records, and caught errors, but those contracts depend on the absent external `codigo.gs` copy (`docs/architecture/current-state-assessment.md:146-179`). The deployed contract is unknown.

## 3. External dependency inventory

| Dependency | Use | Evidence and test-environment consequence |
|---|---|---|
| Browser DOM and `fetch` | UI, event handling, HTTP request | Verified in `index.html` and `app.js`; can be simulated or exercised in a browser environment. No browser tooling is declared in the repository. |
| `webkitSpeechRecognition` | Speech-to-text input | Optional, vendor-prefixed global; depends on browser implementation, permissions, microphone, and likely a browser-managed service. A deterministic local substitute would need a stub/mock. |
| Google Apps Script | Request processing and spreadsheet access | Backend source is absent here. Existing assessment describes a deployed web app. Local isolated reproduction has not been demonstrated. |
| Google Sheets | Plant/alias lookup and activity persistence, as reported | Production spreadsheet is an external stateful dependency. No local schema fixture, export, or test spreadsheet configuration is present in the checkout. |
| GitHub Pages | Static hosting, reported | Hosting serves static files; exact deployment configuration and deployed revision are unknown from local repository evidence. |
| Git/GitHub remote | Source history and possible publication path | Local Git metadata has remote `origin` at the GitHub SSH URL; that alone does not establish credentials, branch rules, Pages settings, or workflow execution. |

No third-party frontend libraries, runtime packages, build tools, package manifest, or lockfile were found in the repository file inventory. This is a repository observation, not a claim about external hosting configuration.

## 4. Data and persistence inventory

### Frontend data

The page accepts one free-form text string. Typed input is trimmed before submission; speech result text is copied into the same textarea (`app.js:18-24,44-65`). The frontend has no visible local persistence, cache, database, or offline queue.

### Backend and spreadsheet data (reported, not verified here)

The existing architecture assessment attributes the following layout and behavior to an external Apps Script source and supplied screenshots:

| Sheet | Reported structure/use | Evidence provenance |
|---|---|---|
| `Piante` | First row treated as headings; columns A/B used for plant name and comma-separated aliases. Other screenshot-reported columns include category, location, water, observations, pH, spraying, and tap-water flag. | Backend usage reported at `docs/architecture/current-state-assessment.md:120,146-179`; full screenshot-derived columns at `:180-220`. |
| `Registro` | Append five positional values: date, plant, action, blank note, original text. Screenshot-reported headings are `data`, `Pianta`, `azione`, `Nota`, `TestoOriginale`. | Backend behavior reported at `:146-149`; sheet screenshot details at `:180-220`. |
| `Dashboard`, `Fabio planning`, `Roadmap` | Reported spreadsheet tabs; no usage reported in inspected Apps Script copy. | Screenshot-reported/no backend reference, `:180-220`. |

The assessment also reports normalization, action detection, alias matching, within-message deduplication, and a default `manutenzione` action. Since its source file is outside this checkout, these are not verified implementation facts for this inventory. No stable plant or record identifier or enforced relational constraint is evidenced in the reported layout; the plant-name relationship appears to be application-level matching (inference from reported behavior).

## 5. Configuration and secrets inventory

| Item | Finding |
|---|---|
| Backend URL | A full Apps Script deployment URL is embedded as a string in `app.js:1-2`. It is configuration, not proof of a credential. The URL’s current validity and deployment identity are unknown. |
| Speech locale/options | `it-IT`, non-continuous, no interim results, hard-coded in `app.js:14-16`. |
| Deployment settings | Existing assessment reports Apps Script deployment `plantcare api`, version 1, executing as script owner and accessible to everyone, plus GitHub Pages `master` root source. These are screenshot-reported and may have changed (`docs/architecture/current-state-assessment.md:9,64`). |
| Local environment configuration | No `.env` or environment-specific application config was found. `.gitignore` excludes `.env` and `.env.local` (`.gitignore:15-17`), but that does not prove credentials exist or are used. |
| Credentials/secrets | No credential file or secret reference is visible in the frontend checkout. Whether Apps Script, Sheets, GitHub, or hosting credentials exist elsewhere is unknown. The hard-coded URL must not be mistaken for an authentication secret. |
| Spreadsheet identity | Existing assessment names spreadsheet `plantcare`, sourced from screenshots. Its ID, access controls, test counterpart, and current layout are unknown here. |

No production endpoint or resource was called to check these values.

## 6. Current development and deployment workflow

### Verified local workflow evidence

- The checkout contains plain HTML, CSS, and JavaScript and no package manifest, build script, or test configuration (`index.html`, `app.js`, `style.css`, repository inventory).
- Git history contains commits for the initial app and architecture/engineering documentation. The current checked-out branch is `starting-project`; the documented Pages branch `master` is not the current local branch (`git branch`/`git log` evidence gathered for this inventory).
- No CI workflow files or deployment scripts are present in the repository inventory.

### Reported operational workflow

The existing assessment says GitHub Pages uses `master` at the repository root and the Apps Script was deployed as a web app. The exact publication trigger, build behavior, deployment procedure, Apps Script versioning/promotion process, and linkage from source commits to deployed versions are not documented or verified. The assessment explicitly says deployed frontend and backend revisions were not established (`docs/architecture/current-state-assessment.md:9,20-24`).

The separate Docker experiment documents an attempted development environment and reports that it was not adopted as mandatory; its setup and results are historical documentation, not current app workflow evidence (`docs/engineering/docker-experiment.md:63-86`).

## 7. Testing capabilities and limitations

### Can be tested locally or with controlled substitutes

- HTML structure and asset references can be inspected or checked locally without external services.
- CSS rendering can be evaluated in a browser without Apps Script or Sheets.
- Frontend validation and UI state can be exercised with a browser and stubbed DOM/API objects; speech recognition and `fetch` can be replaced in a test harness (technical inference from browser API boundaries).
- The request body and click-handler behavior can be checked against a local HTTP stub if the endpoint is made controllable in a harness; currently the URL is hard-coded and no harness exists.

### Current limitations

- No automated unit, integration, or browser test suite, test runner, or declared test command is present.
- No Apps Script source is in this checkout, so its parser, request handler, response serialization, and write behavior cannot be independently tested from these files.
- No Sheets schema fixture, isolated spreadsheet, or non-production Apps Script deployment is identified.
- Speech recognition depends on browser support, user permission, microphone, and external browser behavior; deterministic tests need a mock or carefully controlled environment.
- `no-cors` hides response content from the frontend. A test of UI success cannot establish that the backend accepted or persisted a record (`app.js:57-71`).
- The frontend and backend source/deployed revision correspondence is unverified. A passing local check would not establish production parity.

## 8. Isolation and reproducibility assessment

**Frontend isolation: feasible in principle, not currently packaged.** The static page has no build-time dependencies and can be served locally or loaded in a browser; browser APIs and the network call still require stubs or controlled replacements for deterministic tests.

**Backend isolation: not established.** Apps Script and `SpreadsheetApp` are managed runtime/service dependencies according to the existing external-source account. There is no backend source, runtime emulator, fixture, or test deployment in this checkout. It is unknown whether backend business logic has been separated sufficiently to run independently.

**Persistence isolation: not established.** The reported spreadsheet uses positional columns and named tabs. No dedicated test spreadsheet, schema setup, reset procedure, or data seeding/export mechanism is documented here. Testing writes against the production sheet would violate the objective and is not required for this inventory.

**Environment reproducibility: low for integrated behavior.** The frontend itself is dependency-light, but external service deployment settings, spreadsheet contents, backend source revision, and service identities are not versioned alongside it. Existing Docker experiment findings concern tool execution and do not provide an app integration environment.

## 9. Open questions

1. What exact Apps Script source is current, where is its source of truth, and which deployment/version is active?
2. Which Git commit and files are currently served by GitHub Pages, and are the reported `master` root settings still current?
3. What is the authoritative request/response contract, including content-type behavior, error semantics, and browser/CORS implications?
4. Is there a non-production Apps Script deployment and dedicated spreadsheet with safe credentials and representative fixtures?
5. What are the authoritative sheet schemas, required columns, locale/time-zone expectations, and data validation rules?
6. Are there backend logs, execution quotas, authorization settings, or triggers that affect testability and failure diagnosis?
7. What browsers and speech input behavior must be supported, and can speech service calls be omitted from automated acceptance tests?
8. How are changes currently reviewed and released, and what human-controlled steps promote frontend and backend revisions?
9. Are there external secrets or account settings used by the current deployment that are not represented in this repository?
10. Is the checked-out branch expected to merge into `master`, and what branch protection or CI checks apply? Local metadata does not answer this.

## 10. Preliminary architectural implications

These implications describe constraints on a future design discussion, not a target design:

- The frontend has a small local surface and can be exercised without production services if DOM, speech, and HTTP boundaries are controllable.
- End-to-end confidence is currently constrained by the missing backend source and absence of identified non-production Apps Script and Sheets resources.
- The fixed endpoint and unreadable `no-cors` response make isolated request testing and confirmation of backend outcomes difficult with the current frontend implementation.
- Data-oriented tests require an authoritative, versioned description of the spreadsheet layout and a safe isolated dataset.
- Reproducibility requires establishing which source revisions and settings correspond to deployments; current documentation explicitly leaves this unresolved.

## Inspected repository evidence

The following files were inspected directly for this inventory:

- `index.html` — page structure and asset references.
- `app.js` — browser behavior, speech API, endpoint, request and status handling.
- `style.css` — presentation rules.
- `.gitignore` — ignored local/environment file patterns.
- `docs/architecture/current-state-assessment.md` — prior assessment, provenance limits, and reported external backend/deployment/data details.
- `docs/engineering/agent-permission-model.md` — project permission boundaries relevant to isolated testing and production resources.
- `docs/engineering/docker-experiment.md` — historical development-environment findings and adoption decision.
- Local Git metadata (`git status`, branch, log, remotes) and complete tracked/non-Git file listing — checkout state and presence/absence of build, test, workflow, and backend files.

Line references use repository-relative paths and refer to the inspected checkout. External `codigo.gs` and screenshot evidence are cited only through the prior assessment; they were not inspected as part of this task.
