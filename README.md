![Awesome Security & Governance Center](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Security-Governance-Center

## 🚀 Top Security & Governance Center Ecosystem



**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Governance, Risk & Compliance (GRC), Automated Compliance Monitoring (SOC 2, ISO 27001, HIPAA, GDPR), Cloud Security Posture (CSPM), Policy-as-Code & Risk Registers*  

**Last updated: December 2026**



This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security & Governance Centers**. These systems unify continuous compliance monitoring, cloud posture governance (CSPM/CNAPP), third-party vendor risk management, Policy-as-Code enforcement, audit evidence collection, and executive security risk dashboards.



**Examples** include Palantir Security Center, Wiz, CrowdStrike Falcon, Palo Alto Prisma Cloud, Vanta, Drata, Microsoft Defender for Cloud, Splunk, Datadog Cloud Security, and Lacework FortiCNAPP (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source GRC and compliance management suites, multi-cloud CSPM compliance scanners, Policy-as-Code engines (OPA/Kyverno/Cloud Custodian), automated compliance-as-code frameworks (OSCAl/InSpec), and unified vulnerability/risk centers — ideal for CISOs, GRC leads, DevSecOps engineers, and cloud security architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Security & Governance Center market (spanning Governance, Risk & Compliance [GRC], Cloud-Native Application Protection Platforms [CNAPP], and automated compliance) is estimated at **$60B–$70B+**, driven by accelerating multi-cloud adoption, AI governance, and stringent regulatory mandates (SOC 2, ISO 27001, DORA, HIPAA). The sector is **moderately fragmented**—with specialized GRC automation startups (e.g., Vanta, Drata) competing alongside cloud-native security leaders (e.g., Wiz, CrowdStrike, Palo Alto Networks)—though it is steadily consolidating around major hyperscalers and unified platform suites.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Defender for Cloud](https://microsoft.com)** | Multi-cloud security posture and regulatory compliance center featuring Secure Score governance, attack-path analysis, and continuous policy enforcement. | ~$245B+ annual revenue (Microsoft) | $4.91/server/month (Defender for Servers Plan 1); $14.60/server/month (Plan 2) | Permanent free tier for Foundational CSPM (asset inventory, basic assessments, 500 MB/node/month log ingestion); 30-day free trial for paid workload plans |
| **[Palo Alto Networks Prisma Cloud](https://paloaltonetworks.com)** | Comprehensive code-to-cloud security and governance platform enforcing IaC compliance, cloud posture standards, and runtime guardrails across multi-cloud environments. | ~$11.48B annual revenue (FY26) | ~$9,000–$18,000/year for baseline business/cloud editions (credit-based) | 30-day free trial via website or cloud marketplaces; no permanent free tier |
| **[Palantir Foundry (Security Center & Data Governance)](https://palantir.com)** | Centralized enterprise security, fine-grained access governance, lineage auditing, and compliance control center uniting data protection policies with operational telemetry. | ~$8.53B annual revenue (FY26 guidance) | $100,000+/year for enterprise deployments (quote-based by vCPU/memory/data scale) | No self-serve free tier; limited-term enterprise Discovery/PoC pilots available via sales |
| **[Lacework FortiCNAPP (Fortinet)](https://fortinet.com)** | AI-driven cloud security and governance platform uniting behavioral anomaly detection, automated compliance reporting, and identity entitlement governance. | ~$8.12B–$8.22B annual revenue (Fortinet FY26 guidance) | ~$22,000/year for baseline enterprise starter bundles (workload-based) | No self-serve free tier; guided demo or structured PoC trial available via Fortinet sales |
| **[CrowdStrike Falcon Cloud Security](https://crowdstrike.com)** | Unified CNAPP and endpoint governance platform combining cloud compliance auditing, identity protection, and real-time runtime defense. | ~$4.81B annual revenue (FY26) | ~$184.99/device/year (Falcon Pro/Enterprise baseline); custom quotes for cloud workloads | 15-day free trial (no credit card required) with full CNAPP/CSPM evaluation |
| **[Datadog Cloud Security](https://datadoghq.com)** | Cloud security posture and governance suite continuously evaluating cloud configurations, Kubernetes clusters, and runtime workloads against compliance benchmarks. | ~$4.45B annual revenue (FY26 guidance) | $10/host/month billed annually ($12/host/month on-demand) for CSM Pro | 14-day free trial with full access to infrastructure and Cloud Security Management |
| **[Splunk Enterprise Security & Compliance](https://splunk.com)** | Enterprise SecOps and compliance reporting platform providing centralized audit trails, continuous control monitoring, and regulatory reporting dashboards. | ~$4.2B annual revenue ($28B Cisco acquisition) | ~$1,800/year for Splunk Core (1 GB/day ingest), plus Enterprise Security add-on | 60-day free trial for Splunk Enterprise core (no credit card); temporary ES evaluation license via sales |
| **[Wiz](https://wiz.io)** | Agentless Cloud-Native Application Protection Platform (CNAPP) providing continuous compliance benchmarking (CIS, NIST, PCI, SOC 2), CSPM, CIEM, and Security Graph risk prioritization. | ~$750M–$1B ARR ($32B Alphabet acquisition valuation) | ~$24,000–$30,000/year (workload-based) | 14-day guided PoC trial available via sales engineering; no self-serve free tier |
| **[Vanta](https://vanta.com)** | Automated trust management and continuous compliance platform streamlining SOC 2, ISO 27001, HIPAA, GDPR, and PCI-DSS readiness with automated evidence collection. | ~$300M ARR ($4.15B valuation) | ~$14,000/year (Essentials tier for 1–20 employees) | 5–7 day guided production trial or sandbox available upon demo request; no permanent free tier |
| **[Drata](https://drata.com)** | Continuous security and compliance automation platform monitoring cloud controls, employee security training, vendor risk, and audit readiness in real time. | ~$100M+ ARR ($2B valuation) | ~$7,500–$15,000/year (Foundation tier for up to 50 employees) | Limited-term PoC/trial arranged via sales upon demo request; no self-serve free tier |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Trivy (`aquasecurity/trivy`)](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive vulnerability, IaC misconfiguration, secret, and SBOM compliance scanner across repositories, containers, and Kubernetes clusters.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Open-source data governance and fine-grained access policy framework enforcing PII classification, data lineage, and table/column security controls.

- **[Prowler (`prowler-cloud/prowler`)](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Flagship open-source multi-cloud security posture and compliance scanner auditing AWS, Azure, GCP, and Kubernetes against CIS, NIST, GDPR, HIPAA, and SOC 2 benchmarks.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  General-purpose Policy-as-Code engine enabling unified, context-aware policy enforcement across Kubernetes, microservices, CI/CD pipelines, and cloud infrastructure.

- **[Kubescape (`kubescape/kubescape`)](https://github.com/kubescape/kubescape)** [![GitHub_Stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  CNCF incubating Kubernetes governance platform delivering continuous compliance posture scoring against NSA-CISA, MITRE ATT&CK, and CIS Kubernetes frameworks.

- **[Checkov (`bridgecrewio/checkov`)](https://github.com/bridgecrewio/checkov)** [![GitHub_Stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers)  
  Static code analysis tool for Infrastructure-as-Code (Terraform, CloudFormation, Kubernetes, Helm) detecting security and compliance misconfigurations before deployment.

- **[Kyverno (`kyverno/kyverno`)](https://github.com/kyverno/kyverno)** [![GitHub_Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers)  
  Kubernetes-native policy engine managing policies as Kubernetes resources to validate, mutate, generate, and verify configurations for continuous cluster governance.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Open-source zero-ETL SQL compliance engine featuring pre-built Powerpipe compliance dashboards (`aws_compliance`, `gcp_compliance`, `kubernetes_compliance`) for instant posture checks.

- **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Open-source osquery device governance and endpoint posture platform verifying employee laptop encryption, OS patch compliance, MDM policies, and CIS benchmarks.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com/cloudquery/cloudquery)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance ELT framework syncing multi-cloud and SaaS configurations into SQL warehouses to build custom continuous compliance evidence tables.

- **[Cloud Custodian (`cloud-custodian/cloud-custodian`)](https://github.com/cloud-custodian/cloud-custodian)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers)  
  CNCF rules engine for cloud security, cost optimization, and governance, enabling organizations to define YAML-based policies to manage AWS, Azure, and GCP resources in real time.

- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com/DefectDojo/django-DefectDojo)** [![GitHub_Stars](https://img.shields.io/github/stars/DefectDojo/django-DefectDojo?style=social&color=white)](https://github.com/DefectDojo/django-DefectDojo/stargazers)  
  Open-source application vulnerability management and DevSecOps correlation platform consolidating findings from 100+ scanners into unified risk metrics.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Leading modern open-source GRC platform supporting 50+ frameworks (ISO 27001, SOC 2, NIST CSF, GDPR, DORA), risk matrices, and audit tracking.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com/cartography-cncf/cartography)** [![GitHub_Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers)  
  CNCF open-source tool consolidating cloud assets, IAM identities, and vulnerabilities into a Neo4j graph to visualize toxic attack paths.

- **[Komiser (`tailwarden/komiser`)](https://github.com/tailwarden/komiser)** [![GitHub_Stars](https://img.shields.io/github/stars/tailwarden/komiser?style=social&color=white)](https://github.com/tailwarden/komiser/stargazers)  
  Open-source cloud environment inspector providing unified multi-cloud asset inventory, governance tags, and cost/security visibility.

- **[Compliance Masonry & NIST OSCAL Tools (`usnistgov/OSCAL`)](https://github.com/usnistgov/OSCAL)** [![GitHub_Stars](https://img.shields.io/github/stars/usnistgov/OSCAL?style=social&color=white)](https://github.com/usnistgov/OSCAL/stargazers)  
  NIST's open-source Open Security Controls Assessment Language (OSCAL) standard and toolset for expressing security controls and assessments as machine-readable code.

- **[Compliance Trestle (`oscal-compass/compliance-trestle`)](https://github.com/oscal-compass/compliance-trestle)** [![GitHub_Stars](https://img.shields.io/github/stars/oscal-compass/compliance-trestle?style=social&color=white)](https://github.com/oscal-compass/compliance-trestle/stargazers)  
  Open-source Python framework and CLI built on NIST OSCAL for managing Compliance-as-Code workflows, control catalogs, and automated audit artifacts in Git.

- **[Monarc (`monarc-project/MonarcAppFO`)](https://github.com/monarc-project/MonarcAppFO)** [![GitHub_Stars](https://img.shields.io/github/stars/monarc-project/MonarcAppFO?style=social&color=white)](https://github.com/monarc-project/MonarcAppFO/stargazers)  
  Open-source information security risk analysis and governance tool (compliant with ISO 27005) enabling structured asset risk scoring and treatment planning.

- **[SimpleRisk (`simplerisk/bundles`)](https://github.com/simplerisk/bundles)** [![GitHub_Stars](https://img.shields.io/github/stars/simplerisk/bundles?style=social&color=white)](https://github.com/simplerisk/bundles/stargazers)  
  Open-source risk management and governance platform helping security teams track risks, plan mitigations, map compliance frameworks, and report to leadership.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Security-Governance-Center&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Security-Governance-Center&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Governance-Center&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Governance-Center&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Security & Governance Center**! 🙌 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools or updates via Pull Requests
- 📢 **Share** it with your security, GRC, and DevSecOps community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
