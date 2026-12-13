---
title: "LEQO Backend – From Low-Code Models to OpenQASM"
collection: portfolio
order: 2
excerpt: "REST backend of the LEQO framework that turns Qonstruct low-code models into a single, optimized OpenQASM program that runs with Qiskit.<br/>**Role:** Initiator of the workflow transformation, co-designer of the transformation pipeline · **Languages:** Python, OpenQASM · **Stack:** FastAPI, Qiskit, PostgreSQL · [Code](https://github.com/LEQO-Framework/leqo-backend) · [Docs](https://leqo-framework.github.io/leqo-backend/)"
---

**What it does.** The LEQO backend provides the REST API behind [Qonstruct](/projects/qonstruct/). It retrieves OpenQASM implementations for the low-code nodes and merges a whole low-code model into one OpenQASM program that is compatible with Qiskit.

**Features.**
- Merges low-code models into a single OpenQASM 3 program
- Transforms hybrid low-code models into executable quantum workflows
- Accepts OpenQASM 2 input through an internal converter
- Reuses ancilla qubits automatically to save qubits
- Supports nested control-flow nodes (If-Then-Else, Repeat)
- Designed to be extensible, e.g. with export providers for other platforms such as Amazon Braket

**My role.** I initiated the workflow transformation, which turns low-code models into executable quantum workflows, co-designed the transformation pipeline, and supervised the student developers.

**Languages.** Python (main language), OpenQASM.

**Stack.**
- API: FastAPI, Pydantic
- Quantum: Qiskit, openqasm3 parser, optional Qiskit Aer and Amazon Braket SDK
- Graphs and data: NetworkX, SQLAlchemy (async), PostgreSQL (psycopg)
- Tooling: uv, mypy, Ruff, pytest with Testcontainers, Sphinx documentation
- Deployment: Docker, Docker Compose, image on GitHub Container Registry

**Papers.** *Quantum Low-Code Metamodel and Transformation Pipeline* (ICSOFT 2026); see [Publications](/publications/).

**Links.** Code: [LEQO-Framework/leqo-backend](https://github.com/LEQO-Framework/leqo-backend) · Documentation: [leqo-framework.github.io/leqo-backend](https://leqo-framework.github.io/leqo-backend/) · License: Apache 2.0
