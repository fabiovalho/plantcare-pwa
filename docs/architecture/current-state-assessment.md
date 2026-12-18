# PlantCare Current State Architecture Assessment

## 1. Executive Summary

PlantCare is a static web application hosted through GitHub Pages. Its frontend consists of HTML, CSS, and vanilla JavaScript. The browser accepts typed or speech-transcribed text and sends it to a Google Apps Script web app, which parses plant names and activities and appends records to Google Sheets.

The checked-out frontend is small and has no framework, package manifest, automated test infrastructure, web app manifest, or service worker. The frontend directly manipulates the DOM and handles input validation, status messages, and HTTP submission in `app.js`. The separately inspected Apps Script source, `codigo.gs`, places request orchestration and persistence in `doPost(e)` and uses spreadsheet sheet names and positional columns directly.

Operational configuration evidence supplied for this assessment identifies a GitHub Pages source on `master` at the repository root and an Apps Script web app deployment named `plantcare api`, version 1, executing as the script owner and accessible to everyone. These settings are screenshot-derived; the screenshots are not stored in this repository. The exact deployed Apps Script source revision and deployed GitHub Pages commit have not been verified. Locally available `starting-project` and `origin/master` have different histories but identical latest tree contents.

The main observed constraints are limited client visibility into backend outcomes, dependence on spreadsheet layout, sequential append operations without visible rollback, and no automated tests or explicit backend logging in the inspected source. These are source-level observations and risks, not evidence that a production failure or unauthorized access has occurred.

## 2. System Context and Scope

### Scope

This baseline describes:

- The frontend files `index.html`, `app.js`, and `style.css` in the PlantCare repository.
- The separately inspected Google Apps Script copy at `~/Documents/dev/codigo.gs` (resolved during inspection as `/home/fabio/Documents/dev/codigo.gs`). This file is external to the frontend repository.
- Operational details supplied from Google Apps Script, GitHub Pages, and Google Sheets screenshots.
- The local Git branch and commit comparison performed during investigation.

No production requests were made. No deployment was performed. Operational screenshot findings below are attributed to the supplied screenshots, not independently verified through service APIs. Source code evidence describes the available source copy; it does not prove that the copy is the deployed version.

### Evidence labels

- **Verified in source/repository:** Directly visible in inspected source files or local Git metadata.
- **Screenshot-reported:** Shown in the operational screenshots supplied for this assessment; screenshots are not checked into this repository.
- **Inference:** A conclusion derived from the visible implementation and labeled as such.
- **Unknown:** Not established by available source, repository metadata, or supplied screenshots.

## 3. Architecture Overview

### System context diagram

```mermaid
flowchart LR
    User[PlantCare user]
    Browser[Browser]
    Pages[GitHub Pages static hosting]
    Speech[Browser webkitSpeechRecognition API]
    GAS[Google Apps Script web app]
    Sheets[Google Sheets spreadsheet: plantcare]

    User -->|types or speaks text| Browser
    Pages -->|serves index.html, app.js, style.css| Browser
    Browser -->|optional speech recognition| Speech
    Browser -->|POST JSON text| GAS
    GAS -->|reads Piante, appends Registro| Sheets
```

The static hosting and external service relationships are established by the source and operational screenshots. The browser-to-Apps Script request is evidenced by `app.js:1-2,57-66`; spreadsheet access is evidenced by `codigo.gs:3,25-33,120-125`. The system context diagram does not imply that the currently deployed assets or backend match the inspected source.

### High-level characteristics

| Area | Current state | Evidence |
|---|---|---|
| Frontend | Static HTML/CSS/vanilla JavaScript | `index.html:1-37`; `app.js:1-77`; `style.css:1-60` |
| Speech input | Optional vendor-prefixed browser API, Italian locale | `app.js:11-16` |
| HTTP interface | Browser `fetch` POST to a hard-coded Apps Script URL, `mode: "no-cors"` | `app.js:1-2,57-66` |
| Backend | Apps Script `doPost(e)` plus parsing and response helpers | External `codigo.gs:1-179` |
| Persistence | Google Sheets via `SpreadsheetApp` | External `codigo.gs:3,25-33,120-125` |
| Hosting | GitHub Pages, branch `master`, root directory | Screenshot-reported operational configuration |
| PWA/offline support | No manifest, service worker, or offline implementation found in repository | Repository inventory; `index.html:1-37` |

