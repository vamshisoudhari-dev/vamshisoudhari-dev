# Hi, I'm Vamshi 👋
### Software Engineer — Python & FastAPI

> 🟢 **Actively looking for new opportunities**

📍 Hyderabad, India &nbsp;|&nbsp; 🐍 Python Backend &nbsp;|&nbsp; ⚡ FastAPI

## 👨‍💻 About Me

- 🔭 Currently working at **Deepija Telecom** as a Software Engineer on **ConVox MIS** — a telecom reporting & analytics platform used by enterprise clients like Bajaj Finserv, KIMS Hospitals, RBI, and BBQ Nation
- 🛠️ I build production backend systems with **Python and FastAPI** — REST APIs, SQL optimization, server-side pagination, and ASGI middleware
- 🔐 Recently designed a **passive ASGI audit middleware** for ConVox MIS that captures structured activity logs with zero changes to existing business routes
- 🤖 Currently exploring **Generative AI** — learning how LLMs work and how to build on top of them
- 🎯 Strong believer in writing clean, maintainable backend code that actually performs in production

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | Python, JavaScript |
| **Backend** | FastAPI, Django, Starlette (ASGI), BaseHTTPMiddleware |
| **Database** | MySQL, SQLite, SQL Optimization, Indexing |
| **Auth** | JWT (Bearer token decoding), SSO token resolution |
| **Concepts** | REST API Design, Server-side Pagination, ASGI Middleware, Background Threading, Structured Event Logging |
| **Tools & Ops** | Git, Linux, Uvicorn, systemd |

## 🚀 What I've Built

### ConVox MIS — Telecom Reporting & Analytics Platform
`Python` `FastAPI` `MySQL` `REST API` `Server-side Pagination`

Backend engineer on a production telecom MIS platform used by enterprise clients including **Bajaj Finserv, KIMS Hospitals, RBI, and BBQ Nation**, handling 50–100 concurrent users per deployment.

- Built 10+ reporting APIs covering call data records, agent performance, and scheduling
- Reduced report load time from 15+ seconds to under 5 seconds on 50K–100K+ row datasets by adding indexes on date, call reference, and process fields (~70% improvement)
- Implemented server-side pagination, dynamic multi-parameter filtering, and JWT-based auth
- Debugged and resolved production issues across routing, file handling, and recording playback

---

### ConVox Audit Dashboard — MIS Audit Integration
`Python` `Starlette ASGI` `BaseHTTPMiddleware` `SQLite` `JWT` `Background Threading` `Uvicorn`

Designed and built a **passive ASGI middleware layer** that wraps the production ConVox MIS FastAPI app to capture structured audit events — with zero modifications to existing business routes.

- Classified requests as LOGIN / LOGOUT / SEARCH / EXPORT / CREATE / UPDATE / DELETE via method + path pattern matching
- Resolved actor identity from Bearer JWT, SSO tokens, redirect tokens, and login response JSON
- Persisted audit events asynchronously via a bounded background queue to SQLite (WAL mode) — off the response path, never blocking MIS responses
- Enriched export events with report name, file, format, filters, and record count from MIS task records
- Gated all processing behind an independent config switch; sanitized opt-in diagnostics for production troubleshooting

## 📚 Currently Learning

- 🤖 **Generative AI** — exploring how LLMs work, prompt engineering, and how to build AI-powered features into backend systems
- ⚙️ Diving deeper into system design and scalable backend architecture

## 💼 Open to Work

I'm **actively looking for new opportunities** in Python backend / FastAPI engineering roles.

If you're hiring or want to collaborate — let's talk!

## 📬 Connect with Me

- 💼 [LinkedIn](https://linkedin.com/in/vamshi-soudhari)
- 📧 vamshisoudhari@gmail.com
- 📍 Hyderabad, Telangana, India

---

*Thanks for visiting! If you found my work interesting, feel free to reach out.* 🙌
