# RAG – API Layer & Integrations (Demo Portal)

## 1. Purpose

Define how the Demo Portal talks to:

- internal APIs (Next.js API routes)
- external services (MCP server, JDS, AI endpoints, etc.)

______________________________________________________________________

## 2. API Design Principles

- Use **Next.js App Router** conventions:
  - Route handlers under `app/api/.../route.ts`.
- Each API route:
  - handles one clear responsibility
  - validates input
  - returns typed JSON

______________________________________________________________________

## 3. HTTP Conventions

- Methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` as appropriate.
- Responses:
  - Always `application/json`.
  - Shape:

```ts
type ApiResponse<T> = {
  success: boolean;
  data?: T;
  error?: string;
};

	* 	Status codes:
	* 	200 OK with success: true
	* 	4xx/5xx with success: false and error message.

⸻

### 4. MCP Server Integration
	* 	All MCP calls go through a **dedicated layer**:
	* 	e.g. lib/mcp/client.ts or services/mcp.ts.
	* 	Do not call MCP directly from React components.
	* 	Required behaviors:
	* 	Timeouts
	* 	Error handling
	* 	Logging (where appropriate)

⸻

### 5. JDS Integration
	* 	JDS events are created via a helper or service:
	* 	e.g. lib/jds/publishEvent.ts.
	* 	Consumes entries generated from the **JDS Entry Generator** project.
	* 	Rules:
	* 	Don’t hardcode region or workspace IDs inline.
	* 	Use env variables for tokens/regions.
	* 	Validate event structure before sending.

⸻

### 6. AI / LLM Integration
	* 	Centralize AI calls under:
	* 	lib/ai/client.ts or similar.
	* 	Include:
	* 	model name
	* 	temperature
	* 	max tokens
	* 	safety constraints
	* 	No direct HTTP requests to AI providers from React components.

⸻

### 7. Error Handling
	* 	Catch errors in API routes.
	* 	Log server errors (console or central logger).
	* 	Return:

return NextResponse.json(
  { success: false, error: "Meaningful message" },
  { status: 500 }
);


⸻

### 8. Validation Checklist
	* 	All external calls go through a dedicated client/service.
	* 	No secrets hardcoded in code.
	* 	All responses match ApiResponse<T> style.
	* 	Inputs validated before calling downstream services.
	* 	AI/JDS/MCP logic not duplicated across routes.

---
```
