# 📗 Spec – Navigation Page Template

Defines the canonical structure for all navigation pages.

This spec provides:

- Standard nav/page block
- Required fields
- Icon rules
- Layout templates (1x1, 1x2, 2x2)
- Example pages for iframe & journey widget

1. Required Navigation Page Structure
   lua
   Copy code
   {
   "nav": {
   "label": "Page Name",
   "icon": "calendar-week",
   "iconType": "momentum",
   "navigateTo": "page-id",
   "align": "top"
   },
   "page": {
   "id": "page-id",
   "widgets": {
   "main": {...widget...}
   },
   "layout": {
   "areas": \[["main"]\],
   "size": {
   "cols": [1],
   "rows": [1]
   }
   }
   }
   }
   Rules
   nav.navigateTo must equal page.id

Use align: "top" (default) unless bottom nav is required

Every widget ID in layout.areas must be defined in widgets

2. Icon Rules
   Momentum Icons:
   vbnet
   Copy code
   iconType: "momentum"
   icon: "calendar-week"
   Custom image icons:
   vbnet
   Copy code
   iconType: "other"
   icon: "https://example.com/icon.png" # HTTPS required
   Forbidden:

HTTP icons

3. Layout Templates
   1×1 Page
   lua
   Copy code
   areas: \[["main"]\]
   size: { cols: [1], rows: [1] }
   1×2 Split Page
   css
   Copy code
   areas: \[
   ["left", "right"]
   \]
   size: { cols: [1,1], rows: [1] }
   2×2 Grid
   css
   Copy code
   areas: \[
   ["a","b"],
   ["c","d"]
   \]
   size: { cols: [1,1], rows: [1,1] }
1. Example — Knowledge Page (iframe)
   css
   Copy code
   {
   "nav":{
   "label":"Knowledge",
   "icon":"book",
   "iconType":"momentum",
   "navigateTo":"kb",
   "align":"top"
   },
   "page":{
   "id":"kb",
   "widgets":{
   "main":{
   "comp":"agentx-wc-iframe",
   "attributes":{"src":"https://help.webex.com"},
   "wrapper":{
   "title":"Knowledge Base",
   "maximizeAreaName":"app-maximize-area"
   }
   }
   },
   "layout":{
   "areas":\[["main"]\],
   "size":{"cols":[1],"rows":[1]}
   }
   }
   }
1. Example — Customer Journey Page
   Same widget rules from Widget Dictionary.
