<div align="center">

<h1>Sukrat Singh Kushwaha</h1>

<p>
  <b>ML Systems · Data &amp; Query Tooling · Software Reliability</b><br/>
  B.Tech Computer Science &amp; Engineering — IIT (ISM) Dhanbad
</p>

<p>
  <a href="https://www.linkedin.com/in/sukratsingh"><img src="https://img.shields.io/badge/LinkedIn-181717?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:24je0702@iitism.ac.in"><img src="https://img.shields.io/badge/Email-181717?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://pypi.org/project/joinlens/"><img src="https://img.shields.io/badge/PyPI-181717?style=flat-square&logo=pypi&logoColor=white" alt="PyPI"/></a>
  <a href="https://codeforces.com/profile/Sukrat_Singh"><img src="https://img.shields.io/badge/Codeforces-181717?style=flat-square&logo=codeforces&logoColor=white" alt="Codeforces"/></a>
  <a href="https://leetcode.com/u/Sukrat_Singh"><img src="https://img.shields.io/badge/LeetCode-181717?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode"/></a>
</p>

</div>

---

I build from-scratch machine learning internals, deterministic developer tooling, and fault-tolerant inference systems. Most of my work sits at the intersection of **first-principles implementation**, **controlled empirical evaluation**, and **production reliability**.

---

## Featured Engineering Work

### [MicroLM Lab](https://github.com/Sukrat-Singh/microlm-lab) · `PyTorch` `CUDA` `Transformers`
Controlled experimental framework for studying scaling, normalization (`RMSNorm` vs. `LayerNorm`), and training efficiency in decoder-only language models under fixed token budgets.
- Built from raw PyTorch tensor ops and autograd: **causal MHA, RoPE, SwiGLU, weight tying**, and a **2,048-vocab byte-level BPE** tokenizer.
- Evaluated 3 model scales (**0.66M–3.74M params**) across fixed **1,048,576-target** runs on TinyStories, tracking validation cross-entropy, perplexity, gradient norms, throughput, and peak VRAM.
- **Best controlled run (Tesla T4):** `39.04` validation perplexity · `101,572` targets/sec peak throughput.

### [JoinLens](https://github.com/Sukrat-Singh/JoinLens) · [PyPI](https://pypi.org/project/joinlens/) · `Python` `CLI` `Database Systems`
Dependency-free Python CLI (`pip install joinlens`) that predicts CSV join cardinality and catches duplicate-key fan-out **without materializing the join**.
- Computes exact output cardinality for `INNER`, `LEFT`, `RIGHT`, and `FULL OUTER` joins mathematically via key-multiplicity analysis.
- Diagnoses `1:1`, `1:N`, and `M:N` relationships, duplicate keys, missing/unmatched records, and formatting mismatches before expensive pipelines blow up.
- Zero third-party runtime dependencies; verified across multiple Python versions with `pytest`.

### ChaosML *(In Development)* · `AsyncIO` `llama.cpp` `GGUF` `Linux`
Reliability engineering harness for measuring how infrastructure faults degrade local LLM inference performance, stream integrity, and recovery.
- Instruments **TTFT**, inter-event latency, end-to-end throughput, and success rates against OpenAI-compatible `llama.cpp` endpoints (quantized Qwen models).
- Injects synthetic failure modes—connection drops, timeouts, malformed payloads, and missing stream termination markers—alongside CPU calibration and resource monitoring.

---

## Foundations & Applied ML

| Project | Focus | Stack |
| :--- | :--- | :--- |
| [**Minimal Autograd Engine**](https://github.com/Sukrat-Singh/minimal_autograd_engine) | Reverse-mode automatic differentiation over dynamic scalar computation graphs with topological backprop and gradient accumulation. | Python |
| [**Bengio Character LM**](https://github.com/Sukrat-Singh/bengio-char-lm) | Character-level implementation of Bengio et al. (2003) with learned embeddings, context-window batching, and temperature/top-k sampling. | PyTorch, Python |
| **Chat with Research Paper** | RAG pipeline for querying academic PDFs with page-level source citations via semantic vector search. | LangChain, ChromaDB, Hugging Face, Streamlit |

---

## Open Source

Active in cloud-native AI and resilience ecosystems. Only primary ongoing repositories are listed below; all other contributions are tracked live via GitHub search.

- **[KubeEdge Ianvs](https://github.com/kubeedge/ianvs)** — Distributed AI benchmarking and evaluation framework.
- **[Krkn](https://github.com/krkn-chaos/krkn)** — Kubernetes chaos engineering and system resilience testing.

> **Live Contribution Index:**
> [Merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3ASukrat-Singh&type=pullrequests) ·
> [All PRs](https://github.com/search?q=is%3Apr+author%3ASukrat-Singh&type=pullrequests) ·
> [Issues](https://github.com/search?q=is%3Aissue+author%3ASukrat-Singh&type=issues)

---

## Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Python, C++, SQL |
| **ML & Numerics** | PyTorch, NumPy, CUDA, Hugging Face, llama.cpp |
| **Systems & Tooling** | Linux, Docker, Git, AsyncIO, Pytest, ChromaDB |

---

## GitHub Telemetry

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/0-profile-details.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile-summary-card-output/default/0-profile-details.svg" />
    <img alt="Profile Details" src="./profile-summary-card-output/default/0-profile-details.svg" width="100%" />
  </picture>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/1-repos-per-language.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile-summary-card-output/default/1-repos-per-language.svg" />
    <img alt="Top Languages" src="./profile-summary-card-output/default/1-repos-per-language.svg" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile-summary-card-output/default/3-stats.svg" />
    <img alt="GitHub Stats" src="./profile-summary-card-output/default/3-stats.svg" width="49%" />
  </picture>
</div>
