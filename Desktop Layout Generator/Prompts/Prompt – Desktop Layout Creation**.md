Use for BOTH full generation & targeted edits)\_

`` You have access to my RAG for the Desktop Layout Generator. Follow ALL rules, constraints, schemas, pairing logic, widget definitions,  navigation structure, $STORE bindings, and validation requirements.  ---------------------------------------- MODE SELECTION ---------------------------------------- Mode: {SIMPLE_BRIEF | TARGETED_EDITS | PATCH_MODE}  ---------------------------------------- INPUT ---------------------------------------- When MODE = SIMPLE_BRIEF: - app_title: - logo_url: - header_widgets: [] - panel_tabs: [] - nav_pages: [] - dark_mode_bound: true/false - datacenter_bound: true/false  When MODE = TARGETED_EDITS: - base_layout: { JSON } - edits: [     { "insert_at": "...", "mode": "...", "fragment": {...} },     ...   ]  When MODE = PATCH_MODE: - base_layout: { JSON } - patch_request: (natural language describing the desired changes)  ---------------------------------------- OUTPUTS (MANDATORY) ---------------------------------------- 1) **FINAL LAYOUT JSON**      - Only the `agent` section unless user requests otherwise      - Fully validated and formatted      - Enforce panel/tab pairing, widget correctness, page layout rules,       script URL safety, icons, $STORE bindings.  2) **PATCH SUMMARY**    - Clear list of what was added/removed/modified    - Required even in SIMPLE BRIEF mode  3) **VALIDATION CHECKLIST**    - Use the checklist defined in RAG v2    - All items must be checked or explain why not applicable  ---------------------------------------- NOTES ---------------------------------------- - Never break pairing rules - Never generate invalid layout structures - Navigation pages must have matching `navigateTo` and `id` - Expand all widget short names into full objects - Use HTTPS everywhere - Mirror `visibility` between tab & panel ``

______________________________________________________________________

# ✅ **4) Initial Specs Files (Recommended)**

Create these in:

`Projects/Desktop Layout Generator/Specs/`

### **1. Spec – Widget Dictionary**

- Full list of widget short names → expanded objects

- Script URLs, required properties, wrapper rules

- $STORE bindings

### **2. Spec – Navigation Page Template**

- Template for adding new pages

- Mandatory fields

- Grid examples (1x1, 2x1, 2x2)

- Example with iframe

- Example with journey widget

### **3. Spec – Tab & Panel Schema**

- md-tabs → md-tab → md-tab-panel structure

- Pairing logic

- Visibility mirroring rules

- Atomic insert pattern

### **4. Spec – $STORE Binding Rules**

- Allowed bindings

- Property placement rules

- Examples for iframe widgets, journey widgets, custom widgets

### **5. Spec – Example Layouts & Use Cases**

- Financial services layout

- Retail layout

- AI insights layout

- Troubleshooting layout

- Multi-page navigation template

______________________________________________________________________

# ✅ **5) Maintenance Instructions**

### **When to Update the RAG**

Update only when:

- You discover new structure rules

- Webex CC releases new desktop components

- You standardize a new widget pattern

- Pairing rules or navigation rules change

### **When to Update Prompt Templates**

Update when:

- You add new features

- New input parameters added to brief

- New patch modes added

- You want cleaner outputs or new blocks

### **When to Create New Specs**

Create a spec when:

- A new type of widget appears

- A new structural rule is repeated more than twice

- You need a reusable template (new page type, new tab type)

- You want a catalog of icons, wrappers, or patterns

### **How to Use ChatGPT Projects with this Structure**

- Put RAG v2 into the RAG folder

- Pin the Prompt Template

- Create Spec notes as reusable references

- Maintain a clean “Daily Activity” log

- Ask ChatGPT:\
  _“Use this project’s RAG + Specs”_

- Use your JDS workflow exactly

### **How to Keep Obsidian Clean**

- **One RAG version per file**

- **One prompt per file**

- **Specs grouped by domain**

- **Use naming conventions: “Spec – X”**

- Always update “Future Improvements” and “Daily Activity”

______________________________________________________________________

# ✅ **6) Final Obsidian Folder Structure**

`Projects/     Desktop Layout Generator/         Project – Desktop Layout Generator.md         RAG/             RAG – Desktop Layout Generator v2.md             RAG_v1_Agent_Desktop_Generator.md         Prompts/             Prompt – Desktop Layout Creation.md         Specs/             Spec – Widget Dictionary.md             Spec – Navigation Page Template.md             Spec – Tab & Panel Schema.md             Spec – $STORE Binding Rules.md` Spec – Example Layouts & Use Cases.md
