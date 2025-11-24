# Event Check-In System with QR Code Tracking - Builder Prompt

## System Overview

Build a **Flask-based event participant check-in system** that automates attendance tracking via QR codes or manual search. The system integrates dynamic spreadsheet schema discovery, maintains comprehensive audit trails, and enables bi-directional spreadsheet (Google Sheets/Excel) read/write operations.

**Core Value**: Converts static participant lists into live, auditable check-in workflows with QR validation, token verification, event isolation, and exportable reports.

---

## 1. System Architecture & Data Flow

### Input Sources
- **User-supplied spreadsheet** (Google Sheets or Excel, XLSX/CSV)
  - First row: headers (column names)
  - Remaining rows: participant data (one row per person)
- **QR code payloads** (scanned via webcam, uploaded as image, or manual entry)
- **User actions** (through web UI): setup, event creation, check-in, search, export
- **Configuration**: column mappings, QR payload template, token policies, event list

### Output Artifacts
- **Updated participant sheet** with new columns:
  - QR code image URLs (stored in designated column)
  - Generated token (if enabled)
  - Event-specific status columns (per event: "checked_in", "pending", "duplicate", etc.)
- **QR code images/links** (one per participant; stored locally or via service)
- **Per-event check-in sheets** (new sheet created per event containing full check-in records with timestamps, tokens, status)
- **Audit log** (tabular export: timestamp, action_type, actor, affected_record, result, notes)
- **CSV/XLSX exports** (any table: participants, events, audit log, event-specific sheets)
- **Dashboard statistics** (participants by status, check-in counts by event/point, error summary)
- **UI feedback** (color-coded: success green, warning amber, error red with detailed messages)

### Data Processing Pipeline
1. **Import**: Parse spreadsheet → detect column types → extract participant rows
2. **Schema mapping**: User selects primary ID column, QR field, token field, event status fields
3. **Validation**: Ensure uniqueness of primary ID; verify selected columns exist
4. **QR generation**: Create payload (from selected columns + optional token); encode to QR image
5. **Event initialization**: Create event record; add status columns to sheet
6. **Check-in flow**: Scan QR → decode payload → lookup participant by primary ID → verify token → check status → allow/warn/block → log action → update status
7. **Export**: Serialize any table to CSV/XLSX; append audit log

---

## 2. Core Modules & Components

### A. Spreadsheet Import/Export Module (`/app/spreadsheet_handler.py`)
**Responsibilities:**
- Parse uploaded XLSX, CSV, or Google Sheets URL
- Extract headers and rows into Python dictionaries (participants list)
- Validate required columns exist (primary ID, at minimum)
- Write updated data back to XLSX or CSV with new/modified columns
- Support in-memory buffering until user exports
- Handle Google Sheets API if URL provided (optional; fallback to CSV export link)

**Key Functions:**
- `import_spreadsheet(file_path_or_url)` → returns `{headers: [...], participants: [{...}, ...]}`
- `validate_spreadsheet(data, config)` → returns errors/warnings or None
- `export_spreadsheet(data, format, file_path)` → writes to disk/returns download link

---

### B. Schema Detection & Configuration Module (`/app/schema_manager.py`)
**Responsibilities:**
- Analyze participant data; infer column types (text, number, email, phone, etc.)
- Display sample values and uniqueness check for proposed primary ID column
- Collect user selections via multi-step wizard UI
- Validate selections (primary ID must be unique; all columns must exist)
- Store config in session state or persistent JSON file (`config.json`)
- Regenerate/re-validate config on spreadsheet reload

**Key Functions:**
- `detect_columns(participants)` → returns inferred column metadata
- `validate_primary_id(participants, column_name)` → checks uniqueness
- `save_config(config_dict)` → persists to session/file
- `load_config()` → retrieves current config

**Configuration Schema:**
```json
{
  "primary_id_column": "Participant_ID",
  "qr_payload_template": ["Participant_ID", "Email"],
  "token_column": "CheckIn_Token",
  "qr_image_column": "QR_Code_URL",
  "events": ["Event_A", "Event_B"],
  "event_status_columns": {
    "Event_A": "Event_A_Status",
    "Event_B": "Event_B_Status"
  },
  "check_in_points": ["Gate", "Registration", "Seating"],
  "token_expiry_hours": 24,
  "allow_duplicate_override": true,
  "require_token_match": true
}
```

