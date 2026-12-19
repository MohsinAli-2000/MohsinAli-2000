<h1 align="center">Hi, I'm Mohsin Ali 👋</h1>

<h3 align="center">Full-Stack & Applied AI Engineer</h3>

<p align="center">
  Next.js · React · TypeScript · Node.js · Python &nbsp;|&nbsp; RAG, LLM Apps & MCP Servers &nbsp;|&nbsp; AWS · PostgreSQL · pgvector
</p>

<p align="center">
  <a href="https://mohsinalidev.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-mohsinalidev.vercel.app-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/mohsinali77">
    <img src="https://img.shields.io/badge/LinkedIn-Mohsin_Ali-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:mohsinalideveloper474@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://mohsinalidev.vercel.app/cv">
    <img src="https://img.shields.io/badge/Résumé-View_CV-2563EB?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/📍_Pakistan-Remote_Worldwide-374151?style=flat-square" alt="Location" />
  <img src="https://img.shields.io/badge/🟢_Open_to-Full--time_&_Freelance-16A34A?style=flat-square" alt="Open to work" />
</p>

---

## 🧑‍💻 About Me

I'm a **Full-Stack and Applied AI Engineer** who builds modern web platforms and connects them to **production-grade AI systems**.

- 🌐 I build responsive applications with **Next.js, React and TypeScript**
- ⚙️ I design scalable APIs and services in **Node.js and Python (FastAPI)**
- 🤖 I engineer **RAG pipelines, LLM apps and MCP servers** backed by **PostgreSQL + pgvector**, with evaluation and guardrails
- ☁️ I ship end-to-end with **Docker, GitHub Actions, AWS and Vercel**, with security (OWASP) built in from day one

> I care about the whole lifecycle — requirements, architecture, data model, APIs, AI, access control, deployment and monitoring — and about choosing the right tool for the problem, not the trendiest one.

---

## 💼 Experience

| Role | Company | Period |
| --- | --- | --- |
| **Full-Stack Developer** | Vizz Web Solutions · Islamabad | Jul 2024 – Present |
| **MERN Stack Intern** | Eziline Software House · Remote | May 2024 – Jul 2024 |

- **Vizz Web Solutions** — designing and shipping web platforms and AI features for startups and small teams, from first prototype to production.
- **Eziline Software House** — built dashboards, REST APIs and integrations for e-commerce and SaaS client products.

---

## 🚀 Featured Projects

### 🧠 AI Knowledge Platform &nbsp;·&nbsp; *Applied AI · Live*

A **multi-tenant AI knowledge platform** where teams upload documents and ask questions about them. Answers stream in with **source citations** and draw **only on documents each user is allowed to see**.

<p>
  <a href="https://ai-powered-workspace.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-2563EB?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>
  <a href="https://github.com/MohsinAli-2000/AI-Powered-Workspace"><img src="https://img.shields.io/badge/Source_Code-181717?style=flat-square&logo=github&logoColor=white" alt="Source code" /></a>
  <a href="https://mohsinalidev.vercel.app/projects/ai-knowledge-platform"><img src="https://img.shields.io/badge/Case_Study-111827?style=flat-square&logo=readthedocs&logoColor=white" alt="Case study" /></a>
</p>

**Highlights**

- 🏢 Isolated multi-tenant workspaces with members, roles, projects and groups
- 🔐 Organization, project, group, role, user and document-level access control (`ALLOW / DENY` with deny precedence), enforced in the backend
- 📄 Async document + image processing with **RabbitMQ** workers and **multimodal AI (vision/OCR)**
- 🔎 Semantic retrieval with **pgvector**, grounded answers with **citations**, streamed over **SSE**
- 📝 Conversation history, audit logging, rate limiting and JWT rotation

```mermaid
flowchart LR
    U([👤 User]) --> FE["Next.js · React<br/>TypeScript · Tailwind"]
    FE --> API["Node.js · Express<br/>REST API · Auth · RBAC"]
    API --> DB[("PostgreSQL<br/>+ pgvector")]
    API --> S3[("Object Storage<br/>S3")]
    API --> MQ{{"RabbitMQ<br/>Background Jobs"}}
    MQ --> AI["Python · FastAPI<br/>AI Worker"]
    AI --> EMB["Embeddings<br/>+ Retrieval"]
    AI --> LLM["Gemini / LLM<br/>+ Vision"]
    EMB --> DB
```

