RAG – UI Layout Standards.md\`

```md
# RAG – UI Layout Standards (Demo Portal)

## 1. Purpose

Ensure all pages in the Demo Portal feel like **one cohesive product**, not a bunch of disconnected demos.

---

## 2. Layout Grid

- Use a maximum content width (e.g. `max-w-6xl` or `max-w-7xl`).
- Center content: `mx-auto`.
- Use vertical rhythm:
  - main sections separated by `py-8` or `py-12`.
- Use flex/grid for responsive layouts.

---

## 3. Global Elements

Every page should follow:

- Top-level `<main>` wrapper.
- Consistent header (portal name, nav).
- Optional footer with:
  - links to GitHub
  - contact / docs.

---

## 4. Content Sections

Typical page pattern:

1. **Hero / Intro**
   - Title
   - Short description
   - Optional CTA

2. **Feature Grid / Demo Cards**
   - Cards linking to specific demos.
   - Consistent card layout.

3. **Details / Explanation**
   - Text blocks explaining flows, integrations, or use cases.

---

## 5. Color & Typography (generic baseline)

- Prefer a neutral base (white / light gray).
- 1 accent color for primary actions.
- Typography:
  - `text-2xl` / `text-3xl` for main headings.
  - `text-xl` or `text-lg` for section headings.
  - `text-base` for body.

---

## 6. Cards

Demo cards / scenario cards should have:

- Clear title.
- Short description (1–3 lines).
- Optional tag list.
- Click target:
  - whole card (preferred).
- Use border or shadow consistently.

---

## 7. Responsive Rules

- On mobile:
  - Single column.
  - Avoid horizontal scrolling.
- On desktop:
  - Use 2–3 column grids as appropriate.
- Avoid:
  - Fixed pixel widths for main containers.

---

## 8. AI-Generated Layout Rules

When AI generates or edits layouts:

- Must follow:
  - max width
  - section spacing
  - consistent card layout
- No random color explosion.
- Use semantic HTML (header/main/section/footer when useful).

---

## 9. Validation Checklist

- [ ] Page has consistent title + intro.
- [ ] Sections use consistent spacing.
- [ ] Cards follow same visual pattern.
- [ ] Layout is readable on mobile and desktop.
- [ ] No wild deviations from base style.
```
