# Prompt: Rebuild the SLA Escalation Setter Web Application

You are a senior frontend engineer and UI/UX designer. Your task is to build a single-page web application called **SLA Escalation Setter** from scratch. This tool helps hotel operations teams convert service spreadsheets into standardized, SLA-driven escalation configurations (JSON) used by task engines.

---

## 1. Project Core Concept & Business Logic

The tool automates the process of mapping hotel services (e.g., "Room Cleaning", "AC Issue") to progressive SLA (Service Level Agreement) breaches. 

### progressive Escalation Philosophy
* **Wait Until Breach:** Escalations must occur **ONLY AFTER** the SLA has been breached.
* **Ceiling Calculation:** Escalation times are calculated from the base SLA using ceiling math: `Math.ceil(SLA * Multiplier)`.
* **5 Progressive Levels:** Each service group has exactly 5 levels of escalation triggered sequentially:
  1. **Primary (Supervisor):** Standard multiplier `1.25` (+25% SLA time).
  2. **Secondary (Manager / HOD):** Standard multiplier `1.50` (+50% SLA time).
  3. **Tertiary (General Manager):** Standard multiplier `2.00` (+100% SLA time).
  4. **Quaternary (Cluster Manager / CRO):** Standard multiplier `2.50` (+150% SLA time). Routes notifications to the **CRO User ID**.
  5. **Quinary (Executive CRO):** Standard multiplier `3.00` (+200% SLA time). Appends the word `"CRO"` to the message and routes notifications to the **New CRO User ID**.

---

## 2. Technical Stack

Build this as a single-page HTML file loading resources via CDN. It must work completely client-side.
* **Core:** HTML5, React 18, Babel Standalone (for transpiling JSX in the browser).
* **Styling:** Tailwind CSS (via CDN) with vanilla CSS overrides.
* **Icons:** Lucide Icons (loaded dynamically).
* **Excel Parsing:** SheetJS (`xlsx.full.min.js`).
* **Monaco Editor:** Monaco Editor (via AMD loader/RequireJS) for syntax highlighting and formatted JSON preview.

---

## 3. UI/UX Design System (Aesthetics)

Create a state-of-the-art, premium, dark-themed **glassmorphism** interface.
* **Color Palette:** Curated dark theme (Background: Slate/Zinc 950 `#030712`, Panels: Slate 900/80 bg with glass opacity, Borders: Slate 800/70, Highlights: Teal 400 `#2dd4bf`, Indigo 400, Rose 400 for errors, Emerald 400 for success).
* **Typography:** Modern clean sans-serif (`Inter`, `Outfit` from Google Fonts).
* **Layout Structure:**
  * **Header:** Title, tagline, quick actions ("Demo Dataset" button, "Upload Excel Sheet" file selector).
  * **System Configuration Panel:** Locked/unlocked toggle button, inline text fields for Company ID, Site ID, CRO User ID, New CRO User ID (5th), and FNB Prod Primary User ID.
  * **Main Grid (Left Panel - 1 Column):**
    * Drag-and-drop zone for Excel spreadsheets.
    * Slider Adjustments for the five progressive multipliers (+25%, +50%, +100%, +150%, +200%).
    * "Generate Config" button.
  * **Main Grid (Right Panel - 3 Columns):**
    * Tab Navigation:
      1. **SLA Matrix Timeline:** Visualizes progressive escalation timings for base SLA bands (5, 10, 15, 20, 25, 30, 45, 60, 90, 120 mins).
      2. **Parsed Spreadsheet Services:** Shows a searchable list of parsed services.
      3. **Workspace:** Houses the Monaco Editor showing output JSON and the **Validation Diagnostics Panel** underneath.
      4. **Library:** A panel to load, edit, save, or delete configurations stored in browser `localStorage`.

---

## 4. Key Functional Requirements

### 1. Excel Parsing
* Detect columns matching `Service(s)` (case-insensitive), `Department`/`Dept`, and `SLA` (mins).
* Normalize strings: strip invisible unicode characters (`[\u200b-\u200d\uFEFF\u2060\u00a0]`), remove extra whitespace, convert department names to uppercase with snake_case (`HOUSEKEEPING`, `ENGINEERING`, `FNB_PRODUCTION`).
* Filter out invalid rows (missing SLA or empty names).

### 2. Service Grouping
* Group parsed rows by the unique pair: `Department` + `SLA` (e.g., all `ENGINEERING` services with a `20`-minute SLA belong to one group).
* This ensures that only one set of 5 escalations is generated per department SLA band, packing the services list inside a single array.

### 3. Role & Target Position Mapping
* Map role names dynamically based on department:
  * For standard departments (e.g. `HOUSEKEEPING`): Primary -> `HOUSEKEEPING_SUPERVISOR`, Secondary -> `HOUSEKEEPING_MANAGER`, Tertiary -> `GENERAL_MANAGER`.
  * For `FNB_PRODUCTION`: Primary goes to a **USER** (meaning `target: "USER"` and routes to the **FNB Prod Primary User ID**). Secondary goes to `EXECUTIVE_CHEF`.
  * **Quaternary (Level 4):** Standard target is always `target: "USER"` with `to: [CRO User ID]`. Action is `"notification,EMAIL"`.
  * **Quinary (Level 5):** Standard target is always `target: "USER"` with `to: [New CRO User ID]`. Action is `"notification,EMAIL"`. Message has the word `"CRO"` appended at the end (e.g. `SLA 20 MIN - ENGINEERING CRO`).

