## 📚 RAG

- \[[RAG – Desktop Layout Generator v2]\]
- Older Versions:
  - \[[RAG_v1_Agent_Desktop_Generator]\]

## ✍️ Prompt Templates

- \[[Prompt – Desktop Layout Creation]\]

## 🧪 Specs

- \[[Spec – Widget Dictionary]\]
- \[[Spec – Navigation Page Template]\]
- \[[Spec – Tab & Panel Schema]\]
- \[[Spec – $STORE Binding Rules]\]
- \[[Spec – Example Layouts & Use Cases]\]
- \[[Spec – Reference Layout – Agent & Supervisor]\]

## 🔁 Daily Activity

Use this section exactly like JDS:

- Today I worked on…
- New rules discovered…
- Changes needed to RAG…
- Patches to prompt…
- Layout issues found + which spec/RAG section they affect

## 📌 Workflow for This Project

1. Start with **Simple Brief** or **Patch Mode** request
1. Use \[[Prompt – Desktop Layout Creation]\]
1. If unsure about structure → check:
   - \[[Spec – Reference Layout – Agent & Supervisor]\]
   - \[[Spec – Tab & Panel Schema]\]
   - \[[Spec – Navigation Page Template]\]
1. Validate output using the checklist in the RAG
1. Log changes in **Daily Activity**
1. If you add a new pattern:
   - Update the right **Spec**
   - Only then, if it becomes “universal”, update the **RAG**
1. If the way you talk to the model changes → update the **Prompt Template**

## 🚀 Future Improvements

- Auto-visualizer for layouts
- Component palette suggestions
- LLM validator that checks output against all Specs
- Testing harness using the reference Agent/Supervisor layouts
