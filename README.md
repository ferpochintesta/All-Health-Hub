# 🏥 All Health Hub — Operational Portal & AI Knowledge Assistant

**All Health Hub** is a centralized internal Single-Page Web Application (SPA) built on **Google Apps Script** for **All Health Medical Group (AHMG)**. Designed primarily for Virtual Assistants (VAs), Front Desk staff, and Clinical Support teams, it consolidates insurance portals, provider directories, clinic logistics, medication refill protocols, credentialing status, and a conversational **RAG (Retrieval-Augmented Generation) AI Assistant** powered by **Google Gemini**.

---

## 🚀 Core Modules & Features

### 1. 🛡️ Insurance Portal Payer (`module_insurance`)
* **Smart Payer & Note Search:** Searches payers by name or scans internal bulleted notes (`•`) for matching keywords, displaying contextual snippets directly in search results.
* **Visual Galleries:** Browse all insurance payers alphabetically by logo (`Browse All`) or visually inspect sample insurance cards (`Insurance Cards`) to identify plans quickly.
* **Portal & Credential Details:** Displays direct portal links (automatically extracted from Google Sheets Rich Text hyperlinks or raw URLs), shared access credentials, smart-linked notes, and high-resolution front/back ID card galleries.
* **📡 Network Status Engine *(Built-in / Currently Commented Out in UI)*:**
  * Evaluates whether a provider is `In Network`, `Out of Network`, `Mixed`, or `Undefined` for a selected payer and clinic location.
  * **MD vs. APN Billing Logic:** MDs are checked directly against `MD Summary`. For APNs, the engine checks the clinic's daily **Head of Office** (`Mon`–`Fri`): if a Head MD is assigned and physically scheduled at that location (or via Telemed for *Englewood Cliffs*), the visit is evaluated under the **Head MD's credentialing**; otherwise, it falls back to the **APN's own credentialing** (`APN Summary`).
  * **Strict Rutherford Isolation:** Automatically separates *Rutherford* (Medical) from *Rutherford Spa* so schedules and services never bleed between the two facilities.
  * **Payer Blacklist:** Automatically excludes `Medicaid` and `Amerigroup` from the Network Status selector and index.

### 2. 👨‍⚕️ Medical Providers Directory (`module_providers`)
* Multi-Source Data Aggregation: Merges clinical services and MA assignments (`PROVIDERS_ASSIGNMENT_DB`) with weekly schedules, demographics, credentials, and specialties (`PROVIDERS_SCHEDULE_DB`).
* **Multi-Faceted Real-Time Filtering:**
  * Search by **Provider Name**.
  * Filter by **Services** vs. **Specialists** (grouped dynamically via `<optgroup>`, including an *All Specialists* filter).
  * Filter by **Office Location** (dynamically parsed from schedule strings), **Languages Spoken**, **Provider Gender** (`M` / `F`), and **Patient Minimum Age** (`0` to `18+`, where a provider with `+16` matches queries for patients aged 16 and older).
* Displays provider photo, assigned **Medical Assistant (MA)**, **NPI**, **DEA**, warning notes, and formatted Monday–Friday schedules.

### 3. 📂 Common Documents (`module_docs`)
* Connects directly to the master Google Drive protocols folder (`COMMON_DOCS_FOLDER_ID`).
* Resolves **Google Drive Shortcuts** (`application/vnd.google-apps.shortcut`) to their target files and assigns native MIME-type icons (Docs, Sheets, Slides, Forms, PDFs, Folders, Images, Videos).
* Instant client-side search filter with XSS-safe DOM rendering.

### 4. 📍 Office Locations (`module_offices`)
* Displays all active clinics (automatically hiding rows where Status is `Close` or `Closed`).
* Filter by **Office Name**, **Medical Service Offered** (dynamically extracted from `<b>...</b>` tags), and **Wheelchair Accessibility** (`♿ Accessible Only`).
* Shows facility photo, address, parking availability, Office Manager, clickable phone (`tel:`), fax, Google Maps & Street View links, scrollable list of offered services, and a **one-click bridge** (`View Providers in this Office`) that jumps directly to the Providers module pre-filtered for that clinic.

