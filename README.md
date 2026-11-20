# Soural D (`cuhawk`)

**AI Security, Agentic Infrastructure & Offensive Security Engineer · Go, Python, TypeScript, Kubernetes/Cilium**  
`#3 All-Time Netlify (HackerOne)` · `Synack Red Team (SRT L4 — Private NDA Enterprise Programs)` · `OSCP` · `OSEP` · `CRTE` · `MSc CS (Swansea, UK)`

---

## Core Engineering Pillars (Aligned to AI Security & Agentic Systems)

### 1. AI Security, Compliance & Zero-Trust Policy Compilers
- **[SignalLedger](https://github.com/cuhawk/SignalLedger)** — Go + DuckDB OCSF v1.1 telemetry pipeline (`1,539` events in `77.1 ms`, `0/1,452` benign FPs; CloudTrail & Okta normalizers), two-person write-gate, RFC 6962 Merkle tamper proofs (`10/10` consistency + `6/6` window tampers rejected), and `signalledger compliance report` (`27` ISO/IEC 42001, EU AI Act Art. 12/14/15 & OWASP Agentic checks in `94.9 ms`).
- **[AegisMesh](https://github.com/cuhawk/AegisMesh)** — Go intent-to-policy compiler & formal reachability prover emitting Cilium L7/DNS policies, federated SPIFFE SVIDs, Gateway API, eBPF Tetragon `TracingPolicy`, and Terraform/OPA Rego diffs; catches `82/82` hostile mutations (`0/27` false positives) with `8.94 ms` p50 1,000-node proofs.
- **[BastionAuth](https://github.com/cuhawk/BastionAuth)** — Go OAuth 2.1 authorization server (`RFC 9126` PAR, `RFC 9396` RAR, `RFC 9101` signed JAR, `RFC 7523` `private_key_jwt`, `RFC 8693` Exchange, `DPoP`, MCP CIMD) & PostgreSQL 16 `FORCE RLS` (`5,177.61 req/s`, `2.515 ms` p50, `17` Go suites / `98` `-race` subtests).
- **[KubeBlast](https://github.com/cuhawk/KubeBlast)** & **[ActionHound](https://github.com/cuhawk/ActionHound)** — Cloud IAM ↔ K8s RBAC ↔ GitHub OIDC attack-graph analyzer generating Terraform/Kyverno/OPA fixes, plus CI/CD supply-chain & OAuth/BOLA Semgrep/CodeQL rule packs (`SARIF 2.1.0`).

### 2. Agentic AI Runtime, MCP Infrastructure & Durable Workflows
- **[MCPShield](https://github.com/cuhawk/MCPShield)** — Default-deny MCP & Streamable HTTP gateway with OAuth 2.1 scope attenuation, upstream SPIFFE X.509-SVID mTLS (`0.041 ms` p50), atomic policy hot-reload, Bubblewrap process sandboxing (`2.525 ms` p50 launch overhead), and BM25 tool pruning (`91.6%` schema token cut, `12/12` Recall@5); blocks `4,000/4,000` unsafe calls (`0/2,000` false blocks; `128` pytest).
- **[Harness3](https://github.com/cuhawk/Harness3)** — Durable multi-tool agent runtime (LangGraph, Playwright CDP, MCP) with SQLite crash-replay checkpointing (`1.404 ms` p50 checkpoint; `6/6` injected crashes recovered with `0` duplicate side effects) and tenant RBAC + signed HITL approval gates (`0.023 ms` p50; `300` pytest + `13` subtests).

### 3. AI Evaluations, Program Analysis & Context/LLM Systems
- **[AgentReliabilityLab](https://github.com/cuhawk/AgentReliabilityLab)** — Deterministic agentic eval & RLVR verifier harness spanning `92` scenarios / `17` categories (`276/276` guarded trials pass = `100%` `pass@k` & `pass^k`, `0.644 ms` p50), Pareto frontiers, `Inspect AI` task export (`arl export-inspect`), and Cohen's κ + Rogan–Gladen judge calibration.
- **[PatchForge](https://github.com/cuhawk/PatchForge)** & **[ASTRA](https://github.com/cuhawk/ASTRA)** — TypeScript Compiler API taint localizer (`SARIF 2.1.0`), lockfile auditor & 6-stage differential verifier (`100.00%` P/R across `74` fixtures at `1.29 ms/file`), plus Chrome/Caido runtime JS callgraph analysis.
- **[NexusGraph (`GraphRAGAgent`)](https://github.com/cuhawk/GraphRAGAgent)** — Hybrid GraphRAG + RDF SPARQL + typed SQL retrieval agent behind MCP with layout/table-preserving chunking, provenance citations, prompt-injection tests, and 3-way ablation (`run_ablation.py`).
- **[p2InferRoute](https://github.com/cuhawk/p2InferRoute)** & **[Local AI / QLoRA](https://cuhawk.github.io/local-ai/)** — OpenAI-compatible routing gateway with SSE `TTFT`/`TPOT`/`SLO Goodput` telemetry, strict JSON Schema cascade, and prefix-affinity routing (`46.74% -> 55.76%` KV hit rate & `2,992 -> 2,281 ms` p99 TTFT on `llama.cpp` replicas); `DeepSeek-V4` decode `7.10 -> 14.05 tok/s`, `Qwen2.5` NF4 QLoRA/DPO (`0/25 -> 25/25` strict JSON), `ComfyLoRA-Worker` (`240.1 ms/img` L4).

### 4. Offensive Security & Vulnerability Research
- **Synack Red Team (`SRT Level 4`)** — Web, API, cloud & network assessments across private, NDA-bound enterprise programs; invited to Synack's Birmingham Live Hacking Events (2024 & 2025).
- **Bug Bounty (`HackerOne` / `Bugcrowd` / `Intigriti`)** — Ranked **[#3 all-time on Netlify's HackerOne leaderboard](https://hackerone.com/netlify/thanks)**; critical SaaS/cloud OAuth 2.0/OIDC, multi-tenant authorization, IDOR/BOLA, SSRF, and CSPT (`gecko`, `MCP-VulnLab`).
- **Systems & Red-Team Research** — [PSByPassCLM](https://github.com/cuhawk/PSByPassCLM), [HTB ProLabs (6 labs)](https://github.com/cuhawk/ProLabs), [Notes](https://cuhawk.github.io/pentesting/), MSc Thesis: *Hypergames in Cybersecurity Programming*.

---

## Links & Interactive Demos
- **Interactive Security Demos:** [cuhawk.github.io/demos](https://cuhawk.github.io/demos/) · **Technical Blog:** [cuhawk.github.io](https://cuhawk.github.io/)
- **HackerOne:** [hackerone.com/cuhawk](https://hackerone.com/cuhawk) · **LinkedIn:** [linkedin.com/in/souralcuhawk](https://www.linkedin.com/in/souralcuhawk/)
