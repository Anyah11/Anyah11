# Hi, I'm Kelechi

Computer Science student at the **University of Lethbridge** (expected May 2027, available June 2027 · U.S. work-authorized) and **AWS Certified Solutions Architect – Associate**. I build production cloud systems, privacy-first **AI/RAG workflows**, and observable infrastructure in **Python and Go**—and I teach Linux and Docker to 50+ learners.

## Featured Projects

### Local Generative AI RAG Engine (`lpirg-rag`)
A privacy-first retrieval-augmented generation pipeline indexing 35 structured records using `nomic-embed-text` embeddings, cosine-similarity retrieval, and a local `qwen3:4b` LLM served via Ollama—zero external API exposure. Includes hybrid static/API search, structured JSON parsing, and reproducible setup docs.  
`Python` · `Ollama` · `NumPy` · `RAG` · `Git`

### Production Platform & SRE Reference Platform (`sre-demo-api`)
An end-to-end platform on AWS. Terraform provisions a multi-AZ VPC and an EKS cluster, a GitHub Actions pipeline builds a Go service and deploys it using short-lived **OIDC credentials** (no stored AWS keys), and Prometheus and Grafana monitor it. Tested by injecting 5xx errors: the alert fired ~1 minute 20 seconds after traffic began. Includes architecture decision records (ADRs), a challenges log, and an incident-simulation write-up.  
`Terraform` · `AWS EKS` · `GitHub Actions` · `OIDC` · `Go` · `Docker` · `Prometheus` · `Grafana`

### GitHub Actions to AWS with OIDC
A CI/CD workflow authenticating to AWS with short-lived OIDC tokens instead of stored access keys. The IAM role's trust policy is scoped to one repo and branch, and the README documents debugging a failed `AssumeRoleWithWebIdentity` call by decoding JWT token claims.  
`GitHub Actions` · `AWS IAM` · `STS` · `OIDC` · `SSM`

### AWS VPC with Terraform Remote State
Multi-environment AWS VPC defined in modular Terraform with encrypted S3 remote state and DynamoDB state locking (tested with concurrent applies).  
`Terraform` · `AWS` · `VPC` · `S3` · `DynamoDB`

### More repositories
- `api-cloud-automation` · `pig-farm-manager` · `king-county-housing`

## Experience

**Web & Systems Developer (Applied AI Placement)** — LPIRG, Lethbridge, AB *(Oct. 2026 – Present)*  
Own production web infrastructure, deployment workflows, and releases for *Roots of Growth*; completing a for-credit applied AI studies placement tied to this work and writing handoff docs for future maintainers.

**Systems & Operations Research Assistant** — Applied AI for Digital Transformations Lab *(Jan. 2026 – Present)*  
Administer remote Linux compute servers for concurrent applied AI workloads; built Python and Bash CPU/GPU and storage monitoring and runbooks to catch bottlenecks before jobs fail.

**Backend & Database Infrastructure Assistant** — University Research Lab *(Jan. 2026 – Apr. 2026)*  
Built a FastAPI, SQLAlchemy, and PostgreSQL video-annotation backend for deep learning research; cut read/write latency by **45%** by migrating flat JSON files to a normalized, indexed schema.

**Technical Solutions & Systems Instructor** — Settle Ease Canada *(Jan. 2025 – Present)*  
Taught **50+ learners** Linux, Bash, Python automation, and TLS/network diagnostics; provisioned containerized Docker labs that lifted completion rates by **25%**. Also teach with **AIRI Foundation** and co-instruct a Saturday Python class for children.

## Education & Certifications

- **University of Lethbridge** — B.Sc. in Computer Science *(Expected May 2027 · GPA: 3.47)*
  - *Code reviewer recommendation system (CPSC 4210, group project):* OpenStack MSR 2016 dataset
  - *House price prediction (DASC 4850):* Ridge regression on the King County housing dataset
- **AWS Certified Solutions Architect – Associate (SAA-C03)**

## Tech Stack

- **Languages & Data:** Python, Go, Java, C++, SQL, Bash, PostgreSQL, SQLAlchemy, NumPy, FastAPI
- **Applied AI & LLM Workflows:** RAG, Local LLM Serving (Ollama), Embeddings, Cosine-Similarity Retrieval, Structured JSON Parsing
- **Cloud & Security:** AWS (EKS, EC2, S3, VPC, IAM, STS, SSM, KMS, CloudWatch), Terraform, HashiCorp Vault, Ansible, Docker, Kubernetes, Helm, GitHub Actions (OIDC), Jenkins
- **Observability & Ops:** Prometheus, Grafana, Datadog, Root-Cause Analysis, Incident Simulation, ADRs, Runbooks

## Connect

- LinkedIn: `linkedin.com/in/kcee`