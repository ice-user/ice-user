<p align="center">
  <a href="https://yashvardhansinghchauhan-steel.vercel.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <img alt="Yashvardhan Singh Chauhan — ML Researcher & AI Systems Engineer" src="./assets/banner-light.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://yashvardhansinghchauhan-steel.vercel.app"><strong>Portfolio</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://linkedin.com/in/yashvardhan-singh-chauhan-83a444285"><strong>LinkedIn</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:yashvardhanchauhansingh@gmail.com"><strong>Email</strong></a>
</p>

---

B.Tech Computer Science student at **Shiv Nadar University** (2024–2028) and Student Researcher at the **Biomedical Lab**. Previously ML Research Intern at the **India Meteorological Department (IMD)**, AI & LLM Developer Intern at **HCLTech**, and Engineering Intern at **Toyota Tsusho Nexty Electronics**.

My work sits at the intersection of **mechanistic interpretability**, **self-supervised & physics-informed representation learning**, **honest evaluation**, and **small distilled AI systems**.

---

### Research

| Project | Venue / Lab | Key Results |
| :--- | :--- | :--- |
| **Mech-GRASP** | Biomedical Lab, SNU | Trained 4,096-latent sparse autoencoders on 1.16M atom representations; isolated a phenol-selective feature (**0.99999 AUROC** vs. same-token carbon controls). Controlled single-feature ablations dropped downstream concept signals **4–37%** vs. **≤2%** random edits; identified peak atom recovery in layers 4–8 and late-layer collapse. |
| **G-JEPA** | Biomedical Lab, SNU | Adapted pretrained GRASP to predict masked molecular subgraphs with an EMA target encoder and anchor regularization. Under scaffold-grouped CV, reduced TYK2 affinity RMSE **1.033 → 0.975 (−5.6%)**, lifting top-2% active recall **28.5% → 35.5%** and AUROC **0.904 → 0.925**. |
| [**INSAT Cloud-Motion Flow**](https://github.com/ice-user/amv-gen) | IMD · *Mausam* (in prep) | Transfer-learned RAFT optical flow over 2,600+ INSAT-3D/3DS frames, cutting inputs **8 → 2 images**. Label-free test-time physics refinement (divergence–curl & advection priors) cut unseen-day RMSVD **21–28%** (**6.2 → 4.9 m/s** IR, **7.2 → 5.2 m/s** WV); **3.5–11×** denser AMVs validated on the Oct 2025 Bay of Bengal cyclone; **133×** faster preprocessing (**4 s → 30 ms**). |

---

### AI Systems & Engineering

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [**Sahayak**](https://github.com/ice-user/sahayak) | `Qwen3-1.7B` `LoRA` `LangGraph` `Ollama` `FastAPI` `Next.js` | Distilled 5,163 welfare eligibility clauses from a 120B teacher into 8-bit `Qwen3-1.7B`, matching teacher F1 (**76.9% vs. 74.1%**) at **1/70th** the size. Raised non-English `hit@1` **0.12 → 0.90** (hybrid RRF), cut p50 latency **14×** (**53 s → 3.8 s**), and enforced deterministic rule-engine verdicts backed by **977 tests**. |
| [**Triage Desk**](https://github.com/ice-user/triage-desk) | `FastAPI` `scikit-learn` `LangGraph` `PostgreSQL` `pytest` | Auto-routed **43%** of 2,384 held-out IT tickets at **80.5% accuracy** in **~20 ms** on CPU (**99.5%** on repeat issues across 9,536 tickets), escalating low-confidence cases to a 4-agent streaming LangGraph workflow. Shipped with RBAC, PII masking, CI accuracy gate (≥75%), and **115 pytest tests (87% coverage)**. |
| [**Margin**](https://margin-rag-orpin.vercel.app/#discover) | `MiniLM` `BM25` `BGE` `Node.js` `Python` | Book-discovery RAG over **770,622 passages** (1,000 books) using MiniLM + BM25 fusion and BGE cross-encoder reranking (**10/12** top-3 hit rate) with strict source-span citation validation. |
| [**TLE9893 Validation Suite**](https://github.com/ice-user/GUI-tle-9893) | `Python` `PySide6` `UART` `Modbus` | Embedded-controller validation desktop application adopted by **Toyota R&D** teams (4 diagnostic dashboards, 1 Mbps UART frame editor, Modbus support). |

---

### Field Notes & Negative Results

- **DINOv2 inside RAFT (`IMD`)** — Replacing RAFT's standard correlation encoder degraded error by **10–17%** across 33 full-resolution INSAT pairs and under-measured motion → kept the standard encoder and invested in test-time physics priors.
- **4-bit quantization on `Qwen3-1.7B` (`Sahayak`)** — Dropped fine-grained eligibility rule extraction by **~10 F1** → rejected in favor of 8-bit Ollama serving (**3×** faster, zero measured accuracy loss).
- **Paraphrased ticket leakage (`HCLTech`)** — Discovered **37%** paraphrased duplicates inflating naive accuracy by **+13 pts** (**41% → 54%**) → enforced grouped cross-validation on deduplicated clusters.

---

### Open Source & Honors

| Contribution | Area | Summary |
| :--- | :--- | :--- |
| [**Intugle/data-tools #155**](https://github.com/Intugle/data-tools/pull/155) | `Python` `SQLite` | Merged full SQLite adapter (SQL execution, DataFrame conversion, profiling, table creation) with tests · **#2 Sprint Contributor** (Nov 2025). |
| [**quinn-rs/quinn #2423**](https://github.com/quinn-rs/quinn/pull/2423) | `Rust` `QUIC` | Fixed 32-bit (`i386`) Debian CI duration rounding failure in `connection::pacing` tests (`±1 ns` tolerance). |
| [**CodeGraphContext #449**](https://github.com/CodeGraphContext/CodeGraphContext/pull/449) | `MCP` `Python` | Added Windows runtime guard for FalkorDB and fixed conditional dependency packaging. |
| [**im-anishraj/arnio #1033**](https://github.com/im-anishraj/arnio/pull/1033) · [**#341**](https://github.com/im-anishraj/arnio/pull/341) | `C++` `Python` `Arrow` | Added Apache Arrow API & dtype detection (`#1033`) and made the custom pipeline step registry thread-safe (`#341`). |

> **Honors:** Amazon ML Challenge 2026 (`Top 1000 Team`) &nbsp;·&nbsp; HackData 2025 (`Top 5 Finalist`, Shiv Nadar University)

---

### Stack

| Track | Tools & Methods |
| :--- | :--- |
| **Research** | Sparse Autoencoders, Causal Feature Ablation, JEPA / EMA Targets, Optical Flow (RAFT), LoRA Distillation, Quantization, Scaffold & Grouped CV |
| **LLMs & Agents** | LangGraph, LangChain, Multi-Agent Systems, Tool Calling, Structured Outputs, Hybrid RAG & RRF, Cross-Encoder Reranking, Guardrails, Ollama |
| **ML** | PyTorch, Hugging Face Transformers, scikit-learn, FAISS, Computer Vision, NumPy, pandas |
| **Systems** | Python, TypeScript, SQL, C++, FastAPI, PostgreSQL, Next.js, Node.js, Docker, Linux, pytest, GitHub Actions |

---

<p align="center">
  <sub>Interactive dossiers, satellite wind comparisons, and full technical briefs → <a href="https://yashvardhansinghchauhan-steel.vercel.app">yashvardhansinghchauhan-steel.vercel.app</a></sub>
</p>
