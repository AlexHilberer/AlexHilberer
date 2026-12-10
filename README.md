# Hey, I'm Alex 👋

I build **data & AI systems**, with a focus on data platforms, MLOps, agentic systems, and open-source infrastructure.

A lot of my side projects start with a question like:

> "Could I run the whole thing myself?"

...and occasionally get slightly out of hand.

### Things I'm currently exploring

🏗️ **Data platforms** with Spark, Iceberg, Airflow, Trino, semantic layers, and the infrastructure around them

🤖 **AI systems** such as agents, MCP, governed access to enterprise data, and the less glamorous parts between the LLM and production

⚙️ **MLOps** from deployment and monitoring to retraining, explainability, and reproducible ML workflows

🏠 **Self-hosting**, because running a dozen containers locally is apparently a hobby

☁️ **Cloud & IaC**, particularly Microsoft Azure, Fabric, and Terraform

## A few projects

### [Homelab](https://hilberer.dev/homelab/)

A single server that runs DNS, a reverse proxy with real certificates, single sign-on, one shared PostgreSQL, a job scheduler, and a deployment pipeline. Everything is configuration in Git, and each infrastructure component has its own public repository.

### [On-Prem Data Lakehouse](https://github.com/AlexHilberer/On-Prem-Data-Lakehouse)

A single-host lakehouse with Spark, Iceberg, Airflow, Trino, Ranger, Cube, and Superset.

Built to explore what an enterprise-shaped data platform looks like when you have to own the whole stack, including identity, authorization, data quality, and operations.

### [On-Prem Agentic BI](https://github.com/AlexHilberer/On-Prem-AgenticBI)

A self-hosted AI chat environment for querying governed business data.

The interesting part isn't the chat UI. It's propagating identity and permissions through the agent → MCP → semantic-layer path without quietly giving the agent access to everything.

### [On-Prem MLOps](https://github.com/AlexHilberer/On-Prem-Machine-Learning-Operations)

A full ML lifecycle for a classification problem, covering training, tracking, inference, monitoring, drift detection, explainability, retraining, and challenger comparison.

### Self-developed

#### [CertPrepper](https://github.com/AlexHilberer/CredPrepper)

A certification exam trainer that covers the whole path from a PDF dump to a verified, searchable question. It offers practice and timed mock exams for learners, and agentic pipelines plus an MCP server that keep the question bank correct. Django, React, and PostgreSQL, self-hosted.

#### [Expense Tracker](https://github.com/AlexHilberer/Expense-Tracker)

A self-hosted purchase history built from receipt photos and PDFs. Every receipt is read line by line by an agentic pipeline, checked for arithmetic consistency, and turned into a spending dashboard with price history per product. FastAPI, React, and PostgreSQL.

---

By day, I'm a **BI & Data Science Consultant** in Germany.

I have an **M.Sc. in Artificial Intelligence & Data Science**, and I'm generally curious about the point where data engineering, ML, and infrastructure stop being separate topics.

Along the way I've also picked up a handful of cloud and ML certifications, details on [my site](https://hilberer.dev) if you're curious.