---

### C. QR Code Management Module (`/app/qr_manager.py`)
**Responsibilities:**
- Generate QR payload from selected columns + optional random token
- Encode payload to QR image (PNG/SVG)
- Store QR image in `/static/qr_codes/` or cloud service
- Update participant row with QR image URL
- Decode scanned QR codes (via library or image upload)
- Handle QR validation errors gracefully

**Key Functions:**
- `generate_token()` → returns random alphanumeric string
- `build_qr_payload(participant, config)` → returns string (e.g., "P123|Email|Token")
- `encode_qr_image(payload, participant_id)` → generates image, returns URL
- `generate_all_qr_codes(participants, config)` → bulk operation, updates participant rows
- `decode_qr_from_image(image_bytes)` → returns payload string or error
- `decode_qr_from_string(raw_string)` → returns payload string (manual entry)

**QR Payload Format Example:**
- Template: `[Participant_ID]|[Email]|[Token]`
- Instance: `P001|alice@example.com|ABC123DEF456`

---

### D. Event & Check-In Management Module (`/app/event_manager.py`)
**Responsibilities:**
- Maintain event registry (CRUD: create, read, update, delete events)
- Create per-event check-in tracking sheets/tables
- Manage event status columns in main participant sheet
- Handle check-in workflow: scan/search → validate → log → update status → append to event sheet
- Manage check-in points (gates, desks) per event
- Enforce duplicate detection and configurable override rules
- Track check-in metadata: timestamp, point, token match, status

**Key Functions:**
- `create_event(event_name)` → registers event, creates status column, initializes check-in sheet
- `delete_event(event_name)` → removes from registry and sheets
- `list_events()` → returns active events
- `check_in_participant(event_name, point_name, payload_or_id, override=False)` → orchestrates check-in
- `get_event_check_in_sheet(event_name)` → returns all check-in records for event
- `validate_check_in(participant, config, event_name)` → returns (is_valid, warning_message, override_allowed)

**Check-In Logic:**
```
1. Receive QR payload or manual participant ID
2. Decode payload → extract primary ID
3. Lookup participant in main sheet by primary ID
4. If NOT found → error "Participant not found"
5. If found:
   a. Check event status column:
      - If "checked_in" → warn "Already checked in" (allow override if config.allow_duplicate_override)
      - If "pending" → proceed
   b. If config.require_token_match:
      - Extract token from payload
      - Compare to participant's token
      - If mismatch → warn "Token mismatch" (allow override if enabled)
   c. Create check-in record (timestamp, point, status, payload, token_match)
   d. Append record to event sheet
   e. Update participant's event status column to "checked_in"
   f. Log action to audit trail
   g. Return success with confirmation message
```

**Per-Event Check-In Sheet Structure:**
```
Timestamp | Participant_ID | Email | CheckIn_Point | Token_Match | Status | Notes | Override
2025-11-24 14:30:45 | P001 | alice@... | Gate | Yes | Success | - | No
2025-11-24 14:31:12 | P002 | bob@... | Gate | No | Duplicate | Already in system | Yes
```

---

### E. Audit Log Module (`/app/audit_logger.py`)
**Responsibilities:**
- Record every significant action (setup, QR generation, check-in, error, export, config change)
- Maintain append-only log with full context
- Expose log as viewable/exportable table
- Support filtering by action type, actor, timestamp range

**Key Functions:**
- `log_action(action_type, actor, affected_record, result, details)` → appends to audit log
- `get_audit_log(filters={})` → returns filtered log entries
- `export_audit_log(format)` → returns CSV/XLSX

**Audit Log Schema:**
```
Timestamp | Action_Type | Actor | Affected_Record | Result | Details
2025-11-24 10:00:00 | IMPORT | system | - | Success | Imported 150 participants
2025-11-24 10:15:30 | QR_GENERATE | system | P001-P150 | Success | Generated 150 QR codes
2025-11-24 14:30:45 | CHECK_IN | user@example.com | P001 | Success | Event: Event_A, Point: Gate, Token: Match
2025-11-24 14:31:12 | CHECK_IN | user@example.com | P002 | Warning | Event: Event_A, Point: Gate, Token: Mismatch (Override: Yes)
2025-11-24 15:45:00 | EXPORT | user@example.com | Event_A_Sheet | Success | Exported to XLSX
```

