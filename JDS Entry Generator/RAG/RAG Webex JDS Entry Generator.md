# Required JSON Structure

`{   "id": "{{$guid}}",   "specversion": "1.0",   "type": "FreeFormType",   "source": "WxCC%20Desktop",   "identity": "{{Phone}}",   "identitytype": "phone",   "datacontenttype": "application/json",   "data": {     /* domain fields */      "uiData": {       "title": "",       "subTitle": "",       "iconType": "telephony",       "filterTags": []     }   } }`

### Required fields

`id`, `specversion`, `type`, `source`, `identity`, `identitytype`, `datacontenttype`, `data`

### Recommended

- `time` (ISO-8601 Z)

- `uiData.title`

- `uiData.subTitle`

- `uiData.filterTags`

### Optional

- `taskid`

- `previousidentity`

- `customerSentiment` (positive, neutral, negative)

- `Transcript` (for AI context)

- `AIFilter`

- `channelBreakout`

- `uiData.hidden` / `hiddenReason`

______________________________________________________________________

# 3) Identity Rules

- Use one identity per user for stitched journeys.

- Maintain same `identitytype` across events.

- If identity is unknown → use temporary ID, then link via `previousidentity`.

______________________________________________________________________

# 4) Date Logic & Postman Variables

When a timeframe is implied:

`let d = new Date(); d.setDate(d.getDate() - 7); pm.environment.set("date_last_week", d.toISOString().split("T")[0]);`

______________________________________________________________________

# 5) Transcript Rules

Transcript MUST follow:

- Key: `"Transcript"` **(capital T, exact spelling)**

- 2–4 lines only

- Natural language

- No PII except customer and agent names

- Past-tense

- Shows: user intent, agent action, outcome, next step

______________________________________________________________________

# 6) AI Routing

For AI-routed or AI-visible events:

`"AIFilter": "AI"`

______________________________________________________________________

# 7) Workspace (Default)

`workspaceId = 6516e547907a2248f30eaff4`

______________________________________________________________________

# 8) UI Data (Placement Rule)

`uiData` MUST be the **last object** inside `data`.

Never add fields after `uiData`.

______________________________________________________________________

# 9) Validation Checklist (Strict)

- Headers correct

- Endpoint correct

- `id` = {{$guid}}

- `specversion = "1.0"`

- `source` is URI-safe

- `identity` + `identitytype` aligned

- JSON valid + compact

- `uiData` last

- `Transcript` spelled correctly

- `AIFilter` included when needed

- Dates use Postman vars if mentioned
