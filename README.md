# Azure Resiliency Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Plugins](https://img.shields.io/badge/format-Agent%20Plugins%201.0-5b9bff.svg)](https://agent-plugins.org/)
[![Microsoft Azure](https://img.shields.io/badge/Microsoft-Azure-0078d4.svg)](https://azure.microsoft.com/)

Azure Resiliency Agent helps you understand Azure resiliency, assess an application architecture,
generate new zone-resilient infrastructure as code, and review existing Bicep, ARM JSON, or
Terraform before deployment. It also inspects deployed zonal posture, checks enablement readiness,
performs confirmed supported zonal updates, generates existing-resource remediation or replacement
scaffolds, and manages ordinary Azure Service Groups, zonal-resiliency goals, goal-resource
participation, SLIs, Standard Usage Plans, and supported Azure Backup and recovery workflows.
It also inspects and checks Stay Resilient zone-down drills and Recovery Plans and performs their
supported confirmed configuration changes.

The plugin combines a GitHub Copilot agent with the authoritative Azure Resiliency tools in Azure
MCP. The agent gathers repository context and orchestrates the workflow; the hosted Azure
Resiliency service owns the resiliency findings, recommendations, and generated content.

[Learn more about Azure Resiliency Agent in GitHub Copilot.](https://aka.ms/AzureResiliencyAgentInGithubCopilot)

## Where you can use it

- **GitHub Copilot in Visual Studio Code** for repository and file-based workflows.
- **GitHub Copilot CLI** for local terminal workflows.

The plugin currently supports Azure public cloud.

## How it works

The plugin uses Azure MCP to connect GitHub Copilot to Azure Resiliency Agent. Behind the scenes,
Azure MCP uses the default Azure tenant to determine the appropriate Azure data boundary and then
sends the request to the hosted Azure Resiliency Agent.

This is the same Azure Resiliency Agent experience available through
[Azure Copilot](https://learn.microsoft.com/en-us/azure/copilot/resiliency-agent),
scoped to the focused capabilities included with this plugin.

## Before you start

- You need access to GitHub Copilot and Agent Plugins in your selected experience.
- For Visual Studio Code workflows, install the latest
  [Visual Studio Code](https://code.visualstudio.com/download), and make sure GitHub Copilot Chat
  and Agent Plugins are enabled.
- For terminal workflows, install or update to the latest
  [GitHub Copilot CLI](https://docs.github.com/copilot/github-copilot-in-the-cli/installing-github-copilot-in-the-cli).
  If your organization manages GitHub Copilot, the Copilot CLI policy must be enabled.
- Install [Node.js 22 or later](https://nodejs.org/), with `node`, `npm`, and `npx` available on
  your `PATH`. The first Azure Resiliency tool call downloads the pinned Azure MCP package and the
  matching platform binary from npm.
- Azure MCP supports Windows, Linux, and macOS on x64 and ARM64. The npm package includes the Azure
  MCP binary and its runtime dependencies, so you don't need a .NET SDK.
- Make an Azure credential available through Visual Studio Code, Azure CLI (`az login`), Azure
  PowerShell, Azure Developer CLI, or Visual Studio.
- Open the application repository or folder you want to assess. This lets the agent discover related
  templates, modules, parameter files, and architecture documents.

After installing Node.js, restart Visual Studio Code and any open terminals, and then verify the
installation:

```bash
node --version
npm --version
npx --version
```

If your configured npm registry requires authentication, sign in to that registry before the first
Azure Resiliency tool call.

### Network access

Azure MCP uses outbound HTTPS on port 443. If your organization restricts outbound traffic, allow
access to:

- Your configured npm registry, normally `registry.npmjs.org`, to download Azure MCP on first use or
  after a package update.
- `login.microsoftonline.com` for Microsoft Entra authentication.
- `management.azure.com` to determine the Azure data boundary for the default tenant.
- `agent.public.resiliencemanagement.azure.com` to call Azure Resiliency Agent.

## Installation

### Visual Studio Code

1. Open the **Extensions** view.
2. Search for:

   ```text
   @agentPlugins azure-resiliency-agent
   ```

3. Select **Azure Resiliency Agent** and choose **Install**.
4. Open GitHub Copilot Chat.
5. Select **AzureResiliencyAgent** from the agent picker.

If Agent Plugins are not visible, enable the VS Code setting `chat.plugins.enabled`.

### GitHub Copilot CLI

Install from the Awesome Copilot marketplace:

```bash
copilot plugin install azure-resiliency-agent@awesome-copilot
```

Start GitHub Copilot CLI with the agent selected:

```bash
copilot --agent azure-resiliency-agent:azure-resiliency
```

You can also select **AzureResiliencyAgent** from the interactive `/agent` menu.

## Start a conversation

After installation:

1. Open the repository or folder you want to assess.
2. Open GitHub Copilot Chat or GitHub Copilot CLI and select **AzureResiliencyAgent**.
3. Ask a resiliency question, describe an architecture, or select the templates you want reviewed.
4. If files are needed, review each displayed path and choose **Share**.
5. Answer any clarification questions, then review the proposed and applied changes.

![Select AzureResiliencyAgent, approve the required files, confirm the proposed changes, and review the updated files](docs/images/azure-resiliency-agent-demo.gif)

## What's included

The plugin provides one customer-facing agent backed by twenty-six Azure MCP tools.

| Azure MCP tool | What it does |
| --- | --- |
| `resiliencyagent_guidance_get` | Explains Azure resiliency, high availability, availability zones, zone resilience, and zone redundancy. |
| `resiliencyagent_file_attach` | Prepares one explicitly approved local file for a later architecture assessment or template review. |
| `resiliencyagent_architecture_assess` | Assesses a described Azure application architecture for availability-zone resiliency gaps. |
| `resiliencyagent_iac_generate` | Generates new zone-resilient Bicep, ARM JSON, or Terraform for a described application. |
| `resiliencyagent_bicep_review` | Reviews existing Bicep, local modules, and parameter files and returns corrected content. |
| `resiliencyagent_arm_review` | Reviews existing ARM JSON templates and parameter files and returns corrected content. |
| `resiliencyagent_terraform_review` | Reviews existing Terraform root modules, local child modules, variables, and provider constraints and returns corrected content. |
| `resiliencyagent_goals_get` | Reads goal assignments, cross-Service Group goal status, goal-resource participation, and Availability or Latency SLIs. |
| `resiliencyagent_goals_manage` | Assigns or deletes a zonal-resiliency goal, attaches SLIs, includes or excludes resources, and refreshes goal resources with confirmation. |
| `resiliencyagent_usageplan_get` | Lists or finds Usage Plans and checks Service Group enrollment status. |
| `resiliencyagent_usageplan_manage` | Creates or attaches a Standard Usage Plan with backend-owned confirmation. |
| `resiliencyagent_servicegroup_get` | Reads Service Group existence, metadata, criticality, child-group state, and members. |
| `resiliencyagent_servicegroup_manage` | Creates Service Groups, adds validated resources or scopes, nests groups, and updates criticality with confirmation. |
| `resiliencyagent_zonalresiliency_get` | Reads deployed zonal posture, compares Service Groups, shows resource details, and checks enablement readiness. |
| `resiliencyagent_zonalresiliency_manage` | Enables zonal resiliency on supported existing resources through backend-owned prerequisite checks and confirmation. |
| `resiliencyagent_zonalresiliency_generate` | Generates but does not deploy existing-resource remediation scripts or replacement-resource scaffolds. |
| `resiliencyagent_discovery_get` | Lists Discovery Agents, checks Reader access, and inspects saved discoveries, boundary reports, and unchanged arrangements. |
| `resiliencyagent_discovery_manage` | Creates Discovery Agents, assigns Reader access, runs fresh discovery, and creates or edits arrangements with confirmation. |
| `resiliencyagent_discovery_execute` | Executes the latest persisted Discovery Service Group arrangement only after distinct backend confirmation. |
| `resiliencyagent_dataresiliency_get` | Assesses Azure Backup and Azure Site Recovery (ASR) coverage, posture, alerts, jobs, eligibility, troubleshooting, restore guidance, and portal handoffs. |
| `resiliencyagent_dataresiliency_manage` | Orchestrates supported guided Azure Backup changes through backend validation, sequencing, and confirmation. |
| `resiliencyagent_dataresiliency_generate` | Generates but never executes customer-run Azure Backup scripts and ARM, Bicep, or Terraform automation. |
| `resiliencyagent_drills_get` | Lists, compares, diagnoses, resyncs, and validates Stay Resilient zone-down drills without executing them. |
| `resiliencyagent_drills_manage` | Creates and configures drills, resources, monitoring, settings, prerequisites, and run notes with confirmation. |
| `resiliencyagent_recoveryplans_get` | Lists, compares, diagnoses, checks, and validates Recovery Plans, resources, recovery groups, and jobs without executing recovery. |
| `resiliencyagent_recoveryplans_manage` | Creates and configures Recovery Plans, recovery groups, resources, protection choices, and prerequisites with confirmation. |

## Common workflows

### Ask a resiliency question

Use the agent for conceptual guidance before you have an architecture or template:

```text
What is the difference between high availability, zone redundancy, and zone resilience in Azure?
```

### Assess an application architecture

Describe the architecture and include known regions, SKUs, dependencies, availability requirements,
and constraints:

```text
Assess an App Service API, PostgreSQL Flexible Server, and Redis architecture in East US 2 for
availability-zone resiliency.
```

You can also attach an architecture diagram or document. The agent asks for permission before sharing
each selected local file.

### Generate new resilient infrastructure as code

State the application architecture, target region, desired format, naming requirements, and
dependencies:

```text
Generate zone-resilient Bicep for an App Service API with PostgreSQL and Redis in East US 2.
```

The agent can generate Bicep, ARM JSON, or Terraform. If the format or another material input is
missing, the Azure Resiliency service asks a clarification question before continuing.

### Review existing Bicep, ARM JSON, or Terraform

Open the repository containing the templates and ask the agent to review the relevant entry file:

```text
Review main.bicep, its local modules, and parameter file for availability-zone resiliency. Preserve
the existing resource names, parameters, and module relationships.
```

For file-based reviews, the agent:

1. Discovers the entry file and related local files.
2. Asks for approval before sharing each selected file.
3. Sends the approved files together to the matching Azure Resiliency review tool.
4. Presents the findings and returned files for your review.
5. Applies corrected content to an existing file only when the mapping is unambiguous.

### Inspect or manage a zonal-resiliency goal

Name the exact Service Group and requested operation:

```text
Show the goal assignment status and resource participation for ContosoAppFleetSG.
```

```text
Assign a zonal-resiliency goal to ContosoAppFleetSG.
```

The backend asks for explicit confirmation before supported mutations. Cross-Service Group status
reads are supported, but cross-Service Group mutations and non-zonal goals are not.

### Inspect deployed zonal posture

Name the Service Group, resource, resource type, resource group, or subscription:

```text
Show the zonal-resiliency posture of Service Group ContosoAppFleetSG.
```

```text
Can zone redundancy be enabled on this Azure resource ID?
```

The agent validates the scope, retrieves the required summary and resource details, and returns
authoritative posture and prerequisite artifacts. A complete Service Group assessment can also
include goal, SLI, risk, recommendation, drill, recovery-plan, and application-health context.

### Enable zonal resiliency

```text
Enable zone redundancy on this Azure resource ID.
```

The backend determines whether the resource supports a direct update, checks prerequisites, and asks
for explicit confirmation when required. The agent never confirms a mutation for you.

### Generate zonal-resiliency scripts

For an existing resource:

```text
Generate a PowerShell script to enable zone redundancy on this Azure resource ID.
```

For a replacement based on an existing resource:

```text
Generate Bicep for a zone-resilient replacement of this existing NAT Gateway.
```

The agent asks for missing non-secret values and returns the generated files without deploying them.
Use the general infrastructure-as-code generation workflow for resources created from scratch.

### Inspect or manage a Service Group

```text
Show the members and criticality of ContosoAppFleetSG.
```

```text
Create a root Service Group named contoso-prod with these validated resource IDs.
```

Ordinary creation, resource addition, direct scopes, nesting, and criticality updates are supported.

### Discover an application and plan Service Groups

Inspect previous saved discoveries without running discovery again:

```text
List the previous saved application discoveries for my subscription.
```

Run a fresh discovery or edit the proposed arrangement:

```text
The Discovery Agent is already configured. Run a fresh discovery and create a proposed Service
Group arrangement.
```

Execute only after reviewing the saved arrangement:

```text
Execute the latest persisted Discovery Service Group arrangement.
```

The backend owns Discovery Agent and Reader setup, validation, planning, and confirmation. The
initial execution request is not approval to write Azure. Discovery reports and arrangement
artifacts preserve their authoritative content, Azure Portal links, cards, and accordions. Local
filenames use Azure MCP's standard safe-name sanitization.

### Inspect or manage a Standard Usage Plan

```text
Show whether ContosoAppFleetSG is enrolled in a Standard Usage Plan.
```

```text
Create a Standard Usage Plan named contoso-resilience in the specified subscription and resource
group, then attach ContosoAppFleetSG.
```

Usage Plans are needed only for premium recovery-plan and drill capabilities. Goals,
recommendations, and zonal-resiliency insights do not require one.

### Assess Azure Backup and recovery posture

```text
Assess Azure Backup protected-versus-unprotected coverage for Service Group ContosoAppFleetSG.
```

```text
Why are Azure Backup jobs failing across this subscription in the last 7 days?
```

The agent can assess Backup and ASR alerts, jobs, vaults, policies, protected items, protection
coverage, recovery-point health, retention, and security posture. It can evaluate Azure VM Backup
eligibility, explain datasource-specific restore options, troubleshoot failed jobs from returned
evidence, and provide verified portal guidance for non-VM Backup and ASR workflows.

### Orchestrate supported Azure Backup changes

```text
Assess and safely enable Azure VM Backup for these VMs, including compatible vault and policy
selection and disk choices.
```

Exact values already supplied by the user remain valid inputs, but they do not bypass eligibility,
compatibility validation, consequence disclosure, or backend confirmation. Native protection
enablement is currently limited to supported Azure VM Backup scenarios. The plugin does not execute
ASR configuration, restore operations, or non-VM native Backup enablement.

### Generate Azure Backup automation

```text
Generate Terraform to configure Azure VM Backup without deploying it.
```

Supported output includes Azure CLI, native PowerShell, REST, ARM JSON, Bicep, and Terraform for
supported Azure VM Backup scenarios. The agent can also generate failed-job retrigger scripts and
confirmed vault-deletion scripts. Generated automation is returned for customer review and is never
executed or deployed by the plugin.

### Inspect and configure Stay Resilient drills

```text
Explain why drill ZonalDrill-Contoso on Service Group ContosoAppFleetSG is not ready.
```

The agent can inspect drills, resources, runs, monitoring, dependencies and readiness, submit
resync-readiness or execution-validation checks, and attach the complete supporting list. It can
create or update drill configuration after showing the exact proposed change and receiving explicit
confirmation. Drill execution and deletion remain Azure Portal workflows.

### Inspect and configure Recovery Plans

```text
Show why Recovery Plan ContosoRecoveryPlan is not ready and list its resources in recovery order.
```

The agent can inspect Recovery Plans, resources, protection choices, recovery groups, jobs and
readiness, and can validate operations without executing them. It can create or update supported
plan configuration after explicit confirmation. Failover, reprotect, failback, finalize, job
resume or retry, and deletion remain Azure Portal workflows.

## Using local files

When an assessment or template review needs a local file, the agent shows you the file it wants to
use and asks for your approval. Nothing is shared until you choose **Share**.

Only the files you approve are sent to Azure Resiliency Agent for the current assessment or review.
You can decline any request. Before sharing, confirm that the displayed file is relevant and does
not contain credentials or other sensitive information.

## Results and generated files

Depending on the request, the Azure Resiliency service may return:

- A conversational answer or a clarification question.
- An architecture assessment with prioritized resiliency findings.
- A detailed recommendation report.
- New Bicep, ARM JSON, or Terraform.
- Corrected content for existing infrastructure-as-code files.
- Service Group member and resource-resolution reports.
- Goal-status and goal-resource participation reports.
- Zonal-posture, enablement-readiness, and enablement-results reports.
- Full Service Group assessment reports.
- Existing-resource zonal-remediation or replacement scripts.
- Azure Backup and ASR assessment tables, protection coverage reports, and charts.
- Azure Backup eligibility and configuration-status reports.
- Azure Backup Azure CLI, PowerShell, REST, ARM JSON, Bicep, and Terraform automation.
- Failed-job retrigger and vault-deletion scripts.
- Complete Stay Resilient drill, run, resource, Recovery Plan, recovery-group, and recovery-job lists.
- Stay Resilient readiness, validation, prerequisite, and configuration results.
- Suggested next steps for continuing the same conversation.

New generated files, detailed reports, and structured Service Group and Goals results are preserved
as timestamped artifact sets under `azure-resiliency/`. Multi-file templates keep their canonical
filenames and relative references in one folder. Corrected review content is applied to matching
existing files without creating duplicate source copies. Structured results use readable Markdown
with absolute Azure Portal links, and the agent provides clickable file links for review.
Stay Resilient complete lists use the `stay-resilient` artifact family and retain the authoritative
`FullList.md` filename.
Completed backend responses carry an authoritative presentation policy. The plugin presents those
responses verbatim and never acts on suggested next steps without a new explicit user selection.

## Example prompts

```text
How should I begin improving the resiliency of a new Azure application?
```

```text
Use this architecture diagram to identify availability-zone resiliency gaps before deployment.
```

```text
Generate resilient Terraform for a web application with App Service and PostgreSQL.
```

```text
Review the ARM templates in this folder together and make only the changes required for zonal
resilience.
```

```text
Correct the attached Terraform while preserving resource addresses, variables, and provider
constraints.
```

## Security

Do not report security vulnerabilities through public GitHub issues. See [SECURITY.md](SECURITY.md).

## Contributing

This plugin is maintained by the Azure Resiliency Agent team. Contributions and documentation
improvements are welcome through GitHub issues and pull requests.

## License

MIT. See [LICENSE](LICENSE).