---

### F. Reporting & Statistics Module (`/app/reports_manager.py`)
**Responsibilities:**
- Calculate system-wide and event-specific statistics
- Aggregate check-in counts by status, event, point
- Generate activity summary (recent actions, totals)
- Provide data for dashboard visualization

**Key Functions:**
- `get_system_stats()` → returns `{total_participants, total_events, total_check_ins, errors}`
- `get_event_stats(event_name)` → returns `{event_name, total_registered, checked_in, pending, duplicates}`
- `get_point_stats(event_name, point_name)` → returns `{point_name, total_scanned, successful, duplicates, token_errors}`
- `get_recent_actions(limit=20)` → returns last N audit log entries

---

## 3. User Interface Structure (Flask Templates)

### Pages/Workflows

#### **1. Landing / Authentication**
- `index.html` – Welcome page; login/register if auth required
- `login.html` – User credentials
- `register.html` – New user setup

#### **2. Setup Wizard** (`/templates/setup_wizard.html`)
- **Step 1**: Upload spreadsheet (XLSX, CSV, or paste Google Sheets URL)
- **Step 2**: Review detected columns; preview sample data
- **Step 3**: Select primary ID column; confirm uniqueness
- **Step 4**: Select QR payload columns (multi-select)
- **Step 5**: Choose/create token column
- **Step 5b**: Choose QR image storage column
- **Step 6**: Confirm event list and check-in points
- **Step 7**: Set configuration options (token expiry, duplicate handling, etc.)
- **Step 8**: Review and save configuration
- **Result**: Confirm, generate all QR codes, proceed to main dashboard

#### **3. Main Dashboard** (`/templates/dashboard.html`)
- **Left sidebar**: Navigation menu
  - Check-In
  - Manage Events
  - View Audit Log
  - Reports & Statistics
  - Settings
- **Main panel**: Context-dependent content (see sections below)
- **Top bar**: Current logged-in user, session status, quick-export buttons

#### **4. Check-In Workflow** (`/templates/check_in.html`)
- **Event selector** dropdown (active events)
- **Check-In Point selector** (gate, registration, etc.)
- **Scan interface**:
  - Live webcam feed (if camera available)
  - "Scan QR Code" button (activates camera)
  - **OR** File upload for QR image
  - **OR** Manual text input (for typing participant ID or QR payload)
- **Result display** (modal):
  - Success (green): "✓ Checked in successfully: [Name], [Email], [Timestamp]"
  - Warning (amber): "⚠ Already checked in today. Override? [Yes/No]"
  - Warning (amber): "⚠ Token mismatch. Override? [Yes/No]"
  - Error (red): "✗ Participant not found. Check ID and try again."
- **Live counter** (checked in / pending for current event)

#### **5. Event Management** (`/templates/event_management.html`)
- **Create Event**: Input event name, check-in points, save
- **Event List**: Table of all events
  - Columns: Event Name, Created Date, Status (Active/Inactive), Registered Count, Checked-In Count, Actions (View Sheet, Delete)
  - Bulk actions: Export check-in sheet, Archive event
- **Per-Event Sheet Preview**: Show check-in records in real-time table

#### **6. Manual Search** (`/templates/search_participants.html`)
- **Search box**: Find participant by name, ID, email
- **Results table**: Display matching participants
- **Quick check-in**: Select participant from results → auto-fill check-in form → proceed to check-in

#### **7. Audit Log Viewer** (`/templates/audit_log.html`)
- **Filterable table**:
  - Columns: Timestamp, Action, Actor, Affected Record, Result, Details
  - Filters: Date range, action type, result status
  - Sort: Any column
  - Pagination: 50 rows/page
- **Export button**: Download as CSV/XLSX

#### **8. Reports & Statistics** (`/templates/reports.html`)
- **System Overview**:
  - Total participants, total events, total check-ins
  - Error/warning summary
- **Event Breakdown** (table):
  - Event Name, Registered, Checked In, Pending, Duplicates, Error Rate
  - Drill-down: Click event → view check-in point breakdown
- **Recent Activity**:
  - Last 20 actions (from audit log)
  - Color-coded status
- **Export buttons**: Download full report as XLSX

