Defines the strict structure for panels and tabs.

Includes:

- md-tabs container template
- md-tab structure
- md-tab-panel structure
- Pairing rules
- Insertion rules for patch mode
- Examples

1. Panel Container Template
   arduino
   Copy code
   agent.area.panel = {
   "comp": "md-tabs",
   "attributes": {
   "id": "widget-tabs",
   "class": "widget-pane-tabs"
   },
   "children": []
   }
1. md-tab Template
   json
   Copy code
   {
   "comp": "md-tab",
   "attributes": { "slot": "tab", "class": "widget-pane-tab" },
   "children": \[
   { "comp": "span", "textContent": "Tab Label" }
   \]
   }
   Allowed variants:

Label + icon

Label only

Forbidden:

Any other child tags

3. md-tab-panel Template
   arduino
   Copy code
   {
   "comp": "md-tab-panel",
   "attributes": {
   "slot": "panel",
   "class": "widget-pane"
   },
   "children": \[
   ...widgets...
   \]
   }
1. Pairing Rules (STRICT)
   Must always be: tab → panel

Never put a panel before a tab

Never create an unpaired tab

Never create an unpaired panel

If tab has visibility, the panel must copy it:

json
Copy code
"visibility": "SOME_EXPRESSION"
5\. Atomic Insertion (Patch Mode)
When adding a tab/panel via targeted edits:

Insert md-tab

Insert md-tab-panel

Ensure order is preserved

Validate pairing

Example atomic block:

yaml
Copy code
\[
{ insert_at: "agent.area.panel.children", mode: "append", fragment: <md-tab> },
{ insert_at: "agent.area.panel.children", mode: "append", fragment: <md-tab-panel> }
\]
6\. Common Panel Patterns
Journey Tab
Tab: “Customer Journey”

Panel: customer-journey-widget (with wrapper)

Real-time Transcript Tab
Tab: “RT Transcript”

Panel identified by slot

Custom Iframe Tab
Must use wrapper