### 5. 💊 Medication Guidelines (`module_meds`)
* **Two-Stage Hybrid Refill Lookup:**
  1. **Phase 1 — Exact Match:** Searches comma-separated medication lists and category names in `MEDS_DB`. Returns an `✅ EXACT MATCH` badge with the exact protocol.
  2. **Phase 2 — AI Inference (`gemini-flash-lite-latest`):** If not found (e.g., brand names, typos like `"xanaxx"`, or unlisted generics), Gemini corrects spelling, identifies the drug class, and maps it strictly to one of AHMG's official protocol categories (e.g., mapping benzodiazepines/ADHD meds to `Narcotics/Controlled`), returning an `✨ AI INFERENCE` badge.
* **Safe Fallback:** If a drug does not belong to any specific category, displays the **General Refill Protocol** (*Seen in the last month* vs. *Not seen in the last month*).

### 6. ✨ AI Smart Search (`module_ai`)
* **Conversational RAG Assistant (`gemini-flash-latest`):** Maintains multi-turn chat memory (`aiChatHistory`) in a WhatsApp-style bubble UI with a `Clear Chat` (`🗑️`) button.
* **Weighted Keyword & Routing Engine (`searchKnowledgeDB`):**
  * **Routing Map Super-Bonus (`+1000 pts`):** Matches domain keywords (e.g., `botox`, `medicaid`, `weave`, `price`, `telemedicine`) and dynamically learned provider names (`DYNAMIC_PROVIDERS`) to authoritative target documents. If any document scores $\ge 1000$, strict routing activates and filters out lower-scoring noise.
  * **Title Match Bonus (`+500 pts`)** + **Heading/Row/Frequency Scoring** (`+15` / `+10` / `+1` per occurrence).
  * Injects the top 3 full documents + conditional `Offices Data` (when location keywords are detected) into Gemini with `temperature: 0.1`.
* **Clickable Source Citations:** Automatically links every cited `[Source Document]` at the bottom of the AI's answer directly to its Google Drive URL.
* **Automated Contradiction Detection:** If Document A contradicts Document B, Gemini flags `hasContradiction: true`, displays a red warning banner to the user, and logs the conflict to the `CONTRADICTIONS_LOG` sheet for management review.

---

## 🗄️ Google Sheets & Drive Database Specifications

To maintain the application without breaking parsers, **strictly preserve the tab names and column orders** detailed below.

### 1. Insurance Database (`INSURANCE_DB`)
* **Required Tab Name:** `Sheet2`
* **Note on Merged/Grouped Rows:** If `Column B (Payer Name)` is left blank on subsequent rows for a multi-portal payer, the script automatically inherits the Payer Name from the nearest populated row above it.
* **Columns:**
  * `Col A (0)`: Logo URL (Google Drive link or direct image URL)
  * `Col B (1)`: Payer Name
  * `Col C (2)`: Portal Name (supports embedded Rich Text Hyperlinks or plain URL text)
  * `Col D (3)`: Notes (use `•` bullets to separate items; supports `Label: https://...` smart-linking)
  * `Col E (4)`: Access Credentials (Username / Password)
  * `Col F–J (5–9)`: Sample Insurance ID Card Image URLs (up to 5 images per entry)

### 2. Providers Assignment Database (`PROVIDERS_ASSIGNMENT_DB`)
* **Required Tab Name:** `Sheet1`
* **Columns:**
  * `Col A (0)`: Provider Name *(also used by the indexer if the file is named `"Provider / MA assignment"` to auto-learn `DYNAMIC_PROVIDERS`)*
  * `Col B (1)`: Assigned Medical Assistant (MA)
  * `Col C+ (2+)`: Individual Service Columns (Header = Service Name; cell values containing `Y` or `Si` assign that service to the provider)
  * `First Blank Header Column`: Treated as the **Provider Notes** column (stops service column scanning)