#### **9. Settings & Configuration** (`/templates/settings.html`)
- **Spreadsheet settings**: Re-upload, re-map columns
- **Event/Point management**: Add/edit/remove events and points
- **Check-in policies**: Token expiry, duplicate handling, require token match toggle
- **Data export options**: Download participant sheet, audit log, all event sheets

---

## 4. Flask Routes & API Endpoints

### Authentication (if required)
- `GET /` – Landing page
- `POST /register` – Create account
- `POST /login` – Authenticate
- `POST /logout` – Destroy session

### Setup & Configuration
- `GET /setup` – Setup wizard landing
- `POST /upload_spreadsheet` – Accept file, parse, return preview
- `GET /schema_detection` – Return detected columns and metadata
- `POST /save_schema_config` – Save column selections and event config
- `POST /generate_qr_codes` – Trigger bulk QR generation

### Dashboard & Main
- `GET /dashboard` – Main dashboard page
- `GET /api/system_stats` – Return JSON: total participants, events, check-ins, etc.

### Check-In
- `GET /check_in` – Check-in page with event/point selectors
- `POST /api/check_in` – Receive QR payload or participant ID, execute check-in logic, return JSON result
- `POST /api/scan_qr_image` – Upload QR image, decode, return payload
- `GET /api/event/<event_name>/stats` – Real-time check-in stats for event

### Event Management
- `GET /events` – Event management page
- `POST /api/events` – Create new event
- `DELETE /api/events/<event_name>` – Delete event
- `GET /api/events/<event_name>/sheet` – Return check-in sheet for event (paginated)
- `POST /api/events/<event_name>/export` – Export event sheet to XLSX/CSV

### Manual Search
- `GET /search` – Search page
- `GET /api/search` – Query parameter: `q`, return matching participants (JSON array)

### Audit & Reporting
- `GET /audit_log` – Audit log viewer page
- `GET /api/audit_log` – Return filtered audit log entries (JSON, with pagination)
- `POST /api/audit_log/export` – Export audit log to CSV/XLSX
- `GET /reports` – Reports & statistics page
- `GET /api/reports/summary` – Return JSON: event breakdown, recent activity

### Settings & Configuration
- `GET /settings` – Settings page
- `GET /api/config` – Return current configuration (JSON)
- `POST /api/config` – Update configuration
- `POST /api/reimport_spreadsheet` – Re-upload and re-map columns

### Data Export
- `GET /api/export/participants` – Download current participant sheet (XLSX/CSV)
- `GET /api/export/all_events` – Download all event check-in sheets (ZIP of XLSX files)
- `GET /api/export/audit_log` – Download audit log (XLSX/CSV)

---

## 5. Data Storage & Session Management

### Session Storage (in-memory, Flask session)
- Current participant data (list of dicts)
- Configuration object
- Event registry and check-in sheets (dict of event → list of check-in records)
- Audit log (append-only list)
- User info (if auth enabled)

### Persistent Files (local disk, user-managed export)
- Uploaded spreadsheet (original XLSX/CSV file in `/uploads/`)
- Generated QR images (stored in `/static/qr_codes/`)
- Configuration backup (`config.json` in session folder or root)
- Optional: Audit log snapshot (JSON or CSV in `/exports/`)

### File Structure
```
/app
  app.py                          # Flask app entry point
  config.py                       # Configuration constants
  spreadsheet_handler.py          # Import/export module
  schema_manager.py               # Column detection & config
  qr_manager.py                   # QR generation & decoding
  event_manager.py                # Event & check-in logic
  audit_logger.py                 # Audit trail
  reports_manager.py              # Statistics & reporting
  utils.py                        # Helper functions (validation, formatting)

/templates
  index.html                      # Landing page
  login.html, register.html       # Auth (if needed)
  setup_wizard.html               # Setup workflow
  dashboard.html                  # Main dashboard
  check_in.html                   # Check-in interface
  event_management.html           # Event CRUD
  search_participants.html        # Manual search
  audit_log.html                  # Audit log viewer
  reports.html                    # Reports & stats
  settings.html                   # Configuration
  _components.html                # Reusable UI components (table, modal, form)

/static
  css/
    main.css                      # Global styles
    dashboard.css                 # Dashboard-specific
    check_in.css                  # Check-in UI
    reports.css                   # Reports page
  js/
    main.js                       # Global scripts
    webcam.js                     # QR scanner (jsQR or similar)
    dashboard.js                  # Dashboard interactivity
    check_in.js                   # Check-in form logic
  qr_codes/                       # Generated QR images (PNG/SVG)

/uploads                          # User-uploaded spreadsheets
/exports                          # Exported data files

requirements.txt                  # Python dependencies
.env                              # Environment variables (local)
.gitignore
README.md                         # Installation & usage docs
```

