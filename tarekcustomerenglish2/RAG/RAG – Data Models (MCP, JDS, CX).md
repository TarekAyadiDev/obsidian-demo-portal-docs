RAG – Data Models (MCP, JDS, CX).md\`

````md
# RAG – Data Models (MCP, JDS, CX)

## 1. Purpose

Capture the main data structures used in the Demo Portal so:
- types stay consistent
- integrations remain predictable
- AI can reuse the same shapes.

---

## 2. MCP-Related Models (example)

```ts
type McpCase = {
  id: string;
  status: "open" | "closed" | "pending";
  title: string;
  description?: string;
  customerId?: string;
  tags?: string[];
  updatedAt: string;
  createdAt: string;
};

Rules:
	* 	IDs are strings.
	* 	Dates are ISO-8601.
	* 	Status is a union type to avoid typos.

⸻

### 3. JDS-Related Models (high-level)

type JdsEvent = {
  id: string;
  type: string;
  identity: string;
  identitytype: "phone" | "email" | "account" | string;
  time?: string;
  data: Record<string, any>;
};

Notes:
	* 	Full strict JDS rules live in the **JDS Entry Generator project**.
	* 	In the Demo Portal:
	* 	store only what’s needed to display and test flows.
	* 	avoid duplicating all JDS logic.

⸻

### 4. CX / Journey Models

type JourneyScenario = {
  id: string;
  name: string;
  description: string;
  tags: string[];
  relatedDemos: string[];
};

You can use this to:
	* 	group demos
	* 	filter by tags
	* 	show scenario-specific views.

⸻

### 5. General Rules
	* 	Models live in types/ or lib/types.ts.
	* 	Use them consistently in:
	* 	components
	* 	API routes
	* 	services
	* 	Prefer **exact unions** for status/enum fields.

⸻

### 6. Validation Checklist
	* 	Models defined in central place.
	* 	Types imported instead of redefined.
	* 	No any for core domain types.
	* 	IDs and dates follow consistent shapes.

---
````