## 4. Component Architecture

### Component diagram

```mermaid
flowchart TB
    subgraph StaticSite[GitHub Pages static site]
        HTML[index.html<br/>UI markup and asset references]
        JS[app.js<br/>DOM, speech, validation, HTTP, status]
        CSS[style.css<br/>presentation]
        HTML --> JS
        HTML --> CSS
    end

    subgraph AppsScript[Google Apps Script PlantCareAPI]
        Entry[doPost(e)<br/>request orchestration and persistence]
        Parse[parseMessage(text)]
        Action[detectAction(text)]
        Plants[getPlants()]
        Normalize[normalize(text)]
        Dedupe[removeDuplicates(entries)]
        Response[jsonResponse(obj)]
        Entry --> Parse
        Parse --> Action
        Parse --> Plants
        Parse --> Normalize
        Parse --> Dedupe
        Entry --> Response
    end

    Sheets[(Google Sheets: plantcare)]
    JS -->|POST text| Entry
    Plants -->|read Piante| Sheets
    Entry -->|append rows to Registro| Sheets
```

The HTML references the local script and stylesheet (`index.html:8,35`). The function boundaries and spreadsheet calls shown for Apps Script are present in the external source copy (`codigo.gs:1-179`).

### Component inventory

| Component | Responsibility | Architectural relationship |
|---|---|---|
| `index.html` | Declares the PlantCare page, textarea, microphone button, submit button, and status region (`index.html:12-35`). | Loads `style.css` and `app.js`; IDs are selectors used by the script (`index.html:8,16-31,35`; `app.js:4-7`). |
| `app.js` | Configures endpoint, initializes optional speech recognition, binds click events, validates/serializes text, sends request, updates UI (`app.js:1-77`). | Couples DOM interaction, frontend behavior, and HTTP submission in one file. |
| `style.css` | Styles page layout and controls (`style.css:1-60`). | Presentation only; it has no visible state or network logic. |
| Apps Script `doPost(e)` | Parses request, validates text and detected entries, appends records, returns JSON output (`codigo.gs:1-46`). | Entry point coordinating parsing and spreadsheet writes. |
| Apps Script parser helpers | Normalize user text, read plant aliases, classify action, match plants, and deduplicate entries (`codigo.gs:48-171`). | Business parsing is implemented in ordinary JavaScript functions but `parseMessage` obtains plant data through `SpreadsheetApp`-backed `getPlants()`. |
| `jsonResponse(obj)` | Serializes response and sets JSON MIME type (`codigo.gs:173-179`). | Used by backend success and error branches. |

## 5. Frontend Architecture

### Initialization and UI

`index.html` defines the UI in Italian: a textarea (`textInput`), microphone button (`micButton`), submit button (`sendButton`), and status container (`status`) (`index.html:16-31`). It loads `style.css` in the document head and `app.js` after the body content (`index.html:8,35`).

At script evaluation, `app.js` reads the four elements using `document.getElementById` and declares `recognition` (`app.js:4-9`). It then conditionally initializes speech recognition and registers button click listeners (`app.js:11-16,33-77`). There is no separate module system or framework in the inspected files.

### Speech input

The script checks for `webkitSpeechRecognition` on `window`, constructs it if available, sets `lang` to `it-IT`, and disables continuous and interim results (`app.js:11-16`). The result handler copies the first transcript into the textarea and updates status; the error handler displays the browser event error (`app.js:18-30`). Clicking the microphone button reports unsupported speech recognition if initialization did not occur; otherwise, it displays a listening message and calls `recognition.start()` (`app.js:33-42`).

The source copy defines `onresult` and `onerror`; no completion, cancellation, or stop handler appears in `app.js:18-42`.

### Submission behavior