---

## 6. Key Dependencies

### Backend
- **Flask** – Web framework
- **openpyxl** or **pandas** – XLSX/CSV read/write
- **qrcode** – QR code generation
- **pyzbar** or **opencv** – QR code decoding (optional if using image upload)
- **python-dotenv** – Environment variable management
- **APScheduler** – Background task scheduling (for auto-exports, if needed)
- **requests** – HTTP calls (Google Sheets API, optional)

### Frontend
- **Bootstrap** or **Tailwind** – CSS framework
- **jsQR** or **html5-qrcode** – Client-side QR scanner (webcam)
- **Chart.js** or **Plotly** – Dashboard visualizations
- **jQuery** or **htmx** – AJAX/interactivity (optional)

### Optional/Advanced
- **Google Sheets API** – If supporting live Google Sheets sync
- **SQLAlchemy** – ORM for persistent database (if not session-only)
- **pytest** – Unit testing
- **Gunicorn** – Production WSGI server

---

## 7. Workflow Walkthrough (Complete End-to-End)

### Scenario: Event Day Check-In

**Setup Phase (Admin, before event day)**
1. Admin logs in
2. Clicks "Upload Spreadsheet" → uploads `attendees.xlsx` (columns: ID, Name, Email, Phone)
3. System detects columns; admin confirms: Primary ID = "ID", QR Payload = ["ID", "Email"], Token column = "CheckIn_Token" (auto-created)
4. Admin clicks "Generate QR Codes" → system creates QR for each row, stores images in `/static/qr_codes/`, updates sheet column with URLs
5. Admin creates event "Annual_Gala" with check-in points: "Gate", "Registration", "VIP_Lounge"
6. Admin saves configuration
7. System confirms: "Setup complete. 150 participants, 150 QR codes generated. Ready for event."

**Event Day Phase (Check-in staff)**
1. Staff logs in, navigates to "Check-In"
2. Selects Event: "Annual_Gala"
3. Selects Check-In Point: "Gate"
4. Opens webcam (browser prompts for permission)
5. First participant scans QR at gate
   - System decodes: payload = "P001|alice@example.com|ABC123"
   - Looks up participant "P001" → found
   - Extracts token "ABC123", compares to stored token → match
   - Check status column for "Annual_Gala" → "pending"
   - ✓ Check-in succeeds
   - Updates status to "checked_in", logs timestamp, creates check-in record
   - UI shows: "✓ Checked in: Alice Smith, 14:30:45"
   - Counter updates: "143 / 150 checked in"
6. Second participant scans QR
   - Participant already checked in at Gate (duplicate)
   - UI shows: "⚠ Duplicate check-in detected. Override? [Yes / No]"
   - Staff clicks "Yes" (allowed per config)
   - System logs: "DUPLICATE_OVERRIDE", updates check-in sheet with second timestamp
   - UI confirms: "✓ Override accepted. Participant marked checked in again."

**Admin/Reporting Phase (During/After event)**
1. Admin navigates to "Reports"
   - Sees: "145 / 150 checked in, 5 pending, 3 duplicate overrides"
   - Event breakdown table shows all events + stats
2. Clicks "View Audit Log"
   - Filters by action type "CHECK_IN", date range (event day)
   - Sees all 150+ check-in records with timestamps, staff names, outcomes
3. Clicks "Export Event Sheet"
   - Downloads XLSX with all check-in records for "Annual_Gala"
4. Clicks "Export Audit Log"
   - Downloads full audit trail (CSV or XLSX)

---

## 8. Validation & Error Handling

### Input Validation
- **Spreadsheet**: Verify XLSX/CSV format, non-empty headers, data rows present
- **Column selection**: Confirm primary ID is unique, all selected columns exist
- **QR payload**: Ensure selected columns not empty for payload assembly
- **Event name**: Must be unique, non-empty
- **Check-in input**: QR payload must not be empty; manual ID must match primary ID column

