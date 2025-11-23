______________________________________________________________________

# ✍️ Prompt – JDS Entry Creation

You are ChatGPT.

Use the **RAG v11 – JDS Entry Generator** to produce a fully compliant JDS event.

______________________________________________________________________

## 🎯 Generate **FOUR outputs**:

### 1. JDS Entry JSON

- valid JSON
- ready for Postman
- include all required fields
- follow RAG rules (identity hygiene, uiData last, Transcript rules)

### 2. Short description

1–2 lines, past tense, human-readable.

### 3. Postman Pre-Request Snippet

Only when dates like “last week”, “yesterday”, etc. appear.

### 4. Validation Checklist

Mark items ✔ or ✖ based on compliance.

______________________________________________________________________

## 🧩 Parameters to provide:

- **customer:** e.g., James Thompson
- **vertical:** e.g., Retail
- **person:** full customer name
- **event_goal:** what happened (1–2 lines)
- **region:** USA | Canada-EN | Canada-FR | LATAM
- **identityvalue:** default `{{Phone}}`
- **identitytype:** default `phone`
- **source:** default `WxCC%20Desktop`
- **channel:** optional
- **includeAIFilter:** yes/no (default yes)
- **includeTranscript:** yes/no (default yes)
- **dateVariable:** none | today | last week
- **workspace:** default unless overridden

______________________________________________________________________

## 🧠 Execution Rule

Apply all formatting, naming, structure, and placement rules from **RAG v11** without exception.