<details>
<summary><b>RAG pipeline</b></summary>

```mermaid
flowchart LR
    A[Document] --> B[Extraction / Vision] --> C[Normalization] --> D[Chunking] --> E[Embeddings] --> F[(pgvector)]
    Q[User Query] --> G[Similarity Search] --> H[Access-Controlled Retrieval] --> I[Context Building] --> J[LLM] --> K[Grounded Answer + Sources]
    F --> G
```

</details>

`Multi-Tenancy` `RBAC` `RAG` `Vector Search` `Multimodal AI` `SSE Streaming` `RabbitMQ` `Docker` `CI/CD` `AWS`

---

### 🔌 MCP Server for AI Assistants &nbsp;·&nbsp; *Applied AI*

A **Model Context Protocol server** that lets AI assistants search a manufacturer's live catalogue, stock and dealers, and send enquiries through the website's own lead flow once the shopper confirms.

<a href="https://mohsinalidev.vercel.app/projects/mcp-server-ai-assistants"><img src="https://img.shields.io/badge/Case_Study-111827?style=flat-square&logo=readthedocs&logoColor=white" alt="Case study" /></a> <img src="https://img.shields.io/badge/Private_Repository-6B7280?style=flat-square&logo=github&logoColor=white" alt="Private repository" />

`MCP` `TypeScript` `Node.js` `Express` `AWS` `LLM Integration` `Prompt & Output Design`

---

### 🔍 AI Research Agent &nbsp;·&nbsp; *Applied AI*

A research assistant that searches the web, reads a leading source, writes a structured report and then **reviews its own work** — four specialised steps built with **LangChain** and **Google Gemini**.

<a href="https://github.com/MohsinAli-2000/research-agent"><img src="https://img.shields.io/badge/Source_Code-181717?style=flat-square&logo=github&logoColor=white" alt="Source code" /></a> <a href="https://mohsinalidev.vercel.app/projects/ai-research-agent"><img src="https://img.shields.io/badge/Case_Study-111827?style=flat-square&logo=readthedocs&logoColor=white" alt="Case study" /></a>

`Python` `LangChain` `Gemini` `Agents` `Self-Review`

---

### 🗂️ Portfolio CMS & Lead Inbox &nbsp;·&nbsp; *Full-Stack Web*

My portfolio: a fast public site with a private admin area for content, media and enquiries — built with production-level security to run on free-tier services.

<a href="https://mohsinalidev.vercel.app/"><img src="https://img.shields.io/badge/Live_Site-2563EB?style=flat-square&logo=vercel&logoColor=white" alt="Live site" /></a> <a href="https://mohsinalidev.vercel.app/projects/portfolio-cms"><img src="https://img.shields.io/badge/Case_Study-111827?style=flat-square&logo=readthedocs&logoColor=white" alt="Case study" /></a>

`Next.js` `React` `TypeScript` `Node.js` `PostgreSQL` `Drizzle ORM`

<p align="center"><a href="https://mohsinalidev.vercel.app/projects"><b>→ See all projects on my portfolio</b></a></p>

---

## 🛠️ Tech Stack

### 🌐 Frontend
<p>
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,nextjs,tailwind,threejs&perline=8" alt="Frontend technologies" />
</p>

`React` · `Next.js (App Router)` · `TypeScript` · `Tailwind CSS` · `Three.js / WebGL` · `Motion & GSAP` · `shadcn/ui` · `Zustand` · `React Query`

### ⚙️ Backend & Data
<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,python,fastapi,graphql,postgres,mongodb,rabbitmq&perline=8" alt="Backend and data technologies" />
</p>

![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black)
![pgvector](https://img.shields.io/badge/pgvector-Vector_Search-336791?style=for-the-badge&logo=postgresql&logoColor=white)

`REST & GraphQL` · `Auth & JWT` · `RBAC` · `Validation` · `Rate Limiting` · `Background Jobs` · `SSE` · `Relational Modeling` · `Indexes & Transactions` · `HNSW`

### 🤖 Applied AI
<p>
  <img src="https://skillicons.dev/icons?i=python&perline=1" alt="Python" />
</p>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-7C3AED?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-Retrieval_Augmented_Generation-7C3AED?style=for-the-badge)

