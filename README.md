# NEXUS — Enterprise Knowledge & Policy Assistant (Interactive Preview)

Static interactive UI preview hosted on GitHub Pages (uses in-memory demonstration data so every flow works in the browser without a backend server).

- **Live Preview:** https://jeevan1582007-star.github.io/nexus-enterprise-knowledge-assistant-preview/
- **Full-Stack Backend Source:** Kept privately in `jeevan1582007-star/nexus-enterprise-knowledge-assistant`.

> Click **Admin**, **Employee**, **Pending**, or **Disabled** directly on the login screen to explore all connected screens (Dashboard, AI Assistant with hybrid TF-IDF + synonym retrieval, conversation memory, structured answers, clickable versioned citations, follow-up suggestions, and Regenerate/Retry controls; Document Management with filters/sort/pagination/grid-list toggle/6-stage queue/Knowledge Base/Audit Log; User Management; Settings; and Profile).
>
> **Note:** Because GitHub Pages serves static files only, this public preview runs the deterministic hybrid RAG engine in-browser over in-memory demo/uploaded documents (no secret API keys or server database). The Node.js + Python FastAPI-compatible backend (`PyMuPDF`/`python-docx`/sparse-PDF OCR warnings, `scrypt` auth, HTTP-only cookies, and optional external LLM/embedding provider hooks) is maintained in the private source repository.