### 3. Providers Schedule & Credentials Database (`PROVIDERS_SCHEDULE_DB`)
* **Required Tab Name:** `By Provider`
* **Columns:**
  * `Col A (0)`: Provider Name (matched via case-insensitive `.includes()` against Assignment DB)
  * `Col B–F (1–5)`: Weekly Schedule (`Mon`, `Tue`, `Wed`, `Thu`, `Fri`) — e.g., `"Hackensack 9-5"`, `"Rutherford Spa 10-6"`, `"Telemed 9-5"`
  * `Col G (6)`: Provider Photo URL (Drive link or direct URL)
  * `Col H (7)`: Gender (`M` or `F`)
  * `Col I (8)`: Languages Spoken (comma-separated, e.g., `English, Spanish`)
  * `Col J (9)`: NPI Number (if prefixed like `"NPI 1234567890"`, text before the first space is stripped)
  * `Col K (10)`: DEA Number (same space-stripping helper applied)
  * `Col L (11)`: Credentialing Name (exact provider header name used in `CREDENTIALING_GRID_ID`; defaults to `Col A` if blank)
  * `Col M (12)`: Provider Type (`MD` or `APN`; defaults to `MD`)
  * `Col N (13)`: Minimum Patient Age (`Age +`) — accepts `0`, `16`, `+16`, `16+` (handled safely so `0` is preserved)
  * `Col O (14)`: Specialties — comma-separated (e.g., `Cardiology, Internal Medicine`); leave blank for general/non-specialist providers

### 4. Offices Database (`OFFICES_DB`)
* **Required Tab Name:** `Sheet1`
* **Columns:**
  * `Col A (0)`: Office Name
  * `Col B (1)`: Physical Address
  * `Col C (2)`: Phone Number
  * `Col D (3)`: Fax Number
  * `Col E (4)`: Office Photo URL
  * `Col F (5)`: Google Maps URL
  * `Col G (6)`: Google Street View URL
  * `Col H (7)`: Wheelchair Accessible (`TRUE`, `Yes`, or `No`)
  * `Col I (8)`: Parking Information
  * `Col J (9)`: Office Manager
  * `Col K (10)`: Services Offered HTML *(Auto-populated by `indexDriveDocuments()` from the `"SERVICES BY LOCATION"` Google Doc!)*
  * `Col L (11)`: Office Notes
  * `Col M (12)`: Status (set to `Close` or `Closed` to hide the location from the app)
  * `Col N–R (13–17)`: Daily **Heads of Office** (`Mon`, `Tue`, `Wed`, `Thu`, `Fri`) — must match Hub Provider Names for APN supervision billing

### 5. Medication Guidelines Database (`MEDS_DB`)
* **Required Tab Name:** `Sheet1`
* **Columns:**
  * `Col A (0)`: Medication Category (e.g., `Diabetic Meds`, `Narcotics/Controlled`, `Blood Pressure Meds`)
  * `Col B (1)`: Comma-separated list of exact medication names (brand and generic)
  * `Col C (2)`: Refill Criteria & Clinical Protocol text

### 6. AI Knowledge Base (`KNOWLEDGE_DB`)
* **Required Tab 1:** `Sheet1` *(Auto-wiped and rebuilt by `indexDriveDocuments()`)*
  * `Col A (0)`: Document Name | `Col B (1)`: File Type | `Col C (2)`: Drive URL | `Col D (3)`: Extracted Structured Content (capped at 45,000 chars/cell)
* **Required Tab 2:** `CONTRADICTIONS_LOG`
  * Appends `[Timestamp, User Query, Contradiction Details, "Automatically logged by Gemini"]` whenever conflicting protocols are found.

### 7. Credentialing Grid & Payer Logos (`CREDENTIALING_GRID_ID` & `PAYER_LOGOS_ID`)
* **`CREDENTIALING_GRID_ID`:** Must contain tabs `MD Summary` and `APN Summary`. The parser dynamically scans `Column A` for the cell `"Payers"` (header row containing provider names across `Col B+`) down to the row `"Action Item"`. Cell values `"Approved"` $\rightarrow$ `In Network` (green), `"Stop"` $\rightarrow$ `Out of Network` (red), any other text $\rightarrow$ `Undefined` (gray with raw cell note).
* **`PAYER_LOGOS_ID`:** Reads the first sheet (`getSheets()[0]`). `Col A (0)` = Payer Name, `Col B (1)` = Logo URL.

---

## ⚙️ Script Properties & Environment Setup

