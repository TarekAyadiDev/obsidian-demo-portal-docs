# 📘 Spec – Widget Dictionary

Comprehensive dictionary of all widgets supported by the Desktop Layout Generator.

This spec defines:

- Short-name → full object mapping
- Required attributes
- Required properties
- Mandatory $STORE bindings
- Wrapper rules
- Allowed variations

Use this spec when either:

1. adding new widget types
1. validating Simple Brief layouts
1. validating targeted edits

4) Standard Webex Widgets
   agentx-webex
   makefile
   Copy code
   Shortcut: "agentx-webex"
   Object:
   {
   "comp": "agentx-webex"
   }
   Usage:

- Header only
- No script, props, or wrapper required
  agentx-state-selector
  pgsql
  Copy code
  {
  "comp": "agentx-state-selector"
  }
  Usage: header
  agentx-outdial
  makefile
  Copy code
  {
  "comp": "agentx-outdial"
  }
  Usage:
- Panel or header
  agentx-notification
  makefile
  Copy code
  {
  "comp": "agentx-notification"
  }
  Usage:
- Header only

2. customer-journey-widget
   This widget must always include:

Full structure
bash
Copy code
{
"comp": "customer-journey-widget",
"script": "https://journey-widget.webex.com", # HTTPS only
"attributes": {
"logs-on": "true",
"project-id": "XXXX",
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
"wrapper": {
"title": "Customer Journey",
"maximizeAreaName": "app-maximize-area"
}
}
Rules
All attributes required

All properties required

script must be HTTPS

Requires wrapper in panel, optional on nav pages

3. agentx-wc-iframe
   Basic structure
   bash
   Copy code
   {
   "comp": "agentx-wc-iframe",
   "attributes": {
   "src": "https://example.com" # HTTPS required
   }
   }
   Wrapper (recommended for panel)
   json
   Copy code
   "wrapper": {
   "title": "Knowledge Base",
   "maximizeAreaName": "app-maximize-area"
   }
   Rules
   Must be HTTPS

On navigation pages → wrapper optional

In panel → wrapper recommended but optional

4. Script-Based Widgets (Custom)
   Structure:

bash
Copy code
{
"comp": "custom-widget",
"script": "https://.../widget.js",
"attributes": {
...
},
"properties": {
"bearerToken": "$STORE.auth.accessToken",
"organizationId": "$STORE.agent.orgId"
}
}
Rules:

Scripts must be HTTPS

Use only $STORE keys listed in $STORE Binding Rules spec

5. Deprecated or Not Allowed Widgets
   Any widget with HTTP source

Any widget with hardcoded tokens/orgs

Any widget referencing $STORE keys not permitted