### Business Rules
- **Duplicate check-in**: Allowed only if `allow_duplicate_override = true` in config
- **Token mismatch**: Allowed only if `allow_token_mismatch = true` in config (default: require match)
- **Participant not found**: Always block; suggest manual search
- **Event/point inactive**: Warn and block check-in

### Error Messages (User-Facing)
- "Spreadsheet format not supported. Use XLSX or CSV."
- "Participant not found. Please verify the QR code or search manually."
- "Token mismatch. Are you sure this is the right person?"
- "This participant was already checked in. Override?"
- "System error: Could not generate QR code. Please try again."

---

## 9. Testing & Sample Data

### Unit Tests (pytest)
- `test_schema_manager.py` – Column detection, uniqueness check
- `test_qr_manager.py` – QR encoding/decoding, payload assembly
- `test_event_manager.py` – Check-in logic, status updates, duplicates
- `test_audit_logger.py` – Log append, filtering, export
- `test_spreadsheet_handler.py` – Import/export, data integrity

### Integration Tests
- **Full workflow**: Import spreadsheet → configure schema → generate QR → create event → check-in 5 participants → export event sheet → verify data integrity

### Sample Data Files
- `sample_participants.xlsx` – 50 participants with realistic data (names, emails, phone numbers)
- `sample_config.json` – Example configuration for schema/events
- `sample_audit_log.csv` – Example audit trail output

### Test Scenarios
1. **Happy path**: Import, setup, generate QR, check-in 5 participants, export
2. **Duplicate handling**: Check-in same participant twice (with override)
3. **Token mismatch**: Scan valid QR but tampered token (with override)
4. **Participant not found**: Scan QR for non-existent participant
5. **Schema change**: Re-import spreadsheet with different columns
6. **Large dataset**: Import 500+ participants, generate QR codes, verify performance

---

## 10. Implementation Checklist

### Phase 1: Core Data & Setup
- [ ] Implement `spreadsheet_handler.py` – import/export logic
- [ ] Implement `schema_manager.py` – column detection and config persistence
- [ ] Create `setup_wizard.html` – multi-step form
- [ ] Create `GET /setup`, `POST /upload_spreadsheet`, `POST /save_schema_config` routes
- [ ] Test import/export with sample XLSX file

### Phase 2: QR Management
- [ ] Implement `qr_manager.py` – generation and decoding
- [ ] Add QR column to spreadsheet after setup
- [ ] Create `POST /generate_qr_codes` route
- [ ] Test QR generation and payload encoding/decoding

### Phase 3: Event Management
- [ ] Implement `event_manager.py` – event CRUD and check-in logic
- [ ] Create `event_management.html` UI
- [ ] Create event routes: `POST /api/events`, `DELETE /api/events/<event_name>`
- [ ] Test event creation and deletion

### Phase 4: Check-In Workflow
- [ ] Create `check_in.html` with webcam/upload/manual input interfaces
- [ ] Implement `POST /api/check_in` – orchestrate check-in validation and logging
- [ ] Integrate `jsQR` or similar for client-side QR scanning
- [ ] Test check-in with valid QR, duplicates, token mismatch, not found

### Phase 5: Audit & Reporting
- [ ] Implement `audit_logger.py` – append-only audit trail
- [ ] Implement `reports_manager.py` – statistics calculation
- [ ] Create `audit_log.html` and `reports.html` UIs
- [ ] Create routes: `GET /api/audit_log`, `POST /api/audit_log/export`, `GET /api/reports/summary`
- [ ] Test filtering, sorting, export of audit log and reports

### Phase 6: Data Export & Settings
- [ ] Implement export routes: `GET /api/export/participants`, `/export/all_events`, `/export/audit_log`
- [ ] Create `settings.html` UI
- [ ] Test XLSX/CSV export with real data

### Phase 7: UI Polish & Integration
- [ ] Design responsive layout with Bootstrap/Tailwind
- [ ] Create reusable components (modal, table, form)
- [ ] Integrate all pages into main dashboard
- [ ] Test navigation, responsive design, color-coded feedback
- [ ] Add pagination, sorting, filtering to all tables

### Phase 8: Testing & Documentation
- [ ] Write unit tests for all modules
- [ ] Run integration test (end-to-end workflow)
- [ ] Document setup, configuration, and usage in README
- [ ] Create sample data files for testing
- [ ] Test with large dataset (500+ participants)

