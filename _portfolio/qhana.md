---
title: "QHAna – Quantum Humanities Analysis Tool"
collection: portfolio
order: 4
excerpt: "Plugin-based platform for running classical and quantum data analysis and machine learning as experiments and workflows, with plugins for quantum ML, the workflow modeler, the Pattern Atlas, and the low-code modeler.<br/>**Role:** Contributor, supervision of student projects · **Languages:** Python, TypeScript · **Stack:** Flask, Celery, Angular · [Code](https://github.com/UST-QuAntiL/qhana-plugin-runner)"
---

**What it does.** QHAna is a plugin-based platform for running data analysis and machine learning, both classical and quantum, as reproducible experiments. Each step is provided by a plugin, and plugins can be chained into workflows. Plugins include classical and quantum machine learning, data synthesis, visualization, the NISQ Analyzer, workflow execution, and integrations with the Pattern Atlas, the Quantum Workflow Modeler, and the low-code modeler.

**Architecture.**
- **Plugin runner:** hosts the plugins and runs them as asynchronous tasks
- **Backend:** REST backend that manages experiments, data, and plugin results
- **UI:** web interface for running plugins and inspecting results

**My role.** Contributor and supervisor of student projects on plugin usability and workflow integration.

**Contributions.** Supervised student work on workflow modeler integration, the usability of QHAna plugins, workflow splitting, the integration of patterns and low-code tools, and the *MUSE4Music meets QHAna* development project (see [Teaching](/teaching/)).

**Languages.** Python (plugins and plugin runner), TypeScript (UI), Ballerina (backend), JavaScript, HTML/Jinja templates, OpenQASM.

**Stack.**
- Plugin runner: Flask, flask-smorest (OpenAPI), SQLAlchemy, Celery, Redis, Poetry
- Backend: Ballerina, Liquibase, MariaDB/SQLite
- UI: Angular, Angular Material, RxJS
- Deployment: Docker, Docker Compose

**Links.** Code: [qhana-plugin-runner](https://github.com/UST-QuAntiL/qhana-plugin-runner) · [qhana-backend](https://github.com/UST-QuAntiL/qhana-backend) · [qhana-ui](https://github.com/UST-QuAntiL/qhana-ui) · Documentation: [qhana-plugin-runner.readthedocs.io](https://qhana-plugin-runner.readthedocs.io/en/latest/) · License: Apache 2.0
