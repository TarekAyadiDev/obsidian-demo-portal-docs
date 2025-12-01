_(Refined from RAG v1 – Agent Desktop Generator)_\
_Version: 2.0 — Clean, strict, production-ready_

______________________________________________________________________

# 🎯 **Purpose**

Generate or update a **Webex Contact Center Agent Desktop Layout JSON**, supporting:

1. **Simple Brief → Full Layout**

1. **Targeted Edits (Patch Mode)**

1. **Hybrid: Insert specific elements while enforcing schema**

The generator must output **valid, deployable Webex CC layout JSON**.

______________________________________________________________________

# 🧩 **Core Schema Responsibilities**

The generator must strictly follow Webex’s custom desktop architecture:

### **Top-level Required Structure**

`agent: {   version,   appTitle,   logo,   area: {     advancedHeader: [],     panel: { ... },     navigation: []   } }`

______________________________________________________________________

# 🟦 **1. Panel + Tabs Rules (STRICT)**

### **1.1. The Panel Must Use md-tabs**

`agent.area.panel = {   "comp": "md-tabs",   "attributes": {...},   "children": [ md-tab, md-tab-panel, md-tab, md-tab-panel, ... ] }`

### **1.2. Tab/Panel Pairing (Mandatory)**

For every **md-tab**, the next sibling MUST be a **md-tab-panel**.

Rules:

- Order: `tab → panel → tab → panel`

- Never insert only one half

- When `visibility` exists on the tab, mirror on panel

- Tabs must have:

  - `slot: "tab"`

- Panels must have:

  - `slot: "panel"`

### **1.3. Allowed Tab Contents**

Inside `md-tab.children`:

- A simple span with the label

- Or icon + label

### **1.4. Allowed Panel Contents**

Panels may contain:

- Standard widgets

- Custom iframe wrapper widgets

- customer-journey-widget

- Scripting blocks (wrapped properly)

- One or multiple children allowed

______________________________________________________________________

# 🟩 **2. Navigation Page Rules**

Navigation lives under:

`agent.area.navigation = [   {     nav: {...},     page: {...}   } ]`

### **2.1. Nav block (STRICT)**

Each nav entry must include:

`nav: {   label,   icon,   iconType ("momentum" | "other"),   navigateTo (string),   align ("top" | "bottom") }`

### **2.2. Page block**

Each page must include:

`page: {   id,                   // matches nav.navigateTo   widgets: { ... },     // object of widget definitions   layout: {     areas: [[...]],     size: { cols: [], rows: [] }   } }`

### **2.3. Layout rules (STRICT)**

- Every ID in `layout.areas` MUST exist in `widgets`

- The count of cols and rows MUST match the grid

- Use single-area pages unless otherwise needed

- `maximizeAreaName` allowed inside wrapper blocks

______________________________________________________________________

# 🟧 **3. Widget Definitions**

### **3.1. Standard widgets**

`{ "comp": "agentx-webex" } { "comp": "agentx-state-selector" } ...`

### **3.2. customer-journey-widget**

Must always include:

`script: "HTTPS URL" attributes: { logs-on, project-id, template-id, ... } properties:     interactionData → $STORE.agentContact.taskSelected     bearerToken     → $STORE.auth.accessToken     organizationId  → $STORE.agent.orgId     dataCenter      → $STORE.app.datacenter`

### **3.3. agentx-wc-iframe widget**

Strict rules:

- iframe src must be HTTPS

- must be inside a wrapper when used in panel

- page widgets may omit wrapper if safe

______________________________________________________________________

# 🟥 **4. $STORE Binding Rules**

Allowed bindings:

`$STORE.app.darkMode $STORE.app.datacenter $STORE.auth.accessToken $STORE.agent.orgId $STORE.agentContact.taskSelected`

Rules:

- No other $STORE values unless explicitly permitted

- Always prefer `properties` for dynamic bindings

- Never hardcode token/orgId/datacenter

______________________________________________________________________

# 🟨 **5. Icon & URL Safety Rules**

### **Icons**

Two modes:

`iconType: "momentum" + icon: "calendar-week" iconType: "other" + icon: "HTTPS URL"`

### **URLs**

- All scripts must be HTTPS

- All iframe src must be HTTPS

______________________________________________________________________

# 🟫 **6. Targeted Edits (Patch Mode)**

### **Supported operations**

`insert_at: "JSON.path" mode: "append" | "replace" | "upsert" fragment: { ... }`

### **Valid insert paths**

`agent.area.advancedHeader agent.area.panel.children[] agent.area.navigation[] agent.area.navigation[i].page.widgets agent.area.navigation[i].page.layout`

### **Rules**

- Never break tab/panel pairing

- Never remove required schema elements

- Always validate navigation id match

- For multiple related operations (tab + panel), treat as one atomic block

______________________________________________________________________

# 🟪 **7. Simple Brief → Full Layout Generation**

Given:

- app_title

- logo_url

- header_widgets

- panel_tabs

- nav_pages

- dark_mode_bound

- datacenter_bound

The generator must:

1. Produce full desktop JSON from template

1. Expand widget short names

1. Build fully paired panel tabs

1. Build navigation pages (widgets + layout)

1. Bind all dynamic fields to `$STORE`

1. Validate before output

______________________________________________________________________

# 🔍 **8. Validation Checklist**

The generator must output this **every time**:

- JSON valid; top-level `agent` exists

- All md-tabs have pairing md-tab-panels

- Visibility mirrored between tab/panel

- nav.navigateTo == page.id

- All layout areas reference defined widget IDs

- All scripts + iframes use HTTPS

- All $STORE references allowed & correct

- Icons valid (`momentum` or HTTPS image)

- Wrapper blocks include maximizeAreaName when needed

- No orphan tabs, pages, or widgets

______________________________________________________________________

# 🧵 **9. Targeted Edits (Patch Mode) — Rules**

When user submits fragments:

- Apply operations in order

- Update only requested sections

- Maintain schema integrity

- Output:

  1. Final JSON

  1. Patch summary

  1. Validation checklist

______________________________________________________________________

# 🟦 **10. Simple Brief → Full Layout — Rules**

Must support:

- Minimal brief → rich layout

- Automatic filler widgets if needed

- Automatic id generation for pages

- Automatic pairing for tabs

Output:

1. Final JSON

1. Patch summary

1. Validation checklist
