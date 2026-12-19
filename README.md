# Jaime Villar Rasero

**Security Engineer, AI and Application Security.** I build and evaluate AI agents
for security, and I care about whether what they find is real.

Cybersecurity Consultant at HPE, where I evaluate LLM agents in security assessments
against manual analysis and design the security architecture of AI Factory
environments around identity, secrets and least privilege. Dual Master's in
Telecommunications Engineering and Cybersecurity (Comillas ICAI), with a Distinction
in Application Security. Madrid, Spain.

## Main projects

### [CritiQo](https://critiqolabs.com)

An AI agent that finds vulnerable cryptography in an organisation's code, fixes it and
proves the fix correct before it lands, running on a local open-source model inside the
customer's own infrastructure.

- Terraform-style flow: CBOM scan (CycloneDX 1.6), declarative policy, plan, and the fix
  delivered as a pull request for developers to review.
- Migrated token signing from ES256 to ES384 and then ML-DSA-65 in two steps, with no
  downtime, by changing 3 lines of policy; and a digital envelope from RSA-OAEP to hybrid
  X25519 + ML-KEM-768 in an open-source Java library (1,830 tests passing).
- Sandboxed execution, guardrails, human approval and a deterministic fallback, backed by
  around 1,300 automated tests.

Co-built independent project, 2026.

### [mcp-security-gateway](https://github.com/jaivilras/mcp-security-gateway)

A deterministic reference monitor between an LLM agent and its MCP servers. It decides,
for every tool call, whether it is forwarded, denied or held for a human, and its
guarantees hold even when the model is fully controlled by the attacker.

- Information-flow taint per session, a pinned tool catalog, human approval bound to the
  exact call, and a hash-chained audit log with an independent verifier.
- Worst-case adversary: 0 of 18 attacks succeed through the gateway, against 18 of 18
  without it and 17 of 18 behind a prompt-injection detector.
- About 1 ms of decision logic per call. 167 tests, property-based tests of the decision
  core, policies tested in CI.

### [model-artifact-analyzer](https://github.com/jaivilras/model-artifact-analyzer)

Decides whether loading a pickle, PyTorch, joblib or NumPy model would execute code,
without loading it, by running the pickle virtual machine symbolically against an
allowlist.

- 75 of 75 malicious files flagged on a 192-file corpus, compared with picklescan (85%),
  fickling and modelscan (57%) through their public APIs.
- Fails closed: anything it cannot prove safe is reported, with the callee, arguments and
  byte offset.
- Tested on Linux (Python 3.10 to 3.13) and Windows, including a test that proves the
  analyzer never imports, executes or loads what it scans.

### [sigma-rule-robustness](https://github.com/jaivilras/sigma-rule-robustness)

Measures how many public Sigma detection rules stop firing when an attacker rewrites a
Windows command line without changing what the program receives, and proves each rewrite
equivalent with the real Windows parsers.

- On the 1,414 Windows process-creation rules of SigmaHQ, 62 of the 76 rules with real
  samples and an applicable rewrite (81.6%) go silent; empty quote insertion alone evades
  61 of 72.
- Every counted evasion is parser-verified: 10,387 of 10,387 argument variants confirmed
  by `CommandLineToArgvW` and the UCRT, and the evaluator cross-checked against pySigma's
  SQLite backend over 228,397 verdicts.
- A measured mitigation: normalising the command line before matching removes all four
  verified classes at the cost of 1 of 140 sample detections. Reproducible byte for byte
  on Linux and Windows in CI.

## Experience

| Role | Company | Dates |
| --- | --- | --- |
| Cybersecurity Consultant | HPE, Advisory & Professional Services | Mar 2026 – present |
| Radio Frequency Engineer Intern, Innovation | TRC | Jan – Mar 2026 |
| System Development Engineer Intern | Amazon, Reliability and Maintenance Engineering | Jun – Dec 2025 |
| Control Systems Intern | Geser Ingenieros Consultores | Oct 2023 – Feb 2024 |

## Other projects

| Project | Description | Stack |
| --- | --- | --- |
| [low-latency-tcp-echo-server-c](https://github.com/jaivilras/low-latency-tcp-echo-server-c) | Event-driven TCP echo server with `epoll` and a latency benchmark | C, Linux |
| [linux-input-event-reader](https://github.com/jaivilras/linux-input-event-reader) | Educational reader for the Linux input subsystem | C, Linux |
| [TETRA coverage analysis, Seville Metro Line 3](https://github.com/jaivilras/TETRA_Coverage_Analysis_Seville_Metro_Line3) | RF coverage and interference analysis of a TETRA network | RF, telecom |
| [hop-on-app](https://github.com/jaivilras/hop-on-app) | Community rideshare front end, with a [live demo](https://jaivilras.github.io/hop-on-app/) | React, TypeScript |

## Technical background

| Area | |
| --- | --- |
| Application security | OWASP Top 10, authentication and authorization, least privilege, vulnerability analysis, penetration testing, secure SDLC |
| Detection engineering | Sigma rules, pySigma, Windows process telemetry (Sysmon), detection robustness testing |
| AI agents | LLM agents for security, agent evaluation, sandboxing, guardrails, human-in-the-loop, local open-source models, MCP |
| Crypto and identity | Keycloak, OpenBao, PKI, TLS, token signing, post-quantum cryptography (ML-KEM, ML-DSA) |
| Platforms | AWS (Lambda, AppSync, RDS, IAM, CDK), Linux, Docker, Kubernetes, Argo CD |
| Languages | Python, TypeScript, Java, SQL, Bash, C++ |

## Contact

[LinkedIn](https://linkedin.com/in/jaimevillarrasero) · [critiqolabs.com](https://critiqolabs.com)
