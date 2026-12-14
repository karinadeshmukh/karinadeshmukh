<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,18,24&height=180&section=header&text=Karina%20Deshmukh&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Backend%20Engineer%20%C2%B7%20AI%20Systems%20%C2%B7%20Spring%20Boot&descSize=16&descAlignY=60" width="100%" alt="Karina Deshmukh header"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=F48FB1&center=true&vCenter=true&width=560&lines=Building+reliable+backend+systems;Shipping+LLM-powered+developer+tools;Multi-tenant+%C2%B7+Secure+%C2%B7+Observable)](https://github.com/karinadeshmukh)

[![Portfolio](https://img.shields.io/badge/Portfolio-F48FB1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://karinadeshmukh.github.io/Portfolio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-C792EA?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/karina-deshmukh)
[![Email](https://img.shields.io/badge/Email-F48FB1?style=for-the-badge&logo=gmail&logoColor=white)](mailto:karinavd294@gmail.com)

</div>

---

## 👋 About

Hi, I'm Karina, a final-stage B.Tech Computer Science student at **MIT ADT University, Pune** (CGPA **8.37/10**). I like understanding how things work under the hood, from API gateways and rate limiters to LLM-powered applications, and building them the way production systems are built: secure, observable and resilient.

- ☕ **Backend first:** Java, Spring Boot, clean architecture
- 🤖 **AI infrastructure:** LLM gateways, semantic caching, provider fallback
- 🛡️ **Reliability:** rate limiting, circuit breakers, metrics and dashboards
- 🌱 **Next up:** distributed systems, cloud infrastructure, open source

---

## 🛠️ Tech Stack

**Languages**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

**Backend & APIs**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Cloud Gateway](https://img.shields.io/badge/Spring_Cloud_Gateway-6DB33F?style=flat-square&logo=spring&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![REST](https://img.shields.io/badge/REST_APIs-F48FB1?style=flat-square)

**Frontend**
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Auth.js](https://img.shields.io/badge/Auth.js-C792EA?style=flat-square&logo=auth0&logoColor=white)

**Data & Caching**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**AI & ML**
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**DevOps & Reliability**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Resilience4j](https://img.shields.io/badge/Resilience4j-F48FB1?style=flat-square)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 🚀 Featured Projects

### 🌸 LLM Gateway: Multi-Tenant AI Governance Platform
> A centralized gateway for managing LLM usage, tenant quotas and model reliability.

| | |
|---|---|
| **Security** | Hashed API keys, per-tenant isolation (Spring Security) |
| **Rate limiting** | Redis token bucket, 60 req/min |
| **Cost control** | Monthly token budgets with real-time metering |
| **Semantic caching** | pgvector-backed, **35% hit rate** across 200 test prompts |
| **Resilience** | Resilience4j circuit breakers, retries, timeouts, model fallback |
| **Observability** | Micrometer → Prometheus → Grafana |

`Java` `Spring Boot` `Spring Cloud Gateway` `Redis` `PostgreSQL` `pgvector` `Docker`

---

### 🎀 PR Risk Analyzer: AI-Powered Code Review
> Automatically reviews GitHub pull requests and scores them for risk.

- Integrates the **GitHub REST API and webhooks**
- Analyzes security vulnerabilities, code quality and potential bugs
- Produces a **0–100 risk score** with four severity levels (Critical, High, Medium, Low)
- Generates AI review comments with recommended fixes
- Caches results in Redis by **commit SHA** to skip repeat analysis

`Java` `Spring Boot` `Spring AI` `Gemini API` `PostgreSQL` `Redis` `Docker`

---

### 🦋 AutoRecruit AI: Multi-Tenant Recruitment Platform
> An applicant tracking system with AI-assisted candidate matching.

- Multi-tenant architecture with role-based access control
- PDF and DOCX resume parsing via a FastAPI service
- Hybrid **TF-IDF + MiniLM** cosine-similarity ranking, about **82 ms per request** across 8 test resumes
- Three-provider LLM layer with automatic fallback
- Eight-stage hiring pipeline with four auto-graded quizzes

`Next.js` `TypeScript` `MongoDB` `Auth.js` `Python` `FastAPI` `Sentence Transformers` `Docker`

---

## 📜 Certifications

| Certification | Issuer |
|---|---|
| 🏅 Generative AI Leader | Google Cloud |
| 🤖 Google AI Essentials | Google |
| 🐳 Introduction to Containers with Docker | IBM |
| ☕ Java Programming Fundamentals | IBM |

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=karinadeshmukh&show_icons=true&theme=omni&hide_border=true&bg_color=0D1117&title_color=F48FB1&icon_color=C792EA&text_color=E6EDF3" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=karinadeshmukh&layout=compact&theme=omni&hide_border=true&bg_color=0D1117&title_color=F48FB1&text_color=E6EDF3" alt="Top languages"/>

<img width="90%" src="https://streak-stats.demolab.com?user=karinadeshmukh&theme=omni&hide_border=true&background=0D1117&ring=F48FB1&fire=C792EA&currStreakLabel=F48FB1" alt="GitHub streak"/>

</div>

---

## 💌 Let's Connect

Open to internships and backend / AI-infrastructure roles, and always happy to talk Spring Boot, system design or LLM tooling.

<div align="center">

[![Email](https://img.shields.io/badge/Email-F48FB1?style=for-the-badge&logo=gmail&logoColor=white)](mailto:karinavd294@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-C792EA?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/karina-deshmukh)
[![Portfolio](https://img.shields.io/badge/Portfolio-F48FB1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://karinadeshmukh.github.io/Portfolio)

*Made with coffee, curiosity and a little bit of pink.* 🎀

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,18,24&height=100&section=footer" width="100%" alt=""/>

</div>