The submit click handler trims the textarea value, returns with a validation message for blank input, and otherwise displays a loading message (`app.js:44-54`). It sends JSON containing a single `text` property to `SCRIPT_URL` with `method: "POST"`, `mode: "no-cors"`, and `Content-Type: application/json` (`app.js:56-66`). If `fetch` resolves, it displays a success message and clears the textarea; if the promise rejects or throws, it displays the error (`app.js:68-76`).

The handler does not read a response body or test a response field before presenting success (`app.js:57-71`). The `no-cors` mode also means this implementation does not have a readable response available to its JavaScript logic.

### Styling

`style.css` supplies global page styling, a centered max-width container, heading and textarea styles, flex layout for buttons, per-button colors, and a status panel (`style.css:1-60`). No state-specific CSS classes are present in the inspected stylesheet.

## 6. Backend Architecture

### Source provenance

The inspected backend copy is the external file `~/Documents/dev/codigo.gs`, resolved to `/home/fabio/Documents/dev/codigo.gs`. It is not in the frontend repository’s tracked file inventory. The operational screenshots identify an Apps Script project named `PlantCareAPI`, but exact correspondence between this source copy and the deployed project/version is **unknown**.

### Request orchestration

`doPost(e)` obtains the active spreadsheet’s `Registro` sheet, parses `e.postData.contents` as JSON, reads and trims `data.text`, and returns a logical error for empty text (`codigo.gs:1-13`). It calls `parseMessage(text)` and returns an error when no entries are detected (`codigo.gs:15-23`). For each entry it appends five values to `Registro`: current date, plant, action, empty string, and original trimmed text (`codigo.gs:25-33`). It returns a success object with `entries` (`codigo.gs:35-38`). A catch block returns `success: false` and the exception string (`codigo.gs:40-45`).

### Parsing and transformation

`parseMessage(text)` normalizes the input, reads plants through `getPlants()`, detects one action, matches aliases using substring inclusion, and removes duplicate plant/action pairs (`codigo.gs:48-72`).

`detectAction(text)` searches configured keyword groups for `innaffiatura`, `osmocote`, `potatura`, `trapianto`, `manutenzione`, and `malattia`; if no keyword is found it returns `manutenzione` (`codigo.gs:74-118`). `normalize(text)` lowercases, applies Unicode NFD normalization, and strips combining marks (`codigo.gs:151-156`). `removeDuplicates(entries)` deduplicates within the current parsed message using `plant + "_" + action` as the key (`codigo.gs:158-171`).

`getPlants()` reads the `Piante` sheet’s data range, skips the first row, treats the first two columns as plant name and comma-separated aliases, and normalizes those values (`codigo.gs:120-149`).

### Error behavior

Explicit logical error responses cover empty text and no detected plants (`codigo.gs:8-23`). Other thrown errors are caught and returned as JSON string values (`codigo.gs:40-45`). The source copy contains no explicit logging calls, retry logic, or rollback around sequential row appends (`codigo.gs:25-45`).

## 7. Data Architecture

### Operational spreadsheet

The spreadsheet name and worksheet structures below are **screenshot-reported** from the supplied Google Sheets operational screenshots. The screenshots are not stored in the repository. The script’s usage of worksheet names and column positions is independently visible in `codigo.gs`.

Spreadsheet: **`plantcare`**

| Worksheet | Columns shown in operational screenshot | Current source usage |
|---|---|---|
| `Piante` | A `Pianta`; B `Alias`; C `Categoria`; D `Luogo`; E `acqua`; F `Osservazioni`; G `PH acqua`; H `Vaporizzazioni`; I `ok rubinetto` | Backend source reads only A and B, skipping row 1 (`codigo.gs:120-145`). |
| `Registro` | A `data`; B `Pianta`; C `azione`; D `Nota`; E `TestoOriginale` | Backend appends five positional values: date, plant, action, empty string, original text (`codigo.gs:25-33`). |
| `Dashboard` | Empty | No use found in the inspected backend source. |
| `Fabio planning` | Manually maintained data unrelated to PlantCare | No use found in the inspected backend source. |
| `Roadmap` | Product planning information | No use found in the inspected backend source. |

