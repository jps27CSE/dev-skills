# 🛠️ dev-skills

> A growing collection of custom Claude Skills by [@jps27CSE](https://github.com/jps27CSE) — built for developers who want production-ready project structures, best practices, and scaffolding generated instantly.

[![Skills](https://img.shields.io/badge/Claude-Skills-blue)](https://skills.sh/jps27cse/dev-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📦 Skills

### 🅰️ angular-folder-structure

Generates a complete, production-ready Angular project folder structure with best practices.

- **Module-based structure** — each module (e.g. `authentication/`, `dashboard/`) sits directly under `app/`
- **Containers & Views** pattern — smart components (store-connected) vs dumb components (UI only)
- **Lazy loading** — each module has its own `{module}.routes.ts`, loaded via `app.routes.ts`
- **Global store & models** — `store/` and `models/` at `app/` root, organized by module subfolder
- **Best practice folders** — `common/`, `services/`, `helpers/`, `utils/` at app root
- Supports both **Angular 17+ (Standalone)** and **Angular 14-16 (NgModules)**
- Includes full file contents + NgRx setup + CLI scaffold commands

**Install:**
```bash
npx skills add jps27CSE/dev-skills@angular-folder-structure
```

---

## 🚀 Install All Skills

```bash
npx skills add jps27CSE/dev-skills
```

## 🛠️ Install Manually (Claude.ai)

1. Download the `SKILL.md` from any skill folder
2. Go to **Claude.ai → Settings → Customize → Skills**
3. Click **Upload** → select the file → toggle **ON**

---

## 📁 Repository Structure

```
dev-skills/
└── angular-folder-structure/
    └── SKILL.md
```

Each skill lives in its own folder with a `SKILL.md` — that's all it needs.

---

## 🌐 Skills Page

[skills.sh/jps27cse/dev-skills](https://skills.sh/jps27cse/dev-skills)

---

## 📄 License

MIT — free to use, fork, and build on.