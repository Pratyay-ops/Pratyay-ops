<div align="center">

<img src="./assets/banner.svg" alt="Pratyay Roy — AI Engineer | Forward Deployed Engineer | NCA-AIIO Certified" width="100%" />

<br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pratyoy-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pratyoy/)
[![Medium](https://img.shields.io/badge/Medium-Technical_Blogs-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@royp79549)
[![Email](https://img.shields.io/badge/Email-royp79549%40gmail.com-0E76A8?style=for-the-badge&logo=gmail&logoColor=white)](mailto:royp79549@gmail.com)
[![NVIDIA NCA-AIIO](https://img.shields.io/badge/NVIDIA-NCA--AIIO_Certified-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](http://credential.nvidia.com/29e13f7f-6ae9-4ad0-a506-fa114c5b6ce0)

</div>

---

### 👋 About Me

I'm **Pratyay Roy**, an **AI Engineer & Forward Deployed Engineer** based in **Bengaluru, India** (B.E., Jadavpur University '25).

I build **production multi-agent systems**, debug **GPU inference nondeterminism & self-hosting** on desk-side NVIDIA GB10 workstations, fine-tune **sub-1B document parsing VLMs**, and open-source lean, storage-agnostic tools with minimal dependencies.

- 🔭 **Currently exploring:** Batch-invariant LLM serving, tiered agent memory architectures, and structured document extraction without LLMs.
- ✍️ **Writing:** Deep technical build logs on [Medium (@royp79549)](https://medium.com/@royp79549) — with measured benchmarks and architecture diagrams.
- 💼 **Connect:** [linkedin.com/in/pratyoy](https://www.linkedin.com/in/pratyoy/)
- 🎯 **Outside code:** Artistry · Biking · Reading · Gaming · Music

---

### 🚀 Featured 2026 Open-Source Projects

| Project | What It Does | Key Result / Highlights | Write-Up |
| :--- | :--- | :--- | :--- |
| **[Cyclops-Parse](https://github.com/Pratyay-ops/Cyclops-Parse)** | End-to-end LLM-free PDF & DOCX section-tree parser + Nemotron 3.5 Parse fine-tuning | Hierarchy F1 **0.480 → 0.689**; single pickle-free `model.safetensors`; 73-feature DOCX GBDT + vLLM repetition guard | [Read on Medium](https://medium.com/@royp79549/beyond-single-page-ocr-building-cyclops-parse-to-turn-pdfs-and-docx-into-real-section-trees-f6dde1813a25) |
| **[Nvidia-nemotron-Parse-2.0-inference-setup](https://github.com/Pratyay-ops/Nvidia-nemotron-Parse-2.0-inference-setup)** | Drop-in Azure AI Document Intelligence v4.0 API backed by Nemotron Parse 2.0 & 3.5 | Verified unchanged with Microsoft's Python SDK; 24h idle unload (**18s warm restart**); dual rotating keys; zero SSRF | [Read on Medium](https://medium.com/@royp79549/i-replaced-azure-document-intelligence-with-a-self-hosted-gb10-box-without-changing-a-single-line-8bdfdf7adea5) |
| **[Inkling-2-mini-inference-setup](https://github.com/Pratyay-ops/Inkling-2-mini-inference-setup)** | Hardened OpenAI-compatible vLLM stack for Thinking Machines' Inkling 2 Mini (looped MoE) | **317.9 tok/s at C32** with DSpark MTP; idle KV reaper (**49.5 → 21.7 GiB**); closes unauthenticated `/invocations` | [Read on Medium](https://medium.com/@royp79549/self-hosting-inkling-2-mini-on-a-single-gb10-box-production-hardened-not-just-it-runs-6d723658e011) |
| **[deterministic_llm_poc](https://github.com/Pratyay-ops/deterministic_llm_poc)** | GB10 reproduction & stress test of *Defeating Nondeterminism in LLM Inference* | **172/200 → 1/200** (Qwen3-8B) & **89/100 → 1/100** (30B MoE); **2,400/2,400** bitwise identical at zero speed cost | [Read on Medium](https://medium.com/@royp79549/i-tested-temperature-0-on-a-local-gb10-and-got-172-different-answers-out-of-200-37224a96b381) |
| **[AgentMem](https://github.com/Pratyay-ops/AgentMem)** | Storage-agnostic CoALA tiered memory library (semantic + episodic) for LLM agents | **Single dependency (`pydantic`)**; exact-term-before-kNN; raw-ID write guards; Postgres, MongoDB & OpenSearch adapters | [Read on Medium](https://medium.com/@royp79549/i-stopped-letting-my-ai-agents-just-embed-everything-so-i-built-agentmem-e15e5ce455a1) |
| **[FXM](https://github.com/Pratyay-ops/FXM)** | Local-first open-source music player for Web, Desktop & Android | Zero tracking servers; YouTube Music + Internet Archive; client-side transcoding; sandboxed plugins & Gist sync | — |

---

### ✍️ Technical Writing on Medium

- [I Stopped Letting My AI Agents “Just Embed Everything” — So I Built AgentMem](https://medium.com/@royp79549/i-stopped-letting-my-ai-agents-just-embed-everything-so-i-built-agentmem-e15e5ce455a1)
- [I Tested Temperature 0 on a Local GB10 — and Got 172 Different Answers Out of 200](https://medium.com/@royp79549/i-tested-temperature-0-on-a-local-gb10-and-got-172-different-answers-out-of-200-37224a96b381)
- [Beyond Single-Page OCR: Building Cyclops Parse to Turn PDFs and DOCX Into Real Section Trees](https://medium.com/@royp79549/beyond-single-page-ocr-building-cyclops-parse-to-turn-pdfs-and-docx-into-real-section-trees-f6dde1813a25)
- [I Replaced Azure Document Intelligence With a Self-Hosted GB10 Box — Without Changing a Single Line of Client Code](https://medium.com/@royp79549/i-replaced-azure-document-intelligence-with-a-self-hosted-gb10-box-without-changing-a-single-line-8bdfdf7adea5)
- [Self-Hosting Inkling 2 Mini on a Single GB10 Box — Production-Hardened, Not Just “It Runs”](https://medium.com/@royp79549/self-hosting-inkling-2-mini-on-a-single-gb10-box-production-hardened-not-just-it-runs-6d723658e011)

---

### 🛠️ Tech Stack

**Agentic AI**
![LangChain](https://img.shields.io/badge/LangChain_v1-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-0E76A8?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-1E293B?style=for-the-badge)
![Pydantic AI](https://img.shields.io/badge/Pydantic_AI-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-0F172A?style=for-the-badge)

**LLMs, Inference & Evals**
![vLLM](https://img.shields.io/badge/vLLM-0E76A8?style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![NVIDIA CUDA](https://img.shields.io/badge/CUDA_&_Triton-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI_/_Anthropic-412991?style=for-the-badge)

**Backend & Databases**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_&_Celery-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Cloud & Infra**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

---

### 🏆 Certifications & Verified Credentials

| Certification | Issuer | Issued | Credential |
| :--- | :--- | :---: | :---: |
| **NVIDIA-Certified Associate: AI Infrastructure & Operations (NCA-AIIO)** | NVIDIA | Oct 2026 | [Verify](http://credential.nvidia.com/29e13f7f-6ae9-4ad0-a506-fa114c5b6ce0) |
| **Google Advanced Data Analytics Specialization** | Google | Nov 2024 | [Verify](https://www.coursera.org/account/accomplishments/specialization/KEYRB3B0QDWN) |
| **Google Business Intelligence Specialization** | Google | Sep 2024 | [Verify](https://www.coursera.org/account/accomplishments/specialization/GP0HFH3NDSXT) |
| **AWS Cloud Practitioner** | Skillsoft *(with ZS)* | Aug 2024 | [Verify](https://skillsoft.digitalbadges.skillsoft.com/b7edebf9-11eb-43ac-9a2c-624a7d5b6ce6) |
| **Advanced Agile Practitioner Certification** | ZS | Aug 2024 | — |
| **Gen AI Immersion Program Analyst+** | ZS | Jul 2024 | — |
| **Python (Basic) Certificate** | HackerRank | Mar 2023 | [Verify](https://www.hackerrank.com/certificates/710509d8c7f2) |

---

### 📊 Contribution Activity

<div align="center">

<img src="https://ghchart.rshah.org/0e76a8/Pratyay-ops" alt="Pratyay-ops GitHub Contribution Chart" width="100%" />

</div>