The operational screenshots indicate all listed tabs exist. The available Apps Script source references only `Piante` and `Registro` (`codigo.gs:3,120-125`).

### Spreadsheet data model

```mermaid
erDiagram
    PIANTE ||--o{ REGISTRO : "plant name matched in application logic"
    PIANTE {
        string Pianta
        string Alias
        string Categoria
        string Luogo
        string acqua
        string Osservazioni
        string PH_acqua
        string Vaporizzazioni
        string ok_rubinetto
    }
    REGISTRO {
        datetime data
        string Pianta
        string azione
        string Nota
        string TestoOriginale
    }
```

The relationship is an **application-level inference**, not an enforced spreadsheet key: the backend uses plant names and aliases to match records and writes the plant name string into `Registro` (`codigo.gs:54-64,132-145`). No persistent plant ID, record ID, or uniqueness constraint appears in the source copy. `Registro` column labels are screenshot-reported; positional write behavior is source-verified.

## 8. API Contract

### Request

| Property | Contract evidenced by source |
|---|---|
| Method | `POST` in frontend request options (`app.js:57-59`). |
| Destination | Hard-coded Apps Script `/exec` URL in `SCRIPT_URL` (`app.js:1-2`). |
| Mode | `no-cors` (`app.js:59`). |
| Header | `Content-Type: application/json` (`app.js:60-62`). |
| Body | JSON object `{ "text": "..." }`; frontend value is trimmed before serialization (`app.js:45,63-65`). |

### Backend response bodies

`jsonResponse(obj)` JSON-serializes the object and sets the output MIME type to JSON (`codigo.gs:173-179`). The visible response shapes are:

| Condition | Body shape | Source |
|---|---|---|
| Empty/falsey text after trim | `{ success: false, error: "Texto vazio" }` | `codigo.gs:8-13` |
| No plants matched | `{ success: false, error: "Nenhuma planta detectada", originalText: text }` | `codigo.gs:17-23` |
| Rows appended | `{ success: true, entries: parsed.entries }` | `codigo.gs:35-38` |
| Caught exception | `{ success: false, error: err.toString() }` | `codigo.gs:40-45` |

The source copy does not explicitly set HTTP status codes. The frontend does not consume any response JSON and reports success after the fetch promise resolves (`app.js:57-71`). Therefore the frontend cannot distinguish the backend’s logical error bodies from its success body in the inspected implementation. This describes client-visible behavior only; it does not establish a particular deployed response or storage outcome.

## 9. Data Flows

### Data flow diagram

```mermaid
sequenceDiagram
    actor User
    participant Browser as Browser frontend
    participant Speech as webkitSpeechRecognition
    participant API as Apps Script doPost(e)
    participant Plants as Google Sheets Piante
    participant Log as Google Sheets Registro

    alt User dictates text
        User->>Browser: Click microphone
        Browser->>Speech: start()
        Speech-->>Browser: transcript result
        Browser->>Browser: Set textarea and status
    else User types text
        User->>Browser: Enter text in textarea
    end
    User->>Browser: Click Registra
    Browser->>Browser: trim and reject blank input
    Browser->>API: POST JSON {text}, no-cors
    API->>API: Parse JSON; trim text
    API->>Plants: Read rows and aliases
    Plants-->>API: Plant names and aliases
    API->>API: Normalize, match plants, detect action, deduplicate
    alt Entries detected
        loop Each parsed entry
            API->>Log: appendRow(date, plant, action, empty, original text)
        end
        API-->>Browser: JSON success object
    else Empty input, no plant, or exception
        API-->>Browser: JSON error object
    end
    Note over Browser: Frontend does not inspect response JSON; fetch resolution triggers its success message and input clearing.
```

The flow corresponds to frontend handlers (`app.js:18-25,33-42,44-76`) and backend processing (`codigo.gs:1-45,48-72,120-179`). The diagram shows response objects produced by the source copy; because the frontend uses `no-cors` and does not read them, it does not imply that those bodies are visible to the browser code.

## 10. Infrastructure and Deployment

### GitHub Pages

The supplied GitHub Pages configuration screenshot reports:

