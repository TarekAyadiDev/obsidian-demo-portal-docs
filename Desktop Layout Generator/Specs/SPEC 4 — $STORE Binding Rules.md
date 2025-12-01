Defines allowed dynamic bindings.

Only the keys listed below may ever appear in a layout.

1. Allowed $STORE Keys
   bash
   Copy code
   $STORE.app.darkMode
   $STORE.app.datacenter
   $STORE.auth.accessToken
   $STORE.agent.orgId
   $STORE.agentContact.taskSelected
   Forbidden:

Any other $STORE keys

Nested keys deeper than shown

String interpolation (never "Bearer $STORE.auth.accessToken")

2. Usage Rules
   Bind inside "properties", not "attributes"

Do not wrap in quotes (e.g., "prop":"$STORE.app.darkMode" is correct)

Do not embed within strings

3. Binding Patterns
   Dark Mode Binding
   bash
   Copy code
   "properties": {
   "darkMode": "$STORE.app.darkMode"
   }
   Journey Widget Required Bindings
   bash
   Copy code
   "properties": {
   "interactionData": "$STORE.agentContact.taskSelected",
   "bearerToken": "$STORE.auth.accessToken",
   "organizationId": "$STORE.agent.orgId",
   "dataCenter": "$STORE.app.datacenter"
   }
   Iframe with tokens (if supported)
   bash
   Copy code
   "properties": {
   "bearerToken": "$STORE.auth.accessToken"
   }
1. Forbidden Bindings
   Hardcoded tokens

Hardcoded orgId

Anything not on the allowed list

Anything referencing deprecated keys
