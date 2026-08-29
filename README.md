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



- **[Humanitec](https://humanitec.com/)**  

  Platform orchestrator focused on building custom Internal Developer Platforms with Score-based workload specifications, environment management, and self-service golden paths.



- **[Port](https://www.port.io/)**  

  No-code / low-code internal developer portal and software catalog with strong self-service actions, scorecards, and developer experience features.



- **[Cortex](https://www.cortex.io/)**  

  AI-powered internal developer portal emphasizing service catalogs, scorecards, engineering standards, and operational maturity.



- **[Roadie](https://roadie.io/)**  

  Managed Backstage platform that removes the operational burden of running and customizing Backstage as a service.



- **[OpsLevel](https://www.opslevel.com/)**  

  Service catalog and developer portal focused on ownership, maturity scorecards, and production-readiness standards.



- **[Massdriver](https://www.massdriver.cloud/)**  

  Platform that helps teams define and self-serve infrastructure and application golden paths with strong IaC integration.



- **[Northflank](https://northflank.com/)**  

  Developer platform for building, deploying, and managing workloads with self-service environments and pipelines.



- **[Qovery](https://www.qovery.com/)**  

  Internal developer platform oriented toward simplified cloud deployments and self-service environments on top of existing cloud accounts.



- **[Appvia](https://www.appvia.io/)**  

  Kubernetes-focused platform engineering tools that help organizations deliver secure, self-service golden paths.



- **[Other IDP & portal platforms](https://humanitec.com/)**  

  Additional commercial offerings that combine developer portals, orchestration, and infrastructure automation for platform teams.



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
