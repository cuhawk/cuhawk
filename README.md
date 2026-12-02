# Soural D (`cuhawk`)

**AI Security, Agentic Infrastructure & Offensive Security Engineer · Go, Python, TypeScript, Kubernetes / Cilium / SPIFFE**  
`#3 All-Time Netlify (HackerOne)` · `Synack Red Team (SRT L4 — Private NDA Enterprise Programs)` · `OSCP` · `OSEP` · `CRTE` · `MSc CS (Swansea, UK)`

[![Website](https://img.shields.io/badge/Website-sourald.com-0ea5e9?style=flat-square)](https://sourald.com/)
[![Interactive Demos](https://img.shields.io/badge/Interactive%20Demos-sourald.com%2Fdemos-6366f1?style=flat-square)](https://sourald.com/demos/)
[![Case Studies](https://img.shields.io/badge/Case%20Studies-sourald.com%2Fwriting-10b981?style=flat-square)](https://sourald.com/writing/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-souralcuhawk-0a66c2?style=flat-square)](https://www.linkedin.com/in/souralcuhawk/)
[![HackerOne](https://img.shields.io/badge/HackerOne-cuhawk-111827?style=flat-square)](https://hackerone.com/cuhawk)
[![Email](https://img.shields.io/badge/Email-soural%40sourald.com-334155?style=flat-square)](mailto:soural@sourald.com)

---

## Applied AI Systems Lab

Reproducible work on consumer-GPU inference, coding-agent context, durable agents, retrieval, and GRPO/RLVR. [Lab Notes 1–4](https://sourald.com/notes/) · [Interactive Core AI Tools](https://sourald.com/tools/) · [Evidence Ledger](https://sourald.com/evidence/) · [RSS](https://sourald.com/feed.xml) · [Hugging Face benchmark dataset](https://huggingface.co/datasets/cuhawk17/core-ai-systems-benchmarks).

- **[Lab Note 1: RTX 5080 offload and KV audit](https://sourald.com/notes/rtx5080-27b-offload-cliff-and-kv-audit/)** — Live `llama.cpp` sweep: `-62.0%` decode throughput after 8 layers spill to host RAM; `6.7×` more tokens re-evaluated per turn with `<think>` reinjection.
- **[Lab Note 2: Coding-agent context waste](https://sourald.com/notes/coding-agent-context-waste-ctx-profiler/)** — `8,501,429` tokens across six shipped fixture logs; `56.84%` avoidable waste and `61.65%` fewer tokens under simulated compaction.
- **[Lab Note 3: Agent chaos and hierarchical RAG](https://sourald.com/notes/agent-chaos-and-doc-hierarchy-rag/)** — `240` real `SIGKILL` trials: `160` naive, `80` uncoordinated, and `0` WAL-journal duplicate side effects; document-hierarchy Recall@5 `0.5208 → 1.0000`.
- **[Lab Note 4: GRPO 16 GB and RLVR audit](https://sourald.com/notes/grpo-16gb-vram-ceilings-and-reward-gaming/)** — Analytical VRAM sweep: `21/30` RTX 5080 and `27/30` L4 configurations fit; CPU toy-policy KL finite in `24/24` runs; `5/9` adversarial verifier probes accepted.
- **[`ctx-profiler` v0.1.1](https://github.com/cuhawk/ctx-profiler)** — `58` pytest in suite; `gemini-cli` parser and coding-agent token attribution.
- **[`grpo-16gb`](https://github.com/cuhawk/grpo-16gb)** — `34` pytest in suite; analytical VRAM ceilings and deterministic RLVR reward-gaming audit.

---

## Core Engineering Pillars (Aligned to AI Security & Agentic Systems)

### 1. AI Security, Compliance & Zero-Trust Policy Compilers
- **[MCPShield](https://github.com/cuhawk/MCPShield)** ([Case Study](https://sourald.com/writing/mcp-zero-trust-sandboxing/)) — Default-deny MCP & Streamable HTTP gateway (`2025-11-25`) with OAuth 2.1 RS256 capability attenuation, upstream SPIFFE X.509-SVID mTLS, atomic policy hot-reload, Linux Bubblewrap sandboxing (`2.525 ms` p50), and BM25 tool pruning (`91.6%` schema token cut, `12/12` Recall@5); blocks `4,000/4,000` unsafe calls (`0/2,000` false blocks; `128` pytest, OWASP `ASI01-10`).
- **[BastionAuth](https://github.com/cuhawk/BastionAuth)** ([Case Study](https://sourald.com/writing/oauth21-postgres-force-rls/)) — Go OAuth 2.1 authorization server (`RFC 9126` PAR, `RFC 9396` RAR, `RFC 9101` signed JAR, `RFC 7523` `private_key_jwt`, `RFC 8693` Token Exchange, `DPoP`, `RFC 7009`/`7662`/`8414`/`9728`, MCP CIMD) & PostgreSQL 16 `FORCE RLS` (`4,365.89 req/s` across `16` workers, `3.04 ms` p50, `19` Go suites / `99` `-race` subtests).
- **[AegisMesh](https://github.com/cuhawk/AegisMesh)** ([Case Study](https://sourald.com/writing/oauth21-postgres-force-rls/)) — Go zero-trust intent-to-policy compiler & reachability prover emitting Cilium L7/DNS, Istio STRICT mTLS, federated SPIFFE, Gateway API, Tetragon eBPF (`bprm_check_security` + `security_socket_connect`), Kyverno 1.16, and AWS/GCP IAM + VPC Service Controls; rejects `115/115` hostile intent mutations (`0/32` false rejections) with `10.83 ms` p95 1,000-node proofs.
- **[SignalLedger](https://github.com/cuhawk/SignalLedger)** — Go + DuckDB OCSF v1.1 telemetry pipeline (`CloudTrail`/`Okta`/`Entra`/`Workspace`, `1,539` events in `77.1 ms`, `0/1,452` benign FPs), two-person write-gate, RFC 6962 Merkle proofs (`16/16` window/consistency tampers rejected), and `27` ISO/IEC 42001 / EU AI Act / OWASP Agentic control checks (`94.9 ms`).
- **[KubeBlast](https://github.com/cuhawk/KubeBlast)** ([Live Demo](https://sourald.com/demos/#kubeblast)) & **[ActionHound](https://github.com/cuhawk/ActionHound)** — Cross-boundary Cloud IAM (AWS/GCP/Azure) <-> K8s RBAC min-cut attack-path analyzer (`98` pytest, Terraform/Kyverno/OPA fixes) and GitHub Actions/GitLab CI OIDC supply-chain scanner (`148` pytest, `64/64` SARIF 2.1.0).

### 2. Agentic Runtime, Deterministic Evals & LLM Serving
- **[AgentReliabilityLab](https://github.com/cuhawk/AgentReliabilityLab)** ([Live Demo](https://sourald.com/demos/#arl) · [Case Study](https://sourald.com/writing/deterministic-agent-evals-and-kv-routing/)) — Offline deterministic agent eval & RLVR verifier harness spanning `92` scenarios / `17` categories (`276/276` guarded trials pass = `100%` `pass@k` & `pass^k`, `0.644 ms` p50), UK AISI `Inspect AI` export (`arl export-inspect`), and Cohen's κ + Rogan-Gladen judge calibration.
- **[Harness3](https://github.com/cuhawk/Harness3)** ([Case Study](https://sourald.com/writing/deterministic-agent-evals-and-kv-routing/)) — Durable multi-tool agent runtime with SQLite crash-replay checkpointing (`6/6` injected crashes recovered with `0` duplicate side effects, `1.404 ms` p50) and tenant RBAC + signed HITL approval gates (`0.023 ms` p50; `300` pytest + `13` subtests).
- **[p2InferRoute](https://github.com/cuhawk/p2InferRoute)** ([Live Demo](https://sourald.com/demos/#inferroute) · [Case Study](https://sourald.com/writing/deterministic-agent-evals-and-kv-routing/)) & **[Local AI / QLoRA](https://sourald.com/local-ai/)** — OpenAI-compatible routing gateway with SSE `TTFT`/`TPOT`/`SLO Goodput` telemetry, strict JSON Schema cascade, and prefix-affinity routing (`46.74% -> 55.76%` KV hit rate, p99 TTFT `2,992 -> 2,281 ms`, mean TPOT `-41.7%` on live `llama.cpp` replicas); `DeepSeek-V4-Flash` decode `7.10 -> 14.05 tok/s`, `Qwen2.5` NF4 QLoRA/DPO (`0/25 -> 25/25` strict JSON), `ComfyLoRA-Worker` (`240.1 ms/img` L4).
- **[PatchForge](https://github.com/cuhawk/PatchForge)**, **[ASTRA](https://github.com/cuhawk/ASTRA)** ([Live Demo](https://sourald.com/demos/#astra)), **[MCP-VulnLab](https://github.com/cuhawk/MCP-VulnLab)** & **[GraphRAGAgent](https://github.com/cuhawk/GraphRAGAgent)** — TS Compiler API taint + `SARIF 2.1.0` (`100%` P/R across `74` fixtures, `1.29 ms/file`), async JS callgraph runtime analysis, interprocedural MCP static auditor (`104` pytest), and provenance-cited GraphRAG + SPARQL/SQL agent (`0.9848` MRR@10).

### 3. Offensive Security & Vulnerability Research
- **Synack Red Team (`SRT Level 4`)** — Enterprise web, API, cloud & network assessments across private, NDA-bound programs; invited to Synack Birmingham Live Hacking Events (2024 & 2025).
- **Bug Bounty (`HackerOne` / `Bugcrowd` / `Intigriti`)** — Ranked **[#3 all-time on Netlify's HackerOne leaderboard](https://hackerone.com/netlify/thanks)**; critical SaaS/cloud OAuth 2.0/OIDC, multi-tenant authorization, IDOR/BOLA, SSRF, and CSPT disclosures.
- **Systems & Red-Team Research** — [PSByPassCLM](https://github.com/cuhawk/PSByPassCLM), [HTB ProLabs (6 labs)](https://github.com/cuhawk/ProLabs), [Red-Team Notes](https://sourald.com/pentesting/), MSc Thesis: *Hypergames in Cybersecurity Programming* (Swansea University, UK).

---

## Links & Security Contact
- **Website & Portfolio:** [sourald.com](https://sourald.com/) · **Interactive Demos:** [sourald.com/demos](https://sourald.com/demos/) · **Case Studies:** [sourald.com/writing](https://sourald.com/writing/)
- **Contact:** [soural@sourald.com](mailto:soural@sourald.com) · **Security Policy:** [`sourald.com/.well-known/security.txt`](https://sourald.com/.well-known/security.txt)
- **HackerOne:** [hackerone.com/cuhawk](https://hackerone.com/cuhawk) · **LinkedIn:** [linkedin.com/in/souralcuhawk](https://www.linkedin.com/in/souralcuhawk/)