Configure the following keys under **Project Settings $\rightarrow$ Script Properties**:

| Property Key | Description |
| :--- | :--- |
| `LOGO_ID` | Google Drive File ID for the company logo rendered in `doGet()`. |
| `GEMINI_API_KEY` | Google AI Studio API Key (requires access to `gemini-flash-latest` and `gemini-flash-lite-latest`). |
| `COMMON_DOCS_FOLDER_ID` | Master Google Drive Folder ID scanned by both `Common Documents` and `indexDriveDocuments()`. |
| `INSURANCE_DB` | Spreadsheet ID for Insurance Portals & Cards (`Sheet2`). |
| `PROVIDERS_ASSIGNMENT_DB` | Spreadsheet ID for Provider Services & MA Assignments (`Sheet1`). |
| `PROVIDERS_SCHEDULE_DB` | Spreadsheet ID for Provider Schedules, NPI/DEA, Age & Specialties (`By Provider`). |
| `OFFICES_DB` | Spreadsheet ID for Clinic Locations & Heads of Office (`Sheet1`). |
| `MEDS_DB` | Spreadsheet ID for Medication Refill Categories & Criteria (`Sheet1`). |
| `KNOWLEDGE_DB` | Spreadsheet ID storing the RAG index (`Sheet1`) and `CONTRADICTIONS_LOG`. |
| `CREDENTIALING_GRID_ID` | Spreadsheet ID for the AHMG Credentialing Grid (`MD Summary`, `APN Summary`). |
| `PAYER_LOGOS_ID` | Spreadsheet ID for Network Status payer logos. |

*Note: System-generated keys (`CACHE_OFFICES`, `CACHE_DOCS`, `CACHE_PROVIDERS_0..N`, `CREDENTIALING_INDEX_CACHE_0..N`, `PAYER_LOGOS_CACHE_0..N`, and `DYNAMIC_PROVIDERS`) are managed automatically inside `ScriptProperties`.*

### Required Google Cloud / Apps Script Configuration (`appsscript.json`)
* **Runtime:** V8 (`America/Montevideo` timezone)
* **Web App Access:** Execute as `USER_DEPLOYING`, Access `DOMAIN`
* **Enabled Advanced Services:** **Drive API v3** (`userSymbol: "Drive"`) — **CRITICAL:** Required for temporary Google Docs OCR conversion of `.pdf` and `.docx` files during `indexDriveDocuments()`.

---

## 🔄 Maintenance & Routine Operations

