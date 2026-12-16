<div align="center">

# Pavan Y N

<a href="https://edugeek.in/pavanyn"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&lines=DevOps+Engineer+%C2%B7+Agentic+AI+Developer;I+run+self-managed+platforms+that+ship+every+app;I+build+LLM+agents+that+answer+from+real+data;Preparing+for+the+CKA+(January+2027)" alt="DevOps Engineer and Agentic AI Developer" /></a>

**Bengaluru, India** · Open to **DevOps** and **AI engineering** roles

[![Portfolio](https://img.shields.io/badge/Portfolio-edugeek.in%2Fpavanyn-07080C?style=for-the-badge&logo=googlechrome&logoColor=white)](https://edugeek.in/pavanyn)
[![Resume](https://img.shields.io/badge/Resume-PDF-24292F?style=for-the-badge&logo=readthedocs&logoColor=white)](https://edugeek.in/pavanyn/pavan-y-n-resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pavanyn/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pavan.yn2002@gmail.com)

</div>

---

## At a glance

<table>
<tr>
<th width="50%">Platform and DevOps</th>
<th width="50%">AI engineering</th>
</tr>
<tr valign="top">
<td>

- Moved **17 production services** to self-managed servers, replacing **~$285/month** of hosting
- One GitHub Actions **deploy and rollback** workflow for every app, with keyless cloud login and a SonarQube gate
- **47 health checks**, 12 alert rules and 6 dashboards on Prometheus, Loki and Grafana

</td>
<td>

- A read-only **LangGraph** agent with **MCP tools**, **RAG** in pgvector and source citations
- **28 golden questions** in CI: answers, refusals, prompt injection and cross-business leaks
- **[docugen](https://github.com/pavanyn2002/docugen)**: documented **291/291** immich API operations correctly

</td>
</tr>
</table>

## Featured work

<table>
<tr valign="top">
<td width="50%">

### [docugen](https://github.com/pavanyn2002/docugen)
Open-source CLI that documents a codebase in 7 languages and **rejects any claim without a source-line citation**. Ships an MCP server.
<br/>`TypeScript` `MCP` `Vitest`

</td>
<td width="50%">

### [AI procurement agent](https://github.com/pavanyn2002/ai-materials-ecom)
A building-materials marketplace (procure-to-pay, GST, ledger) with an AI gateway of **13 Claude features**, and a LangGraph desk assistant being built on top.
<br/>`LangGraph` `Fastify` `Next.js` `PostgreSQL`

</td>
</tr>
<tr valign="top">
<td width="50%">

### [Coolify for Startups](https://dev.to/pavan_yn)
Article: why a small team should run its own servers before Kubernetes, and the six stages from containers to a cluster.
<br/>`Coolify` `Docker` `Kubernetes`

</td>
<td width="50%">

### [EduGeek content pipeline](https://www.edugeek.in/)
Scheduled Claude agents on 20 GitHub Actions workflows draft cited, schema-checked posts and videos for LinkedIn and Instagram.
<br/>`Claude API` `GitHub Actions` `Supabase`

</td>
</tr>
</table>

## How my deployments ship

```mermaid
flowchart LR
  A["Code push"] --> B["GitHub Actions<br/>Docker build"]
  B --> C["SonarQube<br/>quality gate"]
  C --> D["Artifact Registry<br/>and Secret Manager"]
  D --> E["Coolify deploy<br/>Traefik and HTTPS"]
  E --> F["Prometheus, Loki<br/>and Grafana"]
```

## Open source

| Project | Pull request | Status |
|---|---|---|
| [Grafana Alloy](https://github.com/grafana/alloy) | [`import.git` fetches from the configured repository after it changes](https://github.com/grafana/alloy/pull/7957) | Approved, set to auto-merge |
| [Prometheus node_exporter](https://github.com/prometheus/node_exporter) | [Drop mounts hidden by a later mount at the same path](https://github.com/prometheus/node_exporter/pull/3951) | In review |
| [Velero](https://github.com/velero-io/velero) | [Add a `velero_build_info` metric](https://github.com/velero-io/velero/pull/10973) | Approved by a maintainer |
| [Semgrep](https://github.com/semgrep/semgrep) | [Explain the nonzero exit status when `--error` is set](https://github.com/semgrep/semgrep/pull/12149) | In review |
| [xarray](https://github.com/pydata/xarray) | [Remove pydap's deprecated `output_grid` argument](https://github.com/pydata/xarray/pull/12033) | Approved, planned for merge |
| [xarray](https://github.com/pydata/xarray) | [Raise when only a MultiIndex dimension coordinate is updated](https://github.com/pydata/xarray/pull/12032) | In review |

[Live status of all my pull requests](https://github.com/search?q=is%3Apr+author%3Apavanyn2002+-user%3Apavanyn2002+created%3A%3E%3D2026-12-01&type=pullrequests)

## Stack

**AI:** ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector_RAG-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Platform:** ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Coolify](https://img.shields.io/badge/Coolify-6B16ED?style=flat-square&logo=coolify&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes_(home_lab)-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqubeserver&logoColor=white)

**Cloud and observability:** ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana_and_Loki-F46800?style=flat-square&logo=grafana&logoColor=white)

**Code and data:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## More detail

<details>
<summary><b>Platform and DevOps work</b></summary>

- **Platform migration:** moved backends from AWS EC2 and Render to three self-managed Rocky Linux servers running Coolify.
- **Shared CI/CD pipeline:** one GitHub Actions deploy and rollback workflow for every app, with keyless cloud login, Artifact Registry, Secret Manager, a SonarQube gate, per-branch deploys and manual production releases. Terraform manages Google Cloud.
- **Monitoring and alerting:** Prometheus, Loki, Grafana, Alertmanager and Grafana Alloy, with alerts routed to app owners. 6 dashboards, 12 alert rules, 47 health checks.
- **Server hardening:** key-only SSH on a non-default port, firewall, intrusion banning, auditing, and HTTPS through Traefik and Let's Encrypt.
- **Backups:** daily MongoDB and GitHub repository backups with 30-day retention, an off-server mirror and tested restores.
- **Cost cuts:** moved 20+ services off AWS and Render, removed two unused NAT gateways, consolidated into one Supabase project and avoided paid Vercel seats.

</details>

<details>
<summary><b>AI engineering work</b></summary>

- **AI procurement desk assistant** (in progress): a read-only LangGraph agent for construction procurement users, with source citations and 28 golden-question tests in pytest covering answers, refusals, prompt injection and cross-business leaks.
- **MCP tools, RAG and grounding:** seven MCP tools over the platform API, RAG over user guides in pgvector, and unit conversions through an RDF/SPARQL graph. Totals are computed in code and checked against tool results.
- **Construction procurement platform:** a procure-to-pay marketplace on Fastify, Next.js, PostgreSQL and SQS, with an AI gateway of 13 Claude features.
- **[docugen](https://github.com/pavanyn2002/docugen)** (open-source CLI): documents codebases in seven languages, rejects claims without source-line citations and ships an MCP server. 291/291 immich operations, 292/292 mealie endpoints and 488/488 mealie columns documented correctly.
- **EduGeek content pipeline:** scheduled Claude agents on 20 GitHub Actions workflows draft cited, schema-checked posts for LinkedIn and Instagram.

</details>

<details>
<summary><b>Experience</b></summary>

**EROEI Tech (TatvaOps), Bengaluru**, DevOps Engineer, May 2026 to present (intern, then contract from November 2026)<br/>
Server migration, CI/CD, monitoring with 47 uptime checks, a 33-page operations guide, and AI editorial tools.

**Career break**, Jul 2025 to Apr 2026<br/>
Self-study in cloud and DevOps, and the OCI DevOps Professional certification.

**Verifone, Bengaluru**, Application Support Engineer, Jun 2024 to Jun 2025<br/>
ELK alert monitoring on an EMEA on-call rotation, Oracle ERP procurement and supply-chain work, and SIT/UAT testing with release sign-off.

**Tietoevry, Bengaluru**, Software Engineering Intern, Aug to Nov 2023<br/>
A proof-of-concept web app with .NET and JavaScript.

</details>

<details>
<summary><b>Certification, education and writing</b></summary>

- Oracle Cloud Infrastructure Certified DevOps Professional (2025)
- Next: Certified Kubernetes Administrator, exam planned for January 2027, with a three-node kubeadm home lab on Vagrant and VirtualBox
- B.E. in Information Science and Engineering, Visvesvaraya Technological University (SJB Institute of Technology, Bengaluru), 2024
- Writing: **Coolify for Startups** on [DEV](https://dev.to/pavan_yn) and [Medium](https://medium.com/@pavannagu22), and more on [edugeek.in](https://www.edugeek.in/): LLM tool calling, idempotency keys, Kubernetes probes and GPT model migration

</details>

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pavanyn2002/pavanyn2002/output/github-snake-dark.svg" />
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/pavanyn2002/pavanyn2002/output/github-snake.svg" />
</picture>