`LLM Integration` · `RAG & Vector Search` · `Embeddings` · `Prompt & Output Design` · `Evaluation & Guardrails` · `Agents` · `Multimodal / Vision` · `Citations & Provenance` · `Provider Abstraction`

### ☁️ Cloud & Delivery
<p>
  <img src="https://skillicons.dev/icons?i=aws,docker,githubactions,vercel,linux,nginx,terraform,ansible&perline=8" alt="Cloud and DevOps technologies" />
</p>

`AWS` · `Docker & Compose` · `GitHub Actions CI/CD` · `Vercel` · `Linux` · `Nginx / Caddy` · `HTTPS` · `Web Security (OWASP)` · `Infrastructure as Code`

### 🧰 Tools
<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode,postman&perline=4" alt="Developer tools" />
</p>

![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)

---

## 🏗️ What I Bring

<table>
  <tr>
    <td valign="top" width="33%">
      <h4>🔐 Security & Access</h4>
      <ul>
        <li>Multi-tenant data isolation</li>
        <li>JWT auth with token rotation</li>
        <li>RBAC + document-level permissions</li>
        <li>Backend-enforced authorization</li>
        <li>Rate limiting & audit logs</li>
        <li>OWASP-minded APIs</li>
      </ul>
    </td>
    <td valign="top" width="33%">
      <h4>🧩 System Design</h4>
      <ul>
        <li>Modular monolith backends</li>
        <li>Service-oriented AI layer</li>
        <li>Producer/consumer queues, retries, DLQs</li>
        <li>Object storage & vector retrieval</li>
        <li>Clear API/service boundaries</li>
        <li>Containerized cloud deployment</li>
      </ul>
    </td>
    <td valign="top" width="33%">
      <h4>🤖 Production AI</h4>
      <ul>
        <li>Grounded, access-aware RAG</li>
        <li>Embedding pipelines</li>
        <li>Multimodal document processing</li>
        <li>Streaming responses with sources</li>
        <li>Evaluation & guardrails</li>
        <li>Local-to-cloud model switching</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🏅 Certifications

- **Google AI Professional Certificate** — Google *(2026)*
- **Django Application Development with SQL and Databases** — IBM *(2026)*
- **Developing AI Applications with Python and Flask** — IBM *(2026)*
- **Python for Data Science, AI and Development** — IBM *(2026)*
- **Introduction to HTML, CSS & JavaScript** — IBM *(2026)*

<sub>Full list on my <a href="https://mohsinalidev.vercel.app/credentials">portfolio</a>.</sub>

---

## 🎯 Currently Focused On

`AI Agents & MCP` · `RAG Evaluation` · `Distributed & Async Systems` · `System Design & Scalability` · `AWS & Infrastructure as Code` · `Observability & Reliability`

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.shion.dev/api?username=MohsinAli-2000&theme=dark&hide_border=false&include_all_commits=false&count_private=false" alt="Mohsin Ali's GitHub statistics" />
  <img height="170" src="https://github-readme-stats.shion.dev/api/top-langs/?username=MohsinAli-2000&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact" alt="Top languages" />
</p>

<h3 align="center">🔥 Contribution Streak</h3>

<p align="center">
  <img src="./profile/streak.svg" alt="Mohsin Ali's GitHub contribution streak" width="500" />
</p>

<h3 align="center">🐍 Contribution Activity</h3>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MohsinAli-2000/MohsinAli-2000/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MohsinAli-2000/MohsinAli-2000/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/MohsinAli-2000/MohsinAli-2000/output/github-contribution-grid-snake.svg" alt="GitHub contribution snake animation" />
  </picture>
</p>

---

## 🤝 Let's Connect

I'm **open to full-time roles and freelance projects** — remote worldwide. If you're building something with AI, web platforms or backend systems, I'd love to hear about it.

<p align="center">
  <a href="https://mohsinalidev.vercel.app/contact"><img src="https://img.shields.io/badge/Start_a_Conversation-111827?style=for-the-badge&logo=minutemailer&logoColor=white" alt="Contact" /></a>
  <a href="https://linkedin.com/in/mohsinali77"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mohsinalideveloper474@gmail.com"><img src="https://img.shields.io/badge/Email-mohsinalideveloper474@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=MohsinAli-2000&icon=0&color=0" alt="Profile views" />
</p>

<p align="center"><i>Building software that works in production — not just in tutorials.</i></p>