### 1. Refreshing App Caches (`updateSystemCache`)
To deliver instant load times and avoid Google Sheets quota limits, **Offices, Docs, Providers, Credentialing, and Payer Logos** are cached inside `ScriptProperties`. Large payloads (`CACHE_PROVIDERS`, `CREDENTIALING_INDEX_CACHE`, `PAYER_LOGOS_CACHE`) use `saveChunkedCache()` / `readChunkedCache()` to split JSON strings into safe **8,000-character chunks** (bypassing Apps Script's 9KB per-property limit).
* **When to run:** Whenever you update provider schedules, add new providers/offices, upload new files to Common Docs, or update the Credentialing Grid.
* **Recommended Trigger:** Set up a time-driven trigger in Apps Script to run `updateSystemCache` every hour or every night.

### 2. Re-Indexing the AI Knowledge Base (`indexDriveDocuments`)
Scans `COMMON_DOCS_FOLDER_ID` recursively (skipping files matching `KNOWLEDGE_CONFIG.IGNORED_DOCS`) and converts Google Docs (preserving Markdown headings `#`, `##`, `###` and bold subheaders), Google Sheets (row-to-header key-value pairs), Google Slides, PDFs (via Drive v3 OCR), and Word `.docx` files into `KNOWLEDGE_DB`.
* **Special Automated Side-Effects During Indexing:**
  1. **`"SERVICES BY LOCATION"` Google Doc:** Automatically parses `Heading 2` (Service Name), `Heading 3` (Target Offices, supporting multi-line/comma/ampersand lists and strict *Rutherford* vs. *Rutherford Spa* isolation), and body text (bulleted descriptions), writing the compiled HTML directly into **Column K** of `OFFICES_DB`! *(Run `updateSystemCache()` afterward so the Offices UI reflects the updated Column K).*
  2. **`"Provider / MA assignment"` Google Sheet:** Automatically extracts provider last/first names (>3 letters) from Column A and saves them into the `DYNAMIC_PROVIDERS` property to boost AI search routing.
* **Recommended Trigger:** Run `indexDriveDocuments` manually after protocol edits or via a nightly time-driven trigger (ensure execution stays within the 6-minute Apps Script limit if many PDFs/Word docs require OCR).

### 3. Enabling the Network Status Feature in UI
The backend and frontend JS for **Network Status** are complete, tested, and ready, with only the HTML entry button and view containers commented out in `Index.html`. To activate it:
1. Open `Index.html`.
2. Uncomment `<button class="btn-action" onclick="initNetworkStatus()">📡 Network Status</button>` inside `#insuranceModule`.
3. Uncomment the `#networkPayerSelectionView` and `#networkFilterView` `<div>` blocks directly below `#detailView`.
4. Ensure `CREDENTIALING_GRID_ID` and `PAYER_LOGOS_ID` are set in Script Properties (or run `setupNewSpreadsheets()`), run `updateSystemCache()`, and deploy a new Web App version.

### 4. Diagnostic Utilities
* `testGeminiConnection()`: Tests API key validity and logs round-trip latency (ms) against `gemini-flash-latest`.
* `checkAvailableModels()`: Lists all Gemini models and token limits available to the configured `GEMINI_API_KEY`.

---

## 🔒 Security Architecture

1. **XSS Sanitization (`DOMPurify 3.1.6`):** All dynamic HTML rendered from spreadsheets or Gemini AI responses is sanitized via `DOMPurify.sanitize(..., { ADD_ATTR: ['target'] })` or injected via `textContent`.
2. **Protocol Whitelisting (`toDirectLink`):** Converts Google Drive file links (`/d/{ID}`) into safe `https://drive.google.com/thumbnail?id={ID}&sz=w1000` URLs and strictly blocks non-`http(s)://` schemes (preventing `javascript:` or `data:` URI injection).
3. **Prompt Injection Armor:** Both `processSmartQuery` and `identifyCategoryWithGemini` isolate user input inside `<user_input>` tags paired with strict `system_instruction` rules prohibiting instruction overrides or system prompt leakage.
4. **Per-User Rate Limiting (DoS Protection):** Uses `CacheService.getScriptCache()` (`RATE_LIMIT_{userEmail}`) to cap AI Smart Search queries at **10 requests per 60 seconds per user**.
5. **Safe Error Handling:** Internal stack traces are logged privately to Stackdriver (`console.error`) while returning sanitized, user-friendly fallback alerts to the client.

---

## 📁 Suggested Project File Structure

*(Note: Ensure code blocks are separated cleanly into their respective `.gs` and `.html` files inside the Apps Script editor)*

* `appsscript.json` — Manifest, OAuth scopes, timezone, and Drive v3 Advanced Service definition.
* `Config.gs` — `DATABASES` registry and `KNOWLEDGE_CONFIG` (`IGNORED_DOCS` blacklist & `ROUTING_MAP`).
* `Main.gs` — `doGet()`, `include()`, `getAppModules()`, `updateSystemCache()`, `toDirectLink()`, chunked cache helpers, and property setup utilities.
* `Modules.gs` — Backend controllers for Insurance, Network Status & Credentialing, Providers, Common Docs, Offices, and Medication search.
* `Indexer.gs` — `indexDriveDocuments()` recursive Drive crawler, OCR converter, and `"SERVICES BY LOCATION"` / `DYNAMIC_PROVIDERS` sync engines.
* `AI.gs` — `processSmartQuery()`, `searchKnowledgeDB()`, `identifyCategoryWithGemini()`, `logContradiction()`, and Gemini diagnostic helpers.
* `Index.html` — Main SPA layout and module view containers.
* `Styles.html` — Responsive CSS styling for cards, grids, badges, and chat UI.
* `Scripts.html` — Client-side navigation, multi-filter logic, DOMPurify rendering, Network Status UI flow, and conversational AI state management.