- Repository: `fabiovalho/plantcare-pwa`.
- Publishing mode: Deploy from a branch.
- Branch: `master`.
- Directory: root.
- Hosting: GitHub Pages.

These are screenshot-reported operational settings. The currently deployed commit has not been identified.

### Apps Script deployment

The supplied Apps Script deployment screenshot reports:

- Project: `PlantCareAPI`.
- Active deployment: `plantcare api`.
- Type: Web App.
- Version: 1.
- Date: 15 May 2026.
- Execution identity: script owner.
- Access: Everyone.

These are screenshot-reported operational settings. Deployment settings do not establish that the external `codigo.gs` copy is the code in version 1; source correspondence remains unverified.

### Branches and source consistency

Local Git inspection found:

- Local `starting-project` at `db0bac3dffbd2e91af7002b21e1db9d5a6b7efd1` (`Initial PlantCare PWA`).
- Local remote-tracking `origin/master` at `6934d68155f6174cfc06888f9afa1c340586e789` (`rollback to no-cors mode to script js`).
- `origin/master` has two commits after `starting-project`; the intermediate commit is `03e2719` (`add cors to script js`).
- Both latest refs resolve to tree `6a42a92985a70d8cc87ea0b0de9123bed913b7a9` and have the same tracked file inventory: `.gitignore`, `app.js`, `index.html`, `style.css`.

This is a local branch comparison, not live deployment evidence. No fetch was performed during branch investigation. The locally available remote-tracking references may not reflect current GitHub tips.

### Deployment diagram

```mermaid
flowchart LR
    Repo[GitHub repository<br/>fabiovalho/plantcare-pwa]
    Branch[master branch<br/>root directory]
    Pages[GitHub Pages]
    Client[User browser]
    GASProject[Apps Script project<br/>PlantCareAPI]
    Deployment[Web App deployment<br/>plantcare api, version 1]
    Spreadsheet[Google Sheets<br/>plantcare]

    Repo --> Branch --> Pages --> Client
    Client -->|POST to configured /exec URL| Deployment
    GASProject --> Deployment
    Deployment --> Spreadsheet
```

Repository/branch and Apps Script deployment details in this diagram are screenshot-reported where noted above. The exact deployed commit and deployed source revision remain unknown.

## 11. External Dependencies

| Dependency | Use | Evidence/status |
|---|---|---|
| Browser DOM APIs | Element selection, event registration, textarea and status updates | `app.js:4-7,18-24,33-77` |
| `webkitSpeechRecognition` | Optional speech-to-text input | `app.js:11-16,18-30,33-42`; browser availability is conditional. |
| Fetch API | Asynchronous POST request | `app.js:57-66` |
| Google Apps Script `SpreadsheetApp` | Accesses active spreadsheet, reads `Piante`, appends `Registro` rows | External `codigo.gs:3,25-33,120-125` |
| Google Apps Script `ContentService` | Produces JSON output | External `codigo.gs:173-179` |
| Google Sheets | Plant lookup and activity persistence | Sheet structures are screenshot-reported; code use is visible in external `codigo.gs`. |
| GitHub Pages | Static site hosting | Operational configuration screenshot. |

No third-party frontend libraries or package manifest are present in the tracked frontend repository inventory.

## 12. Technical Quality Assessment

### Modularity and cohesion

- **Verified:** Markup, style, and behavior are in separate files (`index.html:1-37`; `style.css:1-60`; `app.js:1-77`).
- **Verified:** The frontend submit handler combines input reading, validation, status changes, request creation, and outcome handling (`app.js:44-77`).
- **Verified:** Backend helper functions provide named parsing boundaries, while `doPost(e)` coordinates request handling and persistence (`codigo.gs:1-46,48-179`).
- **Technical risk:** Frontend responsibilities are concentrated in `app.js`; backend request orchestration and sheet writes are concentrated in `doPost(e)`. This increases the impact of changes to those flows but is not evidence of an existing defect.

### Coupling and configuration

