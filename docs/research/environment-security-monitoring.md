# Monitoring repository security with the rest of the environment

Researched 2026-12-24 from vendor docs, source repositories and first-party pricing pages.

**Scope:** about six GitHub repositories, public and private, on a personal account, plus a small Microsoft 365 business. Dependabot, npm audit, OpenSSF Scorecard and StepSecurity Harden-Runner are assumed.

**Labels:** *Observed* means seen in a live Defender portal, not documented. *Inference* means my reading. Everything else is sourced beside the claim. Nothing was installed or tested.

## Recommendation

No single tool covers every layer for a personal GitHub account. Use Defender as the hub and fill its gaps with free tools:

1. **Hub: Microsoft Defender for Cloud, free Foundational CSPM, with Defender CSPM left off.** Repository findings then sit in the same portal as endpoint, identity and Microsoft 365 signals.
2. **Posture: Prowler CLI on a weekly schedule**, against GitHub, Microsoft 365 and any Azure subscription. It documents support for personal repositories.
3. **Private-repo secrets: TruffleHog on a schedule.** GitHub's own secret scanning does not cover these repositories. GitGuardian's free plan is the hosted alternative.
4. **Workflow files: zizmor in CI**, mainly for private repositories, which Harden-Runner's free tier excludes.
5. **Account activity: export the GitHub security log on a calendar reminder**, at least every 90 days. Add repository webhooks to Microsoft Sentinel only if near-real-time alerts are worth the metered cost.

Skip Dependency-Track, DefectDojo, GUAC and Wazuh for now. Each adds a server to run and closes none of the main gaps.

### What would change this

| Change | Effect |
| --- | --- |
| Move repos to a free GitHub organization | Matches Defender's documented setup, enables Prowler's organization checks, and adds a 180-day organization audit log to view and export. **It does not add audit log API access or streaming.** |
| Buy GitHub Enterprise Cloud | Unlocks audit log API and streaming, so the Sentinel audit connectors, Defender for Cloud Apps and Wazuh's GitHub module become usable. |
| Run workloads in Azure, AWS or GCP | Makes paid Defender CSPM worth pricing, for attack paths and code-to-cloud mapping. |
| Ship containers or owe clients SBOMs | Makes Dependency-Track worth hosting. |

