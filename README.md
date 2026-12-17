# Hi, I'm Jaime 👋

**Security Engineer — where security meets AI.**
Cybersecurity Consultant at **HPE** (Advisory & Professional Services), with a
dual Master's in **Telecommunications Engineering & Cybersecurity**. I work on
securing AI systems, evaluating LLM agents, and building detection and data
pipelines end to end.

- 🛡️ **AI & agent security** — hardening, sandboxing, guardrails, human-in-the-loop
- 🤖 Evaluating **LLM agents for AI-assisted penetration testing** at HPE
- 🔐 **Post-quantum cryptography** readiness (inventory, migration, NIST/DORA/NIS2)
- 📡 Telecom foundation — RF, signal processing, networking
- ☁️ Cloud & IaC — **AWS** (CDK, Lambda, AppSync…) and Azure
- 📍 Madrid, Spain · Spanish (native), English (C1)

## 🔭 What I'm working on

- **[CritiQo](https://critiqolabs.com)** — an agent that migrates an organisation's
  cryptography and proves the migration correct, running on a local open-source
  model inside the customer's own infrastructure. Terraform-style flow (CBOM
  inventory → policy → plan → change as a PR), hardened with sandboxing,
  guardrails, human approval and ~1,300 automated tests.
- **Master's thesis (9.5/10)** — a real-time detection and classification
  pipeline over high-throughput RF data on FPGA + SDR, to detect non-cooperative
  drones as the detection layer of a counter-UAS system.

## 🛡️ Featured: security for AI systems

**[mcp-security-gateway](https://github.com/jaivilras/mcp-security-gateway)** —
a deterministic reference monitor between an LLM agent and its MCP servers. Its
guarantees hold even when the model is fully controlled by the attacker:
information-flow taint, a pinned tool catalog, human approval bound to the exact
call, and a hash-chained audit log.
Worst-case adversary: **0/18 attacks succeed** through the gateway vs 18/18 without it
and 17/18 with an injection detector — at +1 ms of decision logic per call.

**[model-artifact-analyzer](https://github.com/jaivilras/model-artifact-analyzer)** —
decides whether loading a pickle, PyTorch, joblib or NumPy model would execute code,
**without loading it**, by running the pickle VM symbolically against an allowlist.
On a 192-file corpus: **75/75 malicious files flagged**, benchmarked against
picklescan (85%), fickling and modelscan (57%).

## 📂 Other projects

| Project | What it is | Stack |
| --- | --- | --- |
| [low-latency-tcp-echo-server-c](https://github.com/jaivilras/low-latency-tcp-echo-server-c) | Event-driven (`epoll`) TCP echo server with a latency benchmark | C · Linux |
| [linux-input-event-reader](https://github.com/jaivilras/linux-input-event-reader) | Educational reader for the Linux input subsystem (`/dev/input`) | C · Linux |
| [TETRA Coverage Analysis — Seville Metro L3](https://github.com/jaivilras/TETRA_Coverage_Analysis_Seville_Metro_Line3) | RF coverage & interference analysis of a TETRA network | RF · Telecom |
| [hop-on-app](https://github.com/jaivilras/hop-on-app) | Community rideshare app — [live demo](https://jaivilras.github.io/hop-on-app/) | React · TypeScript |

## 🛠️ Tech I work with

**Security & AI** · AI/agent security · LLM & agent evaluation · MCP · pentesting · detection & forensics · IAM (Keycloak) · secrets (OpenBao) · PKI · post-quantum crypto
**Cloud & platforms** · AWS · Azure · Docker · Kubernetes · Argo CD (GitOps) · Ansible · Linux
**Languages** · Python · Java · TypeScript · SQL · Bash · C++ · VHDL

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)

## 📊 GitHub stats

![Jaime's GitHub stats](https://github-readme-stats.vercel.app/api?username=jaivilras&show_icons=true&hide_border=true)

## 📫 Connect

- 💼 [LinkedIn](https://linkedin.com/in/jaimevillarrasero)
- 🌐 [critiqolabs.com](https://critiqolabs.com)

<!--
  This is your GitHub profile README (repo: jaivilras/jaivilras).
  It shows at the top of https://github.com/jaivilras — edit any time.
-->