- **Verified:** Frontend code directly selects fixed DOM IDs and writes to element properties (`app.js:4-7,21-24`).
- **Verified:** The Apps Script URL is hard-coded in `app.js:1-2`.
- **Verified:** Backend worksheet names and column positions are hard-coded (`codigo.gs:3,25-33,120-145`).
- **Technical risk:** Changes to endpoint or spreadsheet layout require compatible source/configuration changes; the code does not show schema/header validation.

### Testability

- **Verified:** No automated tests or test-runner/package configuration were found in the frontend repository’s tracked inventory.
- **Verified:** Frontend initialization depends directly on browser globals and DOM elements (`app.js:4-16`).
- **Verified:** Backend parsing calls `getPlants()`, which depends on `SpreadsheetApp` (`codigo.gs:48-52,120-149`).
- **Technical risk:** Isolated tests of frontend handlers or `parseMessage` require a browser/service environment or controlled substitutes for those dependencies.
- **Unknown:** Tests or test environments outside the inspected repository and Apps Script copy were not established.

### Reliability and data integrity

- **Verified:** The frontend trims and rejects blank input (`app.js:45-51`); the backend also checks for empty text and no detected plants (`codigo.gs:5-23`).
- **Verified:** The frontend reports success after `fetch` resolves, without reading the backend JSON `success` value (`app.js:57-71`).
- **Technical risk:** The displayed success state does not confirm that the backend returned logical success or that rows were persisted.
- **Verified:** Backend entries are appended sequentially, with no visible rollback (`codigo.gs:25-33`).
- **Technical risk:** An error during a multi-entry append could occur after earlier rows were appended; the source has no transaction/rollback logic (`codigo.gs:25-45`).
- **Verified:** Duplicate removal applies within one parsed request (`codigo.gs:158-171`); the frontend has no explicit in-flight submission guard (`app.js:44-57`).
- **Technical risk:** Repeated or overlapping submissions can result in repeated write attempts; actual occurrence depends on user actions and runtime behavior.

### Maintainability

- **Verified:** The frontend is a small, direct static implementation with no framework or package manifest in the tracked files.
- **Verified:** No README or operational documentation is in the tracked frontend file inventory.
- **Technical risk:** Hard-coded endpoint, worksheet names, and positional spreadsheet assumptions increase the coordination needed when operational details change (`app.js:1-2`; `codigo.gs:3,25-33,120-145`).
- **Unknown:** Maintenance procedures, ownership, and deployment documentation outside this repository were not inspected.

## 13. Security Considerations

- **Screenshot-reported:** The Apps Script web app deployment is configured to execute as the script owner and allow access to Everyone. This describes the supplied deployment screenshot, not a live re-check.
- **Verified:** The frontend includes a publicly delivered `/exec` endpoint URL in source (`app.js:1-2`) and no request token or credential is shown (`app.js:57-66`).
- **Unknown:** Whether additional access controls exist outside the visible source or whether deployment configuration has changed since the screenshot is unknown.
- **Verified:** `app.js` inserts the speech transcript and recognition error into `innerHTML` (`app.js:18-30`).
- **Technical risk:** Dynamic values are interpreted as HTML. The inspected code does not escape them or render them as plain text.
- **Verified:** Backend receives free text, performs substring matching, and stores the original text in the appended row (`codigo.gs:5-6,25-33,54-67`).
- **Unknown:** Actual spreadsheet sharing permissions and effective data access are not established by source. No penetration testing or production requests were performed.

## 14. Technical Constraints and Risks

| Classification | Constraint or risk | Evidence |
|---|---|---|
| Verified constraint | Client uses `no-cors` and does not inspect response JSON. | `app.js:57-71` |
| Technical risk | Client success UI may be shown for backend logical-error response outcomes if the fetch promise resolves. | `app.js:57-71`; backend error responses `codigo.gs:8-23,40-45` |
| Verified constraint | Recognition uses vendor-prefixed `webkitSpeechRecognition` only. | `app.js:11-16` |
| Technical risk | Dynamic transcript/error content flows to `innerHTML`. | `app.js:18-30` |
| Verified constraint | Spreadsheet names/fields are referenced by fixed names and positions. | `codigo.gs:3,25-33,120-145` |
| Technical risk | Sequential append calls have no visible all-or-nothing handling. | `codigo.gs:25-45` |
| Technical risk | No cross-request deduplication or in-flight submission guard is visible. | `codigo.gs:158-171`; `app.js:44-57` |
| Verified constraint | No automated testing infrastructure or explicit backend logging was found in the inspected files. | Frontend tracked inventory; `codigo.gs:1-179` |
| Unknown | Current production deployment code and deployed frontend commit. | Not established by supplied source or screenshots. |