### 4. Deterministic ID Generator
Generate 24-character hexadecimal ObjectIds deterministically from the escalation group to avoid duplicates on re-runs:
```javascript
const generateObjectId = (dept, sla, type) => {
  const rawStr = `${dept}_${sla}_${type}`;
  let hash = 0;
  for (let i = 0; i < rawStr.length; i++) {
    hash = rawStr.charCodeAt(i) + ((hash << 5) - hash);
  }
  let hex = '';
  for (let i = 0; i < 12; i++) {
    const val = (hash >> (i * 2)) & 0xFF;
    hex += val.toString(16).padStart(2, '0');
  }
  return hex.padEnd(24, '0').slice(0, 24);
};
```

### 5. Validation Engine & Checklist
Perform immediate schema validation on generated JSON. Show a green **PASSED** or red **FAILED** banner with:
* **Root JSON Structure:** Verifies root schema is an object with an `escalations` array.
* **Required Fields:** Verifies every escalation object contains `id`, `message`, `identifier`, `interval`, `action`, `type`, `services`, `target`, and `to`.
* **Legacy Cleanliness:** Blocks deprecated legacy fields (`wo-not-accepted`, `wo-accepted-not-started`, `self_escalation`).
* **Hidden Characters:** Checks for forbidden invisible unicode/non-breaking spaces.
* **Strict SLA Message Format:**
  * Levels 1-4 must match: `/^SLA \d+ MIN - [A-Z0-9_]+$/` (e.g., `SLA 20 MIN - HOUSEKEEPING`).
  * Level 5 must match: `/^SLA \d+ MIN - [A-Z0-9_]+\sCRO$/` (e.g., `SLA 20 MIN - HOUSEKEEPING CRO`).
* **FNB Production Primary Routing:** Ensures primary Level 1 escalations targeting `USER` are routed to the FNB Prod Primary User ID.
* **Quaternary/Quinary Routing:** Verifies Level 4 and Level 5 target is `"USER"`, actions are `"notification,EMAIL"`, and route to the correct CRO User IDs.

---

## 5. JSON Schema Structures

### Input Configuration State
The configuration contains:
* `companyId` (string)
* `siteId` (string)
* `croUserId` (string)
* `newCroUserId` (string)
* `fnbProdPrimaryUserId` (string)

### Generated Output JSON
```json
{
  "escalations": [
    {
      "id": "6a307068206d696e202d2000",
      "message": "SLA 20 MIN - HOUSEKEEPING",
      "identifier": "wo-not-close",
      "target": "POSITION",
      "to": "HOUSEKEEPING_SUPERVISOR",
      "interval": "25",
      "action": "notification",
      "type": "primary_escalation",
      "services": [
        "Replenish Tissue",
        "Bath Towels Required"
      ]
    },
    {
      "id": "6a307068206d696e202d2001",
      "message": "SLA 20 MIN - HOUSEKEEPING",
      "identifier": "wo-not-close",
      "target": "POSITION",
      "to": "HOUSEKEEPING_MANAGER",
      "interval": "30",
      "action": "notification",
      "type": "secondary_escalation",
      "services": [
        "Replenish Tissue",
        "Bath Towels Required"
      ]
    },
    {
      "id": "6a307068206d696e202d2002",
      "message": "SLA 20 MIN - HOUSEKEEPING",
      "identifier": "wo-not-close",
      "target": "POSITION",
      "to": "GENERAL_MANAGER",
      "interval": "40",
      "action": "notification",
      "type": "tertiary_escalation",
      "services": [
        "Replenish Tissue",
        "Bath Towels Required"
      ]
    },
    {
      "id": "6a307068206d696e202d2003",
      "message": "SLA 20 MIN - HOUSEKEEPING",
      "identifier": "wo-not-close",
      "target": "USER",
      "to": "68e7d9c5b0db6051c6ae764c",
      "interval": "50",
      "action": "notification,EMAIL",
      "type": "quaternary_escalation",
      "services": [
        "Replenish Tissue",
        "Bath Towels Required"
      ]
    },
    {
      "id": "6a307068206d696e202d2004",
      "message": "SLA 20 MIN - HOUSEKEEPING CRO",
      "identifier": "wo-not-close",
      "target": "USER",
      "to": "68e7d9c5b0db6051c6ae764e",
      "interval": "60",
      "action": "notification,EMAIL",
      "type": "quinary_escalation",
      "services": [
        "Replenish Tissue",
        "Bath Towels Required"
      ]
    }
  ],
  "companyId": "66fa6fd6b0db6056b32c0447",
  "siteId": "6847b8d2b0db601cb66275cf",
  "notification": "",
  "sms": "",
  "sla": ""
}
```

---

## 6. Implementation Checklist & UI Steps
1. **Header Layout:** Create high-quality, modern banner matching the colors. Include Lucide icons.
2. **State & LocalStorage Sync:** Bind configuration fields to React state and sync via `useEffect` with standard fallback defaults.
3. **Multiplier Ranges:** Enable five range sliders (`input type="range"`) with step `0.05` to adjust multipliers on the fly.
4. **Excel parsing integration:** Implement XLSX parsing in the drag-and-drop area. Group services properly.
5. **Timeline matrix preview:** Provide a dynamic table mapping default SLAs to the calculated progressive times to help users visually verify calculations before compiling.
6. **Workspace Pane:**
   - Embed Monaco Editor inside an AMD-configured wrapper.
   - Bind output JSON to the editor on recalculation.
   - Display strict live diagnostics underneath the editor.
7. **Library Pane:** Enable saving the current workspace configuration to localStorage with a custom filename, viewing stored list, editing directly, deleting, or loading back into workspace.
