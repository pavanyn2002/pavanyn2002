<div align="center">

# Pavan Y N

**DevOps Engineer and Agentic AI Developer** | Bengaluru, India<br/>
Open to DevOps and AI engineering roles

I build self-managed deployment platforms, and LLM agents that answer from real data with tool access, retrieval and evaluation suites.

[![Portfolio](https://img.shields.io/badge/Portfolio-edugeek.in%2Fpavanyn-07080C?style=for-the-badge&logo=googlechrome&logoColor=white)](https://edugeek.in/pavanyn)
[![Resume](https://img.shields.io/badge/Resume-PDF-24292F?style=for-the-badge&logo=readthedocs&logoColor=white)](https://edugeek.in/pavanyn/pavan-y-n-resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pavanyn/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pavan.yn2002@gmail.com)

</div>

---

## At a glance

| | |
|---|---|
| **17** | production services migrated to self-managed servers |
| **~$285/month** | of hosting replaced |
| **47** | health endpoints monitored |
| **28** | golden questions run against the AI agent on every change |
| **291/291** | API operations documented correctly by docugen on immich |
| **25** | repositories with SonarQube scans and daily backups |

## How my deployments ship

```mermaid
flowchart LR
  A["Code push"] --> B["GitHub Actions<br/>Docker build"]
  B --> C["SonarQube<br/>quality gate"]
  C --> D["Artifact Registry<br/>and Secret Manager"]
  D --> E["Coolify deploy<br/>Traefik and HTTPS"]
  E --> F["Prometheus, Loki<br/>and Grafana"]
```

## Platform and DevOps

- **Platform migration:** moved backends from AWS EC2 and Render to three self-managed Rocky Linux servers running Coolify.
- **Shared CI/CD pipeline:** one GitHub Actions deploy and rollback workflow for every app, with keyless cloud login, Artifact Registry, Secret Manager, a SonarQube gate, per-branch deploys and manual production releases. Terraform manages Google Cloud.
- **Monitoring and alerting:** Prometheus, Loki, Grafana, Alertmanager and Grafana Alloy, with alerts routed to app owners. 6 dashboards, 12 alert rules, 47 health checks.
- **Server hardening:** key-only SSH on a non-default port, firewall, intrusion banning, auditing, and HTTPS through Traefik and Let's Encrypt.
- **Backups:** daily MongoDB and GitHub repository backups with 30-day retention, an off-server mirror and tested restores.
- **Cost cuts:** moved 20+ services off AWS and Render, removed two unused NAT gateways, consolidated into one Supabase project and avoided paid Vercel seats.

## AI engineering

- **AI procurement desk assistant** (in progress): a read-only LangGraph agent for construction procurement users, with source citations and 28 golden-question tests in pytest covering answers, refusals, prompt injection and cross-business leaks.
- **MCP tools, RAG and grounding:** seven MCP tools over the platform API, RAG over user guides in pgvector, and unit conversions through an RDF/SPARQL graph. Totals are computed in code and checked against tool results.
- **Construction procurement platform:** a procure-to-pay marketplace on Fastify, Next.js, PostgreSQL and SQS, with an AI gateway of 13 Claude features.
- **[docugen](https://github.com/pavanyn2002/docugen)** (open-source CLI): documents codebases in seven languages, rejects claims without source-line citations and ships an MCP server. 291/291 immich operations, 292/292 mealie endpoints and 488/488 mealie columns documented correctly.
- **EduGeek content pipeline:** scheduled Claude agents on 20 GitHub Actions workflows draft cited, schema-checked posts for LinkedIn and Instagram.

## Open source contributions

| Project | Contribution |
|---|---|
| [Grafana Alloy](https://github.com/grafana/alloy) | [`import.git` fetches from the configured repository after it changes and prunes stale branches](https://github.com/grafana/alloy/pull/7957) |
| [Prometheus node_exporter](https://github.com/prometheus/node_exporter) | [Fix duplicate filesystem metrics when a path is bind-mounted onto itself](https://github.com/prometheus/node_exporter/pull/3951) |
| [Velero](https://github.com/velero-io/velero) | [Add a `velero_build_info` metric](https://github.com/velero-io/velero/pull/10973) |
| [Semgrep](https://github.com/semgrep/semgrep) | [Explain the nonzero exit status when `--error` is set](https://github.com/semgrep/semgrep/pull/12149) |
| [xarray](https://github.com/pydata/xarray) | [Remove pydap's deprecated `output_grid` argument](https://github.com/pydata/xarray/pull/12033) · [Raise when only a MultiIndex dimension coordinate is updated](https://github.com/pydata/xarray/pull/12032) |

[Current status of these pull requests](https://github.com/search?q=is%3Apr+author%3Apavanyn2002+-user%3Apavanyn2002+created%3A%3E%3D2026-12-01&type=pullrequests)

## Experience

**EROEI Tech (TatvaOps), Bengaluru**, DevOps Engineer, May 2026 to present (intern, then contract from November 2026)<br/>
Server migration, CI/CD, monitoring with 47 uptime checks, a 33-page operations guide, and AI editorial tools.

**Career break**, Jul 2025 to Apr 2026<br/>
Self-study in cloud and DevOps, and the OCI DevOps Professional certification.

**Verifone, Bengaluru**, Application Support Engineer, Jun 2024 to Jun 2025<br/>
ELK alert monitoring on an EMEA on-call rotation, Oracle ERP procurement and supply-chain work, and SIT/UAT testing with release sign-off.

**Tietoevry, Bengaluru**, Software Engineering Intern, Aug to Nov 2023<br/>
A proof-of-concept web app with .NET and JavaScript.

## Toolbox

| Area | Tools |
|---|---|
| AI and LLMs | LangGraph, MCP, RAG, pgvector, Claude API, Groq, RDF/SPARQL |
| Languages and testing | Python, TypeScript, Node.js, Fastify, Next.js, Pytest, Vitest |
| Containers | Docker, Coolify, Traefik, Kubernetes and Helm (learning in a home lab) |
| CI/CD | GitHub Actions, SonarQube, Git, Bash, Terraform |
| Cloud | Google Cloud, AWS, Cloudflare, Vercel |
| Observability | Prometheus, Grafana, Loki, ELK |
| Data | PostgreSQL, MongoDB, Supabase, Redis, RabbitMQ |

## Writing

- **Coolify for Startups** (December 2026), on [DEV](https://dev.to/pavan_yn) and [Medium](https://medium.com/@pavannagu22)
- More on [edugeek.in](https://www.edugeek.in/): LLM tool calling, idempotency keys, Kubernetes probes and GPT model migration

## Certification and education

- Oracle Cloud Infrastructure Certified DevOps Professional (2025)
- Next: Certified Kubernetes Administrator, exam planned for January 2027, with a three-node kubeadm home lab on Vagrant and VirtualBox
- B.E. in Information Science and Engineering, Visvesvaraya Technological University (SJB Institute of Technology, Bengaluru), 2024

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pavanyn2002/pavanyn2002/output/github-snake-dark.svg" />
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/pavanyn2002/pavanyn2002/output/github-snake.svg" />
</picture>