### Phase 9: Deployment & Hardening
- [ ] Set up `.env` file for secrets (API keys, email, etc.)
- [ ] Enable HTTPS, CORS, and CSRF protection
- [ ] Implement basic authentication or SSO
- [ ] Add rate limiting for API endpoints
- [ ] Deploy to Gunicorn/production server
- [ ] Document deployment and scaling considerations

---

## 11. Environment & Configuration

### Environment Variables (`.env`)
```
FLASK_ENV=development
FLASK_SECRET_KEY=your-secret-key-here
UPLOAD_DIR=./uploads
QR_CODE_DIR=./static/qr_codes
EXPORT_DIR=./exports
GOOGLE_SHEETS_API_KEY=your-api-key-here
ALLOWED_CHECK_IN_OVERRIDE=true
REQUIRE_TOKEN_MATCH=true
TOKEN_EXPIRY_HOURS=24
```

### Configuration File Example (`config.json`)
```json
{
  "primary_id_column": "Participant_ID",
  "qr_payload_template": ["Participant_ID", "Email"],
  "token_column": "CheckIn_Token",
  "qr_image_column": "QR_Code_URL",
  "events": ["Annual_Gala", "Corporate_Summit"],
  "event_status_columns": {
    "Annual_Gala": "Gala_Status",
    "Corporate_Summit": "Summit_Status"
  },
  "check_in_points": ["Gate", "Registration", "VIP_Lounge"],
  "token_expiry_hours": 24,
  "allow_duplicate_override": true,
  "require_token_match": true,
  "qr_encoding": "UTF-8",
  "audit_log_retention_days": 90
}
```

---

## 12. Installation & Quick Start

### Prerequisites
- Python 3.8+
- pip or conda

### Installation
```bash
# Clone or initialize project
git init events_checkin_system
cd events_checkin_system

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create data directories
mkdir -p uploads static/qr_codes exports

# Copy .env.example to .env and configure
cp .env.example .env
```

### Running the Application
```bash
# Development server
flask run

# Or with Gunicorn (production)
gunicorn app:app
```

Visit `http://localhost:5000` and start setup wizard.

---

## 13. Success Criteria & Acceptance Tests

### Functional
- [ ] Import XLSX/CSV spreadsheet with 50+ participants
- [ ] Auto-detect columns; user can select primary ID, QR fields
- [ ] Generate 50+ QR codes without errors
- [ ] Create event, select check-in points
- [ ] Scan valid QR → participant checked in successfully
- [ ] Duplicate QR scan → warning, override allowed
- [ ] Token mismatch → warning, override allowed
- [ ] Manual search for participant by name/ID
- [ ] Participant not found → clear error message
- [ ] Export event sheet as XLSX with all check-in records
- [ ] Audit log captures all actions with timestamps and context
- [ ] Dashboard shows accurate real-time statistics
- [ ] Generate and export reports (event breakdown, error summary)

### Non-Functional
- [ ] UI responsive on mobile, tablet, desktop
- [ ] Check-in response time < 500ms
- [ ] QR code generation for 500+ participants < 10s
- [ ] No data loss between sessions (config persisted or export available)
- [ ] Error handling graceful; no unhandled exceptions

---

## 14. Future Enhancements (Out of Scope, Suggested)
- [ ] Real-time dashboard with live WebSocket updates
- [ ] Role-based access control (Admin, Operator, Viewer)
- [ ] Multi-event check-in point capacity management
- [ ] Email notifications (check-in confirmed, no-show reminder)
- [ ] Integration with RFID or NFC cards (in addition to QR)
- [ ] Machine learning for no-show prediction
- [ ] Mobile app for field staff (Flutter, React Native)
- [ ] API for third-party integrations (Eventbrite, Salesforce)
- [ ] Barcode scanning in addition to QR
- [ ] Multi-language support
- [ ] Advanced analytics (heatmaps, participant flow)

---

## Summary

This system transforms static attendance tracking into a dynamic, auditable, and exportable event check-in platform. By combining QR code scanning with flexible spreadsheet integration, multi-event isolation, and comprehensive audit trails, it provides event organizers with real-time visibility and detailed reporting. The modular architecture supports incremental feature addition and easy customization for various event types and organizational needs.