These risks describe plausible consequences of the visible implementation. They are not claims that failures, duplicates, or security incidents have occurred.

## 15. Known Unknowns

1. **Backend source identity:** Does `/home/fabio/Documents/dev/codigo.gs` correspond exactly to Apps Script deployment `plantcare api`, version 1?
2. **Frontend deployment identity:** Which exact commit is currently served by GitHub Pages? The local branch comparison does not identify a deployed commit.
3. **Remote ref freshness:** Are local `origin/master` and `origin/starting-project` refs current on GitHub? The investigation did not fetch.
4. **Spreadsheet IDs and ownership:** What is the spreadsheet ID, owner, and actual sharing policy? The supplied screenshots identify the spreadsheet as `plantcare` but do not establish these properties here.
5. **Sheet consistency:** Do the live headers and values still match the screenshot-reported columns and the positional code assumptions?
6. **Unused operational tabs:** Are `Dashboard`, `Fabio planning`, or `Roadmap` used by scripts, formulas, or workflows outside the inspected source? No use appears in `codigo.gs`.
7. **HTTP status behavior:** What HTTP status codes does the deployed Apps Script return for logical errors and caught exceptions? The source constructs response bodies but does not set a status code.
8. **Operational logging:** Are Apps Script execution logs, alerts, or monitoring reviewed outside the source file?
9. **Test coverage:** Are tests or a non-production integration environment maintained outside the frontend repository?
10. **Accessibility/browser support:** What browser range and accessibility requirements are operationally expected? The source alone does not establish those requirements.

## 16. Evidence and References

### Repository source files

- [`index.html`](../../index.html) — UI markup, local asset links, and script inclusion. Key sections: lines 1-10, 12-35.
- [`app.js`](../../app.js) — endpoint, DOM selection, speech handlers, submit handler, request configuration, and status handling. Key sections: lines 1-16, 18-42, 44-77.
- [`style.css`](../../style.css) — page, control, and status styles. Key sections: lines 1-60.
- `.gitignore` — repository ignore rules; it does not configure runtime or deployment.

### External source copy

- `~/Documents/dev/codigo.gs` (inspected at `/home/fabio/Documents/dev/codigo.gs`) — external to this repository. Key sections: `doPost(e)` lines 1-46; `parseMessage` lines 48-72; `detectAction` lines 74-118; `getPlants` lines 120-149; `normalize` lines 151-156; `removeDuplicates` lines 158-171; `jsonResponse` lines 173-179.

### Operational screenshot evidence

The following details were supplied from operational screenshots and are not represented in tracked repository files:

- GitHub Pages repository/source branch/directory settings.
- Apps Script project/deployment/version/execution/access settings.
- Google Sheets spreadsheet name, worksheet names, and visible column headers.

The screenshot files are not included in this repository, so this document records their reported contents without local image-file links.

### Git evidence

Local Git investigation compared `starting-project` (`db0bac3dffbd2e91af7002b21e1db9d5a6b7efd1`) and `origin/master` (`6934d68155f6174cfc06888f9afa1c340586e789`). They have distinct histories; `origin/master` includes `03e2719` and `6934d68` after the common starting commit. Their latest locally available trees are both `6a42a92985a70d8cc87ea0b0de9123bed913b7a9`. This establishes source-tree equality between those local refs only, not the live deployment.

### Repository inventory limitations

The frontend tracked inventory at investigation time is `.gitignore`, `app.js`, `index.html`, and `style.css`. No `manifest.json`, service worker, icon asset, offline implementation, package manifest, test infrastructure, README, or GitHub Pages workflow was found in the tracked tree. This inventory does not make claims about external configuration or files outside the repository.
