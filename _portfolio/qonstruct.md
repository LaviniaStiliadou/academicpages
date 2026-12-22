---
title: "Qonstruct – Low-Code Platform for Quantum Applications"
collection: portfolio
order: 1
excerpt: "Open-source, collaborative low-code platform: model quantum applications visually, generate models from natural language, and execute them as circuits or workflows in hybrid cloud environments, without writing SDK code.<br/>**Role:** Initiator and technical lead · **Languages:** TypeScript · **Stack:** React, Vite, Tailwind CSS, Hocuspocus · [Code](https://github.com/LEQO-Framework/low-code-modeler) · [Docs](https://laviniastiliadou.github.io/qonstruct-docs/)"
---

**What it does.** Qonstruct is a collaborative low-code modeling environment for designing, transforming, and executing quantum applications. Users build quantum application models from graphical building blocks instead of writing SDK code. The models are transformed into OpenQASM circuits or executable quantum workflows and sent to connected execution services.

**My role.** Initiator and technical lead: concept, architecture, frontend development, and supervision of the student team.

**Features.**
- Visual low-code modeling of quantum algorithms and hybrid applications
- Real-time collaboration on shared models
- AI-assisted generation of low-code models from natural-language descriptions, and detection of suitable algorithms
- Domain profiles with domain-specific elements, e.g. for finance, logistics, and the digital humanities
- Integration of pattern solutions and reusable user templates
- OpenQASM import, plus JSON and diagram import/export

**Languages.** TypeScript (main language), CSS, Shell; generated circuits in OpenQASM 3.

**Stack.**
- Frontend: React, React Flow (@xyflow/react), Zustand, Vite, Tailwind CSS, Radix UI, Ant Design, Framer Motion, KaTeX, Recharts
- Collaboration: Hocuspocus server (Node.js, TypeScript)
- AI: OpenAI and Mistral APIs
- Deployment: Docker, Docker Compose, Cloudflare Workers (Wrangler), PWA
- Tooling: pnpm, ESLint, Oxlint

**Backend.** Circuit generation is done by the [LEQO backend](/projects/leqo-backend/).

**Team.** Developed together with colleagues and supervised student projects, including the backend, OpenQASM 3 circuit enrichments, model-to-code transformation to Python, and LLM-assisted code generation (see [Teaching](/teaching/)).

**Papers.** CLOSER 2026, QUANCOM 2026, QUANTICS 2026, DH2026, ICSOFT 2026, MODELSWARD 2027 and CCIS (to appear); see [Publications](/publications/).

**Links.** Code: [LEQO-Framework/low-code-modeler](https://github.com/LEQO-Framework/low-code-modeler) · Documentation: [qonstruct-docs](https://laviniastiliadou.github.io/qonstruct-docs/) · License: Apache 2.0
