# 🧠 Agent Layout Generator — RAG v1 (Webex Contact Center)

## Purpose

Generate or update a **Webex Contact Center Agent Desktop layout JSON** that conforms to Webex’s custom desktop model (areas, advancedHeader, panel tabs, navigation pages) and is ready to upload via Control Hub. The generator must support two modes:

1. **Simple Brief → Full Layout** (title/logo + a few feature choices)
1. **Targeted Edits** (apply user-supplied JSON fragments at specific layout locations)

> Notes:
>
> - Layouts are JSON-based and assigned at the **team** level. Custom layouts override the global layout. ([Webex Help Center][1])
> - Typical structures include: `agent.area.advancedHeader` widgets, `agent.area.panel` (tabs + tab-panels), `agent.area.navigation` (pages with widget areas and layout), plus optional `homepage`. Your attached layout uses this exact pattern (e.g., `md-tabs`, `md-tab`, `md-tab-panel`, `customer-journey-widget`, `agentx-wc-iframe`, custom scripts, `wrapper` blocks with `maximizeAreaName`, `visibility` flags).

______________________________________________________________________

## Expected Outputs

When run, produce:

1. **Final Agent Layout JSON** (fully merged, formatted; includes only the “agent” section unless otherwise requested).
1. **(Optional) Patch Summary** — human-readable list of what changed (added/updated/removed).
1. **Validation Checklist** — quick checks aligned with Webex guidance (see below).

______________________________________________________________________

## Input Modes & Parameters

### Mode A — Simple Brief (generate full JSON)

- **app_title** (string) — e.g., “Webex Financial Services”
- **logo_url** (string) — company logo URL (HTTPS)
- **header_widgets** (list of short names) — e.g., `["agentx-webex","ai-assistant","agentx-outdial"]`
- **panel_tabs** (list) — e.g., add “IVR Transcript”, “Customer Journey”, “Real-Time Transcript”
- **nav_pages** (list) — label + widget definition(s), e.g., “Knowledge” with an iframe widget
- **dark_mode_bound** (boolean) — if true, bind `isDarkMode`/`darkMode` to `$STORE.app.darkMode`
- **datacenter_bound** (boolean) — if true, bind widget props to `$STORE.app.datacenter` / `$STORE.auth.accessToken` / `$STORE.agent.orgId` as needed
- **region_icons** (optional) — momentum or custom icon URLs for nav items

### Mode B — Targeted Edits (apply fragments)

- **base_layout** — either the default scaffold or a provided base JSON

- **edits** — a list of **operations**:

  - `insert_at`: JSON path (dot/bracket syntax)

  - `mode`: `"append" | "replace" | "upsert"`

  - `fragment`: JSON to insert

  - Example:

    ```json
    {
      "insert_at": "agent.area.advancedHeader",
      "mode": "append",
      "fragment": { "comp": "ai-assistant" }
    }
    ```

- Paths must target **known anchors**:

  - `agent.area.advancedHeader` (header widgets array)
  - `agent.area.panel.children[]` (pairs of `md-tab` + `md-tab-panel`)
  - `agent.area.navigation[]` (each with a `nav` and a `page`)
  - `agent.area.navigation[i].page.widgets` and `...page.layout` (widget ids and grid)
  - `agent.area.panel` or `agent.area.headless` when needed
    These reflect your working layout’s schema and conventions.

______________________________________________________________________

## Authoring Rules (Generator must enforce)

1. **Keep schema idioms consistent**

   - **Header** widgets go in `agent.area.advancedHeader` as simple objects `{ "comp": "..." }` (+ optional `script`, `properties`, `attributes`).
   - **Panel** uses `md-tabs` with alternating `md-tab` and `md-tab-panel` children; if a tab has `visibility`, the paired panel usually mirrors it.
   - **Navigation** entries each define a `nav` (label, icon/iconType, navigateTo, align) and a `page` (id, widgets, layout).
   - For pages, widgets live under `page.widgets` keyed by **ids**; layout references those ids in a grid of `areas/size`.
   - When adding a new widget, include **script/attributes/properties** as appropriate and, when needed, a `wrapper` with `title` and `maximizeAreaName`.
     These patterns match your current JSON.

1. **Safe bindings to desktop store**

   - Bind dark mode, agent/org identifiers, tokens, and interaction context via `$STORE` (e.g., `$STORE.app.darkMode`, `$STORE.auth.accessToken`, `$STORE.agentContact.taskSelected`).
   - Use HTTPS for `script` and `iframe src` URLs.

