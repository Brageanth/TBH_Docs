# ⚙️ Tech Stack

This document outlines the technologies chosen to power **Truth Behind Headlines**.  
The stack is designed to balance **scalability, developer efficiency, offline-first capabilities, and strong AI/ML integration**.

---

## 🖥️ Frontend

- **[Next.js](https://nextjs.org/)** → Enables **Server-Side Rendering (SSR)** for SEO optimization and fast page loads.
- **[Tailwind CSS](https://tailwindcss.com/)** → Utility-first framework to accelerate UI development while maintaining a clean and consistent design system.
- **[WatermelonDB](https://nozbe.github.io/WatermelonDB/)** → Provides **offline-first support** with local caching and synchronization when network is available.

---

## ⚙️ Backend

- **[Node.js](https://nodejs.org/)** → Core backend services and microservices written in JavaScript/TypeScript for consistency across stack.
- **[Python](https://www.python.org/)** → Used for advanced microservices, specifically those handling **AI/ML tasks** that require optimized performance and rich ecosystem support.
- **[PostgreSQL](https://www.postgresql.org/)** → Primary relational database, chosen for reliability, advanced query support, and strong integration with both Node.js and Python services.

---

## 🤖 AI & Machine Learning

- **[LLaMA 3 8B](https://ollama.com/)** (Meta via Ollama) → Best balance between quality and speed, good reasoning for factual summarization, can run on consumer GPUs or locally with Ollama.
- **[LangChain](https://www.langchain.com/)** → Modular framework to build prompt pipelines, easy to add summarization and fact-checking steps.
- **[LlamaIndex (GPT Index)](https://www.llamaindex.ai/)** → Specialized for document ingestion and structured queries, useful for separating confirmed vs. doubtful information.

---

## 📰 News Sources

- **[NewsAPI.ai](https://newsapi.ai/)** – Global news coverage
- **[WorldNewsAPI](https://worldnewsapi.com/)** – Colombian news coverage

---

## ☁️ Infrastructure & Deployment

- **[AWS](https://aws.amazon.com/)** → Cloud provider of choice, leveraging:
  - **CDK (Cloud Development Kit)** to define infrastructure as code and demonstrate expertise in AWS.
  - Scalable services for compute, storage, and networking.
- **[Docker](https://www.docker.com/)** → Containerization for consistent development and simplified deployment across environments.
- **CI/CD Pipelines** → Automated deployments triggered on pushes to specific branches, ensuring rapid and reliable delivery.

---

## 🧪 Testing & Quality

- **[Jest](https://jestjs.io/)** → Unit testing framework to validate business logic and ensure code reliability.
- **Linting & Prettier** → For code quality and consistent formatting across the project.

---

## 🛠️ Developer Experience

- **GitHub** → Source control and collaboration.
- **GitHub Actions** → CI/CD workflows, testing, and build pipelines.
- **TickTick** → Project management, task tracking, and roadmap visibility.

---

## 🚀 Why This Stack?

- **Consistency:** Node.js for general backend tasks keeps the stack unified, while Python is used where it shines most — AI and ML.
- **Performance:** Next.js with SSR ensures great SEO and user experience.
- **Resilience:** WatermelonDB + PostgreSQL allows seamless offline-first support.
- **Scalability:** AWS + Docker + CDK provides enterprise-grade cloud infrastructure with infrastructure-as-code best practices.
- **Maintainability:** Automated CI/CD pipelines and testing ensure a stable development cycle.
