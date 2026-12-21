<h1 align="center">Akshat Karani</h1>

<p align="center">
  Senior Applied AI Engineer at <a href="https://needl.ai">Needl.ai</a> &middot; Mumbai<br>
  <sub>AI agents &middot; evals &middot; LLM infrastructure &middot; search</sub>
</p>

<p align="center">
  <a href="https://akshatkarani.github.io"><img alt="Website" src="https://img.shields.io/badge/website-akshatkarani.github.io-2b59c3?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/akshat-karani"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-akshat--karani-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://x.com/akshatkarani"><img alt="X" src="https://img.shields.io/badge/X-akshatkarani-000000?style=flat-square&logo=x&logoColor=white"></a>
  <a href="mailto:akshatkarani@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-akshatkarani%40gmail.com-555555?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

I build and own the agent platform and the LLM layer at **Needl.ai**, which runs AI agents over financial and enterprise data. I've spent five years at Needl: data connectors first, then search and retrieval, and now production LLM agents. They usually answer research chat in under a minute and run due-diligence reports that take 10 to 20 minutes. I studied Computer Science and Engineering at IIT Dharwad.

## What I build

- **Agent harness:** each agent is a YAML config over a shared tool registry, with skills that load business context only when needed and budgets that stop runaway tool calls. Citations point to checked quotes, and every run is traced in Langfuse.
- **LLM gateway:** one typed interface over OpenAI, Azure OpenAI, Gemini and Claude that Needl's services call through, with fallback chains, retry classification and per-call cost tracking.
- **RAG answer engine:** main engineer until mid-2025. It served 27,000 users at a Big Four firm, and I added multi-step search that plans parallel tool calls.
- **Search and relevance:** Elasticsearch over terabytes of filings, earnings calls and regulator data, and fine-tuned cross-encoder rerankers that decide which passages reach the LLM.
- **Text-to-SQL agents** over PostgreSQL and Snowflake, secured in layers: an LLM input guard, read-only checks and table allow-lists. The first went live for a customer 8 weeks after kick-off and cut their manual reporting by over 70%.
- **Evals:** pre-release regression gates for agent changes, graded by an LLM rubric and rule-based checks. Customer-reported failures become test cases.
- **Coding agents for the team:** a headless Claude Code agent that triages production alerts every day, and shared skills for deploys and debugging agent runs.

Most of this lives in Needl's private org, on my work account [aks-71](https://github.com/aks-71).

## Stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="Langfuse" src="https://img.shields.io/badge/Langfuse-000000?style=flat-square">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square">
</p>

## Open source

- **Google Summer of Code 2019, [coala](https://github.com/coala/coala):** reworked the action system so analysis plugins can define their own fixes and offer alternative patches. [Final report](https://github.com/coala/projects/blob/master/_reports/akshatkarani.md) and an [eight-part log](https://akshatkarani.github.io/#writing).
