# Hi, I'm Nariman 👋

**Python Backend & AI/LLM engineer** · Almaty, Kazakhstan

I build an internal automation platform at a large retail chain:
the robot orchestrator, the agents on its servers, a shared library and 30+ production processes.

- 🛠 **Platform:** main developer of a robot orchestrator (Flask, Socket.IO, PostgreSQL). It has a 24/7 scheduler, a tray agent with one-click updates, task recovery when the connection drops, LDAP/AD auth and an audit log.
- ⚡ **GUI → API:** rewrote a daily reconciliation for 227 branches. It went from 20 machines to one background process: 3–15 s per branch instead of ~10 min, PostgreSQL advisory locks, safe restart with catch-up.
- 🤖 **AI/LLM in production:** an on-prem assistant on a local LLM with function calling, which explains failed runs and controls robots from chat. Document parsing with structured output (JSON Schema) plus validation in code.
- 📦 **Engineering:** turned copy-pasted shared code (34 modules) into a versioned pip package with semver, a CHANGELOG and a release script that checks for secrets. Wrote an AST analyzer that decides whether a robot can run headless.

**Stack:** Python · Flask · Django/DRF · PostgreSQL · Oracle · pandas · Socket.IO · Docker · Nginx · local LLMs (Ollama, Qwen) · pywinauto · Selenium/Playwright

**Now learning:** FastAPI & asyncio · pytest + CI · LLM evals · MCP

📫 [LinkedIn](https://linkedin.com/in/nariman-ganiyev) · Telegram [@wrendl](https://t.me/wrendl)
