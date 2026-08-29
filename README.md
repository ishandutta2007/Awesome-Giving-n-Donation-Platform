# Awesome-Giving-n-Donation-Platform

## Top Golden Path Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on Internal Developer Platforms (IDP), Developer Portals, Software Catalogs, Self-Service Golden Paths & Platform Engineering*

**Last updated: August 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Golden Path / Internal Developer Platforms**. These tools give engineering organizations a self-service layer of opinionated “golden paths” (scaffolded services, environments, and infrastructure) so developers can ship faster within guardrails.



**Examples** include Humanitec, Port, Cortex, Roadie, Backstage, OpsLevel, Massdriver, Northflank, Qovery, and Appvia (the category leaders).



**Open-source emphasis**: **Backstage** (CNCF) is the dominant open-source developer portal and the foundation many commercial offerings build upon or manage. Additional open-source projects support platform orchestration, workload specification, and infrastructure automation. This section is heavily expanded with every major active project.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Humanitec](https://humanitec.com/)** | Platform orchestrator focused on building custom Internal Developer Platforms with Score-based workload specifications, environment management, and self-service golden paths. | Starts at **$999/month** (Teams plan, up to 15 users); Enterprise tiers scale $40k–$300k/year based on workload deployment units. | **30-day free trial** (full features, no credit card required) + 10-minute online interactive sandbox environment. |
| **[Port](https://www.port.io/)** | No-code / low-code internal developer portal and software catalog with strong self-service actions, scorecards, and developer experience features. | Starts at **$30/seat/month** (Basic plan, billed annually up to 50 seats); Standard plan at **$40/seat/month** (up to 200 seats). | **Free forever plan**: Includes up to 15 seats (active users), 10,000 entities, core catalog & AI agent features, and community support. |
| **[Cortex](https://www.cortex.io/)** | AI-powered internal developer portal emphasizing service catalogs, scorecards, engineering standards, and operational maturity. | Starts at **~$75,000–$90,500/year** contract value (based on microservices/entity count & engineering org size). | **14 to 30-day proof-of-concept free trial** upon demo request with full access to service catalog and scorecards. |
| **[Roadie](https://roadie.io/)** | Managed Backstage platform that removes the operational burden of running and customizing Backstage as a service. | Starts at **$24/contributing developer/month** (Teams plan for 50–150 devs; non-coding catalog viewers log in free). | **30-day free trial** for managed SaaS; **Free forever tier** on Roadie Local (self-hosted) for teams with <15 contributing users. |
| **[OpsLevel](https://www.opslevel.com/)** | Service catalog and developer portal focused on ownership, maturity scorecards, and production-readiness standards. | Starts at **~$350–$600/developer/year** (~$29–$50/dev/month, based on developer seats). | **30-day free trial** with full platform capabilities and integrations (no credit card required upfront). |
| **[Massdriver](https://www.massdriver.cloud/)** | Platform that helps teams define and self-serve infrastructure and application golden paths with strong IaC integration. | Starts at **$999/month** (Business plan per 15 seats, billed annually; price breaks available after 60 seats). | **Free trial** (no credit card required) + **30-day self-hosted trial license** for enterprise proof-of-concept evaluations. |
| **[Northflank](https://northflank.com/)** | Developer platform for building, deploying, and managing workloads with self-service environments and pipelines. | Starts at **$2.21–$2.71/month** (compute rates: $0.01667/vCPU/hr, $0.00833/GB RAM/hr, $0.15/GB storage/month). | **Free forever Developer Sandbox plan**: Up to 2 micro-services, 2 cron/background jobs, and 1 addon (database/storage). |
| **[Qovery](https://www.qovery.com/)** | Internal developer platform oriented toward simplified cloud deployments and self-service environments on top of existing cloud accounts. | Starts at **~$299–$899/month** (Team plan with 10 users, 100 environments, and 5,000 deployment minutes included). | **14-day full-feature free trial**: No credit card required, unlimited AI agents, 100 environments, and 5,000 deployment minutes. |
| **[Appvia](https://www.appvia.io/)** | Kubernetes-focused platform engineering tools that help organizations deliver secure, self-service golden paths. | Starts at **$0.035/vCPU/hour** for managed cluster nodes beyond free allowance (or £120/unit/year enterprise license). | **Free forever plan**: Up to 8 vCPUs across cluster nodes (no end date); 30-day enterprise trial up to 3 clusters / 50 vCPUs. |



## Open-Source GitHub Projects



- **[Backstage](https://github.com/backstage/backstage)**  

  CNCF open-source framework for building developer portals (created at Spotify). Provides software catalog, Software Templates (golden paths), TechDocs, and a large plugin ecosystem. The foundation of many internal platforms.



- **[Kratix](https://github.com/syntasso/kratix)**  

  Open-source framework for building platforms as a product. Enables platform teams to define and deliver “Promises” (self-service capabilities) on Kubernetes.



- **[Score](https://github.com/score-spec/spec)**  

  Open workload specification that lets developers describe runtime needs in a platform-agnostic way; used by Humanitec and other orchestrators to drive golden paths.



- **[Crossplane](https://github.com/crossplane/crossplane)**  

  CNCF open-source control plane for managing cloud infrastructure via Kubernetes-style APIs — frequently used as the infrastructure backend for IDPs and golden paths.



- **[Backstage platform templates & reference implementations](https://github.com/search?q=backstage+golden+path+OR+platform+template)**  

  Community and vendor reference architectures that combine Backstage with Argo CD, Crossplane, scaffolding templates, and observability for production-ready golden paths.



- **[Open Service Portal and similar initiatives](https://github.com/open-service-portal)**  

  Projects that package Backstage with additional self-service infrastructure capabilities into more complete open-source IDP experiences.



### Additional Strong Open-Source Options



- **Software Templates / Scaffolder**: Backstage’s templating system and community template collections for creating standardized services.

- **GitOps engines**: Argo CD, Flux — commonly paired with portals for continuous delivery of golden-path workloads.

- **Policy & guardrails**: Kyverno, OPA/Gatekeeper, and related tools that enforce platform standards.

- **Catalog & discovery**: Backstage plugins and alternative catalog implementations.

- **Infrastructure automation**: Terraform/OpenTofu, Pulumi, and Crossplane compositions used behind self-service actions.

- Emerging platform-engineering frameworks and “platform as code” projects that complement or extend Backstage.



**Frameworks for building custom systems**:  

Start with **Backstage** as the developer portal and software catalog.  

Define golden paths via Software Templates and integrate CI/CD (GitHub Actions, Argo CD, etc.).  

Use **Crossplane** or Terraform for infrastructure provisioning and **Score** (or equivalent) for portable workload definitions.  

Optionally adopt **Kratix** to productize platform capabilities as Promises.  

Commercial platforms (Humanitec, Port, Cortex, Roadie, etc.) accelerate time-to-value and reduce the platform-team burden of operating and extending the portal.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Internal Developer Platforms sit at the intersection of developer experience, security, and operational reliability. Golden paths must be designed with appropriate guardrails, observability, and compliance in mind.

- Self-hosted open-source portals (especially Backstage) require ongoing platform-team investment for upgrades, plugin management, and catalog accuracy.



---



**Made for platform engineers, developer experience teams, and engineering leaders building self-service infrastructure.**  

Let's make golden paths open, composable, and widely accessible through strong open-source foundations.