1. **Tabs come in pairs**

   - For every `md-tab` (slot `"tab"`) add a matching `md-tab-panel` (slot `"panel"`).
   - If the `md-tab` includes `"visibility": "XYZ"`, mirror it on the panel.

1. **Navigation page grid is consistent**

   - Every widget id referenced in `layout.areas` must exist in `page.widgets`.
   - `size.cols/rows` length must match the grid.

1. **Icons & images**

   - Use valid Momentum icons (e.g., `"iconType": "momentum", "icon": "calendar-week"`) or HTTPS image URLs for `"iconType": "other"`.

1. **Validation Checklist (output)**

   - JSON is valid and minified/pretty per request.
   - No dangling widget ids (every layout cell references a defined widget).
   - All `script` URLs resolve to HTTPS and are externally reachable (when applicable).
   - `$STORE.*` references are plausible and consistent (tokens/orgId/darkMode).
   - Tab/panel pairing is correct; `visibility` mirrored.
   - Navigation page: `nav.navigateTo` matches `page.id`.
     Aligned with Webex guidance on custom layouts and team assignment. ([Webex Help Center][1])

______________________________________________________________________

## Built-in Widgets Catalog (short names → objects)

The generator should translate short names into full objects. Examples (derived from your current layout):

- `agentx-webex` → `{ "comp": "agentx-webex" }`
- `ai-assistant` → `{ "comp": "ai-assistant" }`
- `agentx-outdial` → `{ "comp": "agentx-outdial" }`
- `agentx-notification` → `{ "comp": "agentx-notification" }`
- `agentx-state-selector` → `{ "comp": "agentx-state-selector" }`
- `customer-journey-widget` (requires `script`, props/attrs; often needs `$STORE.auth.accessToken`, orgId/datacenter)
- `agentx-wc-iframe` (wrapper-friendly; set `attributes.src`)
- `md-tabs`, `md-tab`, `md-tab-panel`, `slot` (tabs/panels framework)

> The generator may also accept **custom widget descriptors** with `script`, `attributes`, `properties`, and optional `wrapper`.

______________________________________________________________________

## Output Format

- Return a single **JSON** object with top-level `agent` (you can also support `supervisor` if requested).
- Do not include comments.
- Place any **new strings** or **URLs** exactly where requested.

______________________________________________________________________

## Examples

### A) Simple Brief → Full Layout (minimal)

**Input (brief):**

- app_title: **Webex Financial Services**

- logo_url: **https://…/brand.png**

- header_widgets: `["agentx-webex","ai-assistant","agentx-outdial"]`

- panel_tabs: add **“Customer Journey”** (with `customer-journey-widget`) and **“RT Transcript”** (slot names provided)

- nav_pages:

  - **Customer Journey** page → single `customer-journey-widget` (bind token/orgId/datacenter)
  - **Knowledge** page → single `agentx-wc-iframe` to a KB URL

**Result (generator produces)**:

- `agent.version`, `agent.appTitle`, `agent.logo`, `agent.area.advancedHeader` with the three header widgets

- `agent.area.panel` with md-tabs, 2 tabs (and matching panels):

  - Tab “Customer Journey” → panel with `customer-journey-widget` (script + props)
  - Tab “RT Transcript” → panel with slot `RT_TRANSCRIPT`

- `agent.area.navigation` with 2 pages (“Customer Journey” and “Knowledge”), each with `page.widgets` and `page.layout`
  (Structure mirrors your current working JSON.)

### B) Targeted Edit — Add a new header widget

```json
{
  "insert_at": "agent.area.advancedHeader",
  "mode": "append",
  "fragment": { "comp": "ai-assistant" }
}
```

### C) Targeted Edit — Add a new navigation page with an iframe

```json
{
  "insert_at": "agent.area.navigation",
  "mode": "append",
  "fragment": {
    "nav": {
      "label": "Knowledge",
      "icon": "book",
      "iconType": "momentum",
      "navigateTo": "kb",
      "align": "top"
    },
    "page": {
      "id": "kb",
      "widgets": {
        "right": {
          "comp": "agentx-wc-iframe",
          "attributes": { "src": "https://help.webex.com/en-us/" },
          "wrapper": { "title": "Knowledge Base", "maximizeAreaName": "app-maximize-area" }
        }
      },
      "layout": {
        "areas": [["right"]],
        "size": { "cols": [1], "rows": [1] }
      }
    }
  }
}
```

### D) Targeted Edit — Add a Customer Journey tab/panel pair to the panel

