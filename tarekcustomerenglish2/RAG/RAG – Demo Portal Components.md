1. Purpose

This RAG defines how UI components in the Demo Portal should be:

- named
- structured
- placed
- reused

The goal is to keep the portal ****consistent****, easy to extend, and easy for AI to work with.

______________________________________________________________________

## 2. Naming Conventions

- Components live under `app/(routes)/.../components` or `src/components/...` depending on app structure.
- Use ****PascalCase**** for component names:
  - `DemoCard`, `ScenarioTile`, `HeaderNav`, `FooterLinks`.
- Avoid:
  - Very generic names like `Box`, `Section1`, `TestComponent`.
- File = Component:
  - `DemoCard.tsx` exports `DemoCard`.

______________________________________________________________________

## 3. Component Categories

### 3.1 Layout Components

- Example: `PageShell`, `TwoColumnLayout`, `SectionWrapper`.
- Responsibilities:
  - Overall layout
  - Grid/flex containers
  - Section spacing
- Never contain business logic, only layout/composition.

### 3.2 Feature Components

- Example: `JourneyTimeline`, `JdsEventList`, `McpStatusPanel`.
- Responsibilities:
  - Present data from a specific feature or integration.
- May accept:
  - `data` props (typed)
  - `loading`/`error` flags.

### 3.3 UI Atoms

- Example: `PrimaryButton`, `TagPill`, `StatusBadge`, `IconLabelRow`.
- Small, reusable building blocks.
- No feature-specific logic.

______________________________________________________________________

## 4. Props & Types

- Use ****TypeScript**** for all components.
- Define props as a type or interface:

```ts
type DemoCardProps = {
  title: string;
  description: string;
  href?: string;
  icon?: React.ReactNode;
};

	* 	Prefer explicit props over any or { [key: string]: any }.

⸻

### 5. Styling Rules
	* 	Use a **single styling approach** (Tailwind CSS preferred if configured).
	* 	Keep styles:
	* 	in className
	* 	or in a local CSS module
	* 	Avoid:
	* 	Mixing inline styles, CSS modules, and Tailwind randomly.
	* 	Spacing:
	* 	use consistent spacing scale (p-4, p-6, gap-4, etc.).
	* 	Typography:
	* 	define heading hierarchy (text-2xl, text-xl, text-base).

⸻

### 6. Component Responsibilities
	* 	Each component should have **one clear responsibility**.
	* 	Example: DemoList = only renders a list of demos, no fetching.
	* 	Data fetching:
	* 	Should live in server components, hooks, or API routes – **not in low-level UI atoms**.

⸻

### 7. AI-Facing Rules

When AI generates or edits components:
	1.	Respect this RAG.
	2.	Place components in the correct folder.
	3.	Use clear, typed props.
	4.	Avoid dead code or unused imports.
	5.	Include a short comment if behavior is non-obvious.

⸻

### 8. Validation Checklist
	* 	Component name is PascalCase.
	* 	File name matches component name.
	* 	Props are typed.
	* 	Component responsibility is focused.
	* 	Styling approach is consistent.
	* 	No unused imports.
	* 	Folder placement matches component category.

---
```
