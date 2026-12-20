<h1 align="center">Hi, I'm Suraj Kumar Sahoo 👋</h1>
<h3 align="center">AI Engineer · Multi-Agent Systems, MCP, RAG & Distributed Backends</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/suraj-kumar-sahoo-59a115171/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/Suraj-729"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

---

### 🧑‍💻 About Me

- 🏢 **Software Developer** at **Nippon Data Systems**, building e-Governance platforms for the **National Informatics Centre (NIC)**
- 🤖 I build **multi-agent AI systems**: gRPC microservices, Model Context Protocol (MCP) tool servers, RAG pipelines and guardrails, deployed on **Google Kubernetes Engine**
- 🌾 Currently working on **SAINET (Smart Agriculture Intelligence Network)**, a natural-language intelligence platform for agriculture officials
- 🎓 B.Tech in Electronics & Telecommunication, **IGIT Sarang** (2021–2025) · Certified Python Developer Associate (CPDA-24)
- 📍 Cuttack / Bhubaneswar, Odisha

---

### 🚀 What I'm Working On

#### 🌾 SAINET: Smart Agriculture Intelligence Network
*Multi-agent AI system on GKE for natural-language queries over agricultural department data*

- Built a **Master Agent** that coordinates specialized **gRPC domain agents** over bidirectional streaming, with separate security-guardrail, embedding and session/memory services
- Built a centralized **MCP server over SSE** with schema-validated, read-only tools so agents cannot generate malformed NoSQL queries
- Used **Qdrant** vector collections for hybrid entity resolution, mapping regional agricultural terms and colloquial crop acronyms before database lookup
- Benchmarked query generation on a **50-query ground-truth suite**: **100% factual correctness (150/150 facts)** at an **11.26 s median latency**
- Added **OpenTelemetry + Jaeger** distributed tracing across GKE pods, cutting root-cause diagnosis time for inter-service RPC failures by **~40%**

#### 🚦 BILLION-EYE: Real-Time Traffic Incident Analytics *(Internship)*
- Node.js / Express / MongoDB ingestion services handling **100k+ daily events** with sub-second latency
- **35% faster** analytics queries through compound indexes and restructured aggregation pipelines; **30% fewer** repeated DB reads through Redis caching

#### 📚 DocumentSeeker: Enterprise Semantic Retrieval (RAG)
- Semantic search over **5,000+ pages** of regulatory documents (512-token recursive chunks, `all-MiniLM-L6-v2`, Qdrant)
- Top-k retrieval with citation grounding at **under 250 ms** search latency

---

### 🛠️ Tech Stack

**AI & LLMs**

![Multi-Agent](https://img.shields.io/badge/Multi--Agent_Systems-6E40C9?style=flat-square)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-FF6F00?style=flat-square)
![AgentScope](https://img.shields.io/badge/AgentScope-4B8BBE?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Backend & Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Data, Cloud & DevOps**

![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Kubernetes](https://img.shields.io/badge/GKE_/_Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Jaeger](https://img.shields.io/badge/Jaeger-66CFE3?style=flat-square&logo=jaeger&logoColor=black)
![GitLab CI](https://img.shields.io/badge/GitLab_CI/CD-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

---

### 📊 GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Suraj-729&theme=default&hide_border=true" alt="GitHub Streak"/>
</p>

---

<p align="center"><i>Open to conversations about agentic AI, RAG and distributed systems. Feel free to reach out on LinkedIn.</i></p>