```json
[
  {
    "insert_at": "agent.area.panel.children",
    "mode": "append",
    "fragment": {
      "comp": "md-tab",
      "attributes": { "slot": "tab", "class": "widget-pane-tab" },
      "children": [{ "comp": "span", "textContent": "Customer Journey" }]
    }
  },
  {
    "insert_at": "agent.area.panel.children",
    "mode": "append",
    "fragment": {
      "comp": "md-tab-panel",
      "attributes": { "slot": "panel", "class": "widget-pane" },
      "children": [
        {
          "comp": "customer-journey-widget",
          "script": "https://journey-widget.webex.com",
          "attributes": {
            "logs-on": "true",
            "project-id": "6516e547907a2248f30eaff4",
            "template-id": "journey-default-templateNoEvents",
            "read-only-aliases": "true",
            "live-stream": "true",
            "condensed-view": "true"
          },
          "properties": {
            "interactionData": "$STORE.agentContact.taskSelected",
            "bearerToken": "$STORE.auth.accessToken",
            "organizationId": "$STORE.agent.orgId",
            "dataCenter": "$STORE.app.datacenter"
          },
          "wrapper": { "title": "Customer Journey Widget", "maximizeAreaName": "app-maximize-area" }
        }
      ]
    }
  }
]
```

(These fragments are consistent with your existing layout’s patterns, including `wrapper` and `$STORE` bindings.)

______________________________________________________________________

## Validation Checklist (the generator must output this list, checked)

- [ ] JSON valid; top-level `agent` present
- [ ] Every `md-tab` has a paired `md-tab-panel` (order preserved)
- [ ] Any `visibility` key is mirrored between tab and panel
- [ ] For each navigation entry, `nav.navigateTo` == `page.id`
- [ ] All `page.layout.areas` ids exist under `page.widgets`
- [ ] All `script`/iframe URLs are HTTPS
- [ ] `$STORE` references are plausible (darkMode, accessToken, orgId, taskSelected)
- [ ] Icons are valid (`iconType: "momentum"` with known name or `"other"` with HTTPS URL)
- [ ] (If requested) layout targets a team as a custom layout in Control Hub (deploy workflow). ([Webex Help Center][2])

______________________________________________________________________

# ⚙️ Execution Templates

## Template A — Simple Brief → Full Layout

```
You have attached a RAG that defines how to generate Webex CC Agent Desktop layouts (JSON).

Mode: SIMPLE BRIEF → FULL LAYOUT
Please generate the **agent** layout JSON only.

Brief:
- app_title: [e.g., "Webex Financial Services"]
- logo_url: [HTTPS logo URL]
- header_widgets: ["agentx-webex","ai-assistant","agentx-outdial"]
- panel_tabs: ["Customer Journey","RT Transcript"]   # Add as paired md-tab/md-tab-panel
- nav_pages:
  - { label: "Customer Journey", type: "journey", id: "JDS", area: "right" }
  - { label: "Knowledge", type: "iframe", id: "kb", url: "https://help.webex.com/en-us/" }

Constraints:
- Bind dark mode and org/token via $STORE when applicable.
- Use HTTPS scripts.
- Follow tabs/panels pairing rules; mirror any visibility.
- Produce: (1) final JSON, (2) short patch summary, (3) validation checklist.
```

## Template B — Targeted Edits (Fragments + Paths)

```
You have attached a RAG that defines how to UPDATE a Webex CC Agent Desktop layout (JSON).

Mode: TARGETED EDITS
Base: [paste base layout JSON here]  # or say: "use the attached base"

Edits (apply in order):
1) { "insert_at": "agent.area.advancedHeader", "mode": "append",
     "fragment": { "comp": "ai-assistant" } }

2) { "insert_at": "agent.area.navigation", "mode": "append",
     "fragment": { ...navigation page object... } }

3) { "insert_at": "agent.area.panel.children", "mode": "append",
     "fragment": { ...md-tab... } }
   { "insert_at": "agent.area.panel.children", "mode": "append",
     "fragment": { ...md-tab-panel with widget(s)... } }

Constraints:
- Do not break pairing rules for tabs.
- Ensure every layout area references a defined widget id.
- Use HTTPS for all scripts and iframes.
- Output final merged JSON + validation checklist.
```

______________________________________________________________________

## Bonus: One-liner Quick Prompt

```
Use the attached RAG and my base layout. Append an "ai-assistant" header widget, add a "Knowledge" nav page with an iframe to https://help.webex.com/en-us/ (id "kb", single area "right"), and add a "Customer Journey" panel tab/panel with the journey widget and $STORE bindings. Return only final agent JSON + validation checklist.
```

______________________________________________________________________