**Check before moving:** protected branches on *private* repositories need GitHub Pro, Team or Enterprise Cloud; a free organization gets them only on public ones ([GitHub source](https://raw.githubusercontent.com/github/docs/main/data/reusables/gated-features/protected-branches.md)). Moving from Pro to a free organization would lose them.

## The deciding constraint: personal account or organization

| Capability | Personal account | Free organization | Enterprise Cloud |
| --- | --- | --- | --- |
| Activity log | [90 days, JSON/CSV export](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-security-log); no API mentioned | [180 days, export](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization) | Same, plus API |
| Audit log API | No | No: [Enterprise Cloud only](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization) | Yes |
| Audit log streaming | No | No | [Yes, set up at enterprise level](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise) |
| Webhooks | [Per repository; none for the account as a whole](https://docs.github.com/en/webhooks/types-of-webhooks) | Repository and organization | Repository, organization and enterprise |
| Secret scanning, private repos | [No](https://raw.githubusercontent.com/github/docs/main/data/reusables/gated-features/secret-scanning.md) | No: needs Team or higher, plus Secret Protection | With Secret Protection |
| Code scanning, private repos | [No](https://raw.githubusercontent.com/github/docs/main/data/reusables/gated-features/code-scanning.md) | No: needs Team or higher, plus Code Security | With Code Security |

The Events API is not a substitute: it covers 30 days and 300 events, with [latency from 30 seconds to 6 hours](https://docs.github.com/en/rest/activity/events).

## Defender for Cloud in detail

**Personal accounts: observed working, not clearly documented.** A personal-account repository was observed in the Defender portal with infrastructure-as-code, code, dependency and GitHub-feature-status recommendations. The docs conflict:

- The quickstart requires **Organization Owner** and describes selecting organizations. It also lists GitHub Free and Pro as supported plans, "with personal accounts and Enterprise Managed Users" ([quickstart](https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-github)). *Inference:* that phrase may describe Enterprise Cloud user types, not personally owned repositories.
- The support page lists only [GitHub Enterprise Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/devops-support) as the GitHub platform.

Treat it as working but without a support commitment, and check monthly that repositories still refresh.

**Free or paid** ([support matrix](https://learn.microsoft.com/en-us/azure/defender-for-cloud/devops-support)):

| Feature | Foundational (free) | Defender CSPM (paid) |
| --- | --- | --- |
| Repository inventory and misconfiguration recommendations | Yes | Yes |
| Code, IaC, secret and dependency recommendations | Yes, if a scanner supplies them | Yes |
| SBOM query, Cloud Security Explorer | No | Yes |
| Attack paths, code-to-cloud mapping | No | Yes |

- Seeing the *Attack paths* or *Code to Runtime* tab does not prove the paid plan is on (*inference*). Code to Runtime currently supports [only container and container-image recommendations](https://learn.microsoft.com/azure/defender-for-cloud/code-to-runtime-mapping).
- **Metering trap:** enabling a plan starts a 30-day trial, then [charges begin](https://learn.microsoft.com/azure/defender-for-cloud/free-trial). Confirm under *Environment settings* that every paid plan is off.
- Defender CSPM bills on [servers, storage, databases and serverless resources](https://azure.microsoft.com/en-us/pricing/details/defender-for-cloud/). Repositories are not on that list. The page did not expose a unit price.

**Is agentless code scanning billed?** I found no charge documented. It is [in preview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/agentless-code-scanning), and the matrix accepts it as a scanner under the free plan. Microsoft does not state that it is free, or what it will cost after preview.

It scans the default branch daily with Checkov, ESLint, Bandit, Trivy and Template Analyzer, for repositories under 1 GB ([details](https://learn.microsoft.com/en-us/azure/defender-for-cloud/agentless-code-scanning)). No PowerShell analyzer is listed.

**Where to query it**

- `ExposureGraphNodes` and `ExposureGraphEdges` hold [Defender for Cloud entities](https://learn.microsoft.com/defender-xdr/advanced-hunting-exposuregraphnodes-table) in advanced hunting. Microsoft does not document the label used for a repository, so discover it (untested):

  ```kusto
  ExposureGraphNodes
  | where NodeLabel has_any ("github", "repo") or tostring(Categories) has "repo"
  | summarize count() by NodeLabel, tostring(Categories)
  ```

- The asset inventory uses [Azure Resource Graph](https://learn.microsoft.com/azure/defender-for-cloud/asset-inventory), also queried with KQL.
- For history, continuous export writes to [`SecurityRecommendation` and `SecurityAlert`](https://learn.microsoft.com/azure/defender-for-cloud/continuous-export-view-data) in Log Analytics. Check ingestion cost first. I did not confirm that GitHub recommendations export.
- `CloudAuditEvents` covers [Azure Resource Manager and Kubernetes activity](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-integration-365), not GitHub.

**What it misses**

- **GitHub activity.** DevOps security ["doesn't process or store your code, build, and audit logs today"](https://learn.microsoft.com/en-us/azure/defender-for-cloud/faq-defender-for-devops). It is a posture tool here, not detection.
- **Private-repo secrets.** Its GitHub secret findings [require GitHub Advanced Security](https://learn.microsoft.com/en-us/azure/defender-for-cloud/devops-support), which [needs a Team or Enterprise plan](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security).
- **CI runtime** and non-default branches.
- **Exemptions, possibly.** The FAQ says exemptions [aren't available for DevOps recommendations](https://learn.microsoft.com/en-us/azure/defender-for-cloud/faq-defender-for-devops), but one GitHub recommendation was *observed* with status "Exempted". Try one before relying on it. Otherwise, noisy scanners can be [turned off, or repositories excluded](https://learn.microsoft.com/en-us/azure/defender-for-cloud/agentless-code-scanning), per connector.

## Comparison

"Personal" means a personal GitHub account. Dates are the latest release found.

| Tool | Layers covered | Personal? | Private repos and cost | Hosting | Status |
| --- | --- | --- | --- | --- | --- |
| **Defender for Cloud** (free tier) | Repo config, code, IaC, dependencies, cloud; shares a portal with endpoint and identity | Observed; docs conflict | Yes; free tier | None | Current service |
| **Prowler** | Repo config, M365, cloud | [Yes](https://docs.prowler.com/user-guide/providers/github/getting-started-github) | Yes; open source | CLI or Docker | [5.55.0, 2026-12-11](https://pypi.org/project/prowler/) |
| **TruffleHog** | Secrets | Yes, per repo | Yes; open source | CLI | [3.101.0, 2026-12-22](https://proxy.golang.org/github.com/trufflesecurity/trufflehog/v3/@latest) |
| **zizmor** | Workflow files (static) | Yes, reads files | Yes; open source | CLI | [1.33.1, 2026-11-22](https://pypi.org/project/zizmor/) |
| **Sentinel webhook connector** | GitHub alerts and repo events | By repo webhook (*inference*) | Yes; **metered** | Azure Function | V2 is current |
| **Sentinel audit connectors, Defender for Cloud Apps** | GitHub audit events | No, Enterprise Cloud | Not usable | n/a | Current services |
| **GitGuardian** | Secrets | [Yes](https://docs.gitguardian.com/internal-monitoring/integrate-sources/vcs-integrations/github) | [Free to 25 developers, 1 GB](https://www.gitguardian.com/pricing) | None | Current service |
| **Socket** | Dependency behavior | [Yes](https://docs.socket.dev/docs/socket-for-github-installation) | [Free: 1 seat, 1,000 scans/month](https://socket.dev/pricing) | None | Current service |
| **Aikido** | Code, dependencies, secrets, cloud | Not confirmed | [Free: 2 users, 10 repos, 1 cloud](https://www.aikido.dev/pricing) | None | Current service |
| **Snyk** | Code, dependencies, IaC | [Yes, by user token](https://docs.snyk.io/developer-tools/integrations/scm-integrations) | [Free, with test caps](https://snyk.io/plans/) | None | Current service |
| **Wazuh** | Endpoint, M365; GitHub audit | GitHub module: no | Open source | [4 vCPU, 8 GB, 120 GB](https://documentation.wazuh.com/current/quickstart.html) | [5.0.0, December 2026](https://documentation.wazuh.com/current/release-notes/release-5-0-0.html) |
| **Dependency-Track** | Dependencies, by SBOM | Yes, SBOM upload | Open source | Server and PostgreSQL | [5.2.3, December 2026](https://github.com/DependencyTrack/dependency-track/releases) |
| **DefectDojo** | None itself; aggregates findings | Yes, by import | Open source | Docker Compose | [3.6.201, December 2026](https://github.com/DefectDojo/django-DefectDojo/releases) |

## Notes on the candidates

**Prowler** is the best complement to Defender. It lists [24 GitHub, 144 M365 and 191 Azure checks](https://github.com/prowler-cloud/prowler). Personal scans omit [organization checks such as MFA](https://docs.prowler.com/user-guide/providers/github/getting-started-github). A read-only fine-grained token covers [the repository checks](https://docs.prowler.com/user-guide/providers/github/authentication). These are scheduled snapshots, not detections.

**Sentinel** splits into two cases:

- *Audit log connectors:* the API version works [only with GitHub Enterprise Cloud](https://learn.microsoft.com/azure/sentinel/data-connectors-reference), and the Azure Storage version relies on enterprise streaming. Defender for Cloud Apps [also needs an Enterprise Cloud license](https://learn.microsoft.com/defender-cloud-apps/protect-github).
- *Webhook connector V2:* its README [asks for an organization](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/GitHub/Data%20Connectors/GithubWebhookV2/README.md) and officially supports only code scanning, Dependabot and secret scanning alerts. The [function code](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/GitHub/Data%20Connectors/GithubWebhookV2/GithubWebhookConnectorV2/__init__.py) forwards any GitHub payload (set the optional webhook secret so it checks signatures), so a repository webhook should work (*inference, untested*).
- *Useful events:* `repository`, `public`, `member`, `deploy_key`, `branch_protection_rule` and `repository_ruleset` are all [available to repository webhooks](https://docs.github.com/en/webhooks/webhook-events-and-payloads). Event-specific fields outside the table schema [are not retained](https://learn.microsoft.com/azure/azure-monitor/logs/custom-logs-migrate) without changing the data collection rule.
- *Cost:* pay-as-you-go listed at $4.30/GB in East US ([Microsoft price API](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20'Sentinel'%20and%20armRegionName%20eq%20'eastus')), plus Function and storage charges. Six quiet repositories should produce little data, but set an Azure budget first. Office 365 audit logs and Defender alerts [are free to ingest](https://learn.microsoft.com/en-us/azure/sentinel/billing).

**Secrets.** Gitleaks is now [feature complete, with security patches only](https://github.com/gitleaks/gitleaks), so prefer TruffleHog for new work.

**Trivy** already runs inside Defender's agentless scan. Its releases and GitHub Actions were [compromised in March 2026](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23). Pin every security action in CI to a full commit SHA.

**Dependency-Track** tracks SBOMs over time. Version 5 [requires PostgreSQL](https://dependencytrack.org/news/dependency-track-5-0/). For six repositories, Dependabot and Defender already report known vulnerabilities.

**Wazuh** overlaps Defender on endpoints and [Microsoft 365 audit logs](https://documentation.wazuh.com/current/cloud-security/office365/monitoring-office365-activity.html). Its one distinctive GitHub feature [needs Enterprise Cloud](https://documentation.wazuh.com/current/cloud-security/github/monitoring-github-activity.html).

**Aikido** is the closest hosted all-in-one with a free tier, but its setup guide [describes only organizations](https://help.aikido.dev/code-scanning/connect-your-source-code/connect-github-account-to-aikido). Its first paid tier is listed at 300 per month.

**Steampipe and Powerpipe** suit ad hoc SQL. Steampipe [queries personal repositories](https://github.com/turbot/steampipe-plugin-github/blob/main/docs/tables/github_my_repository.md), but its audit table [needs an Enterprise plan](https://github.com/turbot/steampipe-plugin-github/blob/main/docs/tables/github_audit_log.md).

**Dropped**

- *Legitify:* targets [repositories inside organizations](https://github.com/Legit-Labs/legitify); last release [July 2024](https://proxy.golang.org/github.com/!legit-!labs/legitify/@latest).
- *Allstar:* organization-oriented, and its [hosted app is retired](https://github.com/ossf/allstar).
- *GUAC:* a [supply chain metadata graph](https://github.com/guacsec/guac), more than this scale needs.
- *Wiz:* [quote only](https://www.wiz.io/pricing).
- *Datadog:* the only free tier found is [infrastructure monitoring](https://www.datadoghq.com/pricing/).

## Metered items to watch

- **GitHub Code Security AI credits:** AI Scan and agentic autofix can consume them [even in public repositories](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security). Personal accounts can [set a budget](https://docs.github.com/en/billing/tutorials/set-up-budgets); choose "Stop usage when budget limit is reached" where offered, because otherwise it only sends email.
- **GitHub Actions:** scheduled scans on private repositories use the plan's [included compute](https://docs.github.com/en/get-started/learning-about-github/githubs-plans).
- **Azure:** Defender plans after trial, and Sentinel ingestion.

## Gaps no reviewed tool closes

1. **Real-time monitoring of a personal GitHub account.** Sign-ins, new tokens and OAuth grants have no documented API or stream. Compensate with a passkey or hardware key, few long-lived tokens, and security log exports.
2. **CI runtime on private repositories.** Harden-Runner's [community tier excludes them](https://docs.stepsecurity.io/harden-runner). zizmor checks workflow files, not what a job does.
3. **One correlated incident across GitHub and Microsoft 365.** Findings can share a portal, but without GitHub audit events there is little to correlate.

## Open questions

- Will Microsoft support personal-account connectors, and what will agentless scanning cost after preview?
- Which `NodeLabel` do repositories use, and does the graph hold their findings or only the asset? The query above should settle the first part.
- Which layer reported the vulnerable npm package? The support matrix ties dependency findings to GitHub Advanced Security, while the agentless page says Trivy supplies them.
- Do private repositories appear in Defender with the same findings as public ones? Only one repository was observed.
- Does the Sentinel webhook connector work from a personal repository, and what does its Function cost when idle?
