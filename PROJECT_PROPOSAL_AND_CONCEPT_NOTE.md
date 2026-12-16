# Genie AI Command Centre
## Project Proposal and Concept Note

**Document type:** Project proposal / concept note  
**Architecture baseline:** 2.0  
**Document status:** Proposed baseline for engineering review  
**Prepared for:** Genie Solutions / geniesol  
**Repository:** `geniesol/genie-ai-command-centre`  
**Intended audience:** Owner, project sponsor, system architect, developers, AI engineers, security reviewers, DevOps engineers and future maintainers

---

## 1. Executive summary

Genie AI Command Centre (GACC) is proposed as a central platform for managing AI models, AI subscriptions, API providers, projects, workflows, development agents, independent verification, approvals and expenditure.

The project responds to a practical problem: AI work is currently distributed across several AI products, coding environments, model providers, documents, repositories and automation tools. This creates fragmented project context, repeated manual coordination, limited visibility into cost and difficulty verifying whether AI-generated work is correct.

GACC will provide one controlled workspace from which an authorised user can:

1. Manage multiple projects and their knowledge.
2. Select an AI model manually or use policy-based model routing.
3. Use supported subscription-based coding clients where permitted.
4. Use provider APIs for automated model calls.
5. Run multi-step workflows involving different AI models.
6. Independently review important AI-generated deliverables.
7. Execute deterministic tests and collect evidence.
8. Approve, reject or request revision of work.
9. Coordinate code changes through GitHub and controlled deployment workflows.
10. Monitor subscription expenditure, API usage, cloud costs and task-level economics.

The system is intended initially for internal use by Genie Solutions. Public multi-tenant SaaS functionality and customer billing are outside the first release.

The platform must be built as a governed development and automation system—not merely a multi-model chat interface.

## 2. Background and rationale

The organisation uses multiple AI products and development environments, including ChatGPT/OpenAI, Claude/Claude Code, Google Gemini/Antigravity and other model providers.

The work spans several areas:

- IICRS website and digital operations.
- Genie Learning and its learning platform.
- CRM and admissions systems.
- AI-assisted software and SaaS development.
- Website audits and optimisation.
- Research, documentation and content development.
- Marketing and workflow automation.
- Future internal applications.

The current fragmented approach creates the following operational problems:

### 2.1 Fragmented project context
Project instructions, decisions, specifications, source code and AI conversations are stored in different places. Each new AI session may lack the full context and repeat previous work.

### 2.2 Manual model selection
The user must decide which AI product is most appropriate for each task. That decision is often based on familiarity rather than measured performance.

### 2.3 Inconsistent verification
An AI-generated architecture, code change or research report may be accepted without an independent review or executable evidence.

### 2.4 Subscription and API confusion
Consumer subscriptions and API billing are different products. Without a central ledger, usage, quotas, estimated costs and actual invoices can be confused.

### 2.5 Weak workflow continuity
Multi-step projects require manual handoffs between models, tools, files and repositories. Failed runs and revisions are difficult to reconstruct.

### 2.6 Limited governance
There is no single place to see who or which agent performed an action, which instructions were used, what was reviewed and what was approved.

GACC addresses these issues through a central control plane, model gateway, workflow engine, evidence system and project-level governance.

## 3. Vision and mission

### Vision
Create a unified AI operating environment that can coordinate multiple models and tools to execute complex business and software tasks reliably, economically and transparently.

### Mission
Make AI-assisted work repeatable, reviewable, secure, project-aware and measurable.

### Core design principle
**AI may propose and execute bounded work; policy, evidence and authorised humans determine what is accepted and released.**

## 4. Project objectives

### 4.1 Primary objectives
1. Provide one dashboard for all authorised projects.
2. Connect multiple AI providers through a controlled model interface.
3. Preserve existing subscriptions through official supported interfaces.
4. Use API access for autonomous backend workflows.
5. Route tasks according to capability, policy, quality, cost and availability.
6. Orchestrate multi-agent workflows with durable state.
7. Independently check important outputs.
8. Require evidence-based approval for high-risk work.
9. Connect GitHub and isolated coding environments.
10. Track expenditure and usage transparently.

### 4.2 Secondary objectives
1. Create reusable workflow templates.
2. Build a benchmark dataset to compare models on actual organisational tasks.
3. Establish a reusable project knowledge structure.
4. Reduce repetitive manual coordination.
5. Improve traceability and handover between AI models and developers.
6. Create a foundation that may later support commercialisation.

### 4.3 Non-objectives for the initial release
The MVP will not:
- Replace every native AI application.
- Turn consumer subscriptions into unrestricted APIs.
- Provide unrestricted autonomous access to production.
- Allow agents to install arbitrary tools or extensions.
- Become a public multi-tenant SaaS product.
- Include customer subscription billing.
- Build its own foundation model.
- Require a dedicated GPU for model inference.
- Deploy every proposed infrastructure component without demonstrated need.

## 5. Intended users and stakeholders

| Role | Responsibilities |
|---|---|
| Owner / Project Sponsor | Business direction, budgets, high-risk approvals and final acceptance |
| System Administrator | User access, provider configuration, security settings and operations |
| Project Manager | Project workspaces, task definitions, priorities and milestones |
| Developer | Code implementation and technical corrections |
| Reviewer | Independent review of specifications, code and evidence |
| Read-only Stakeholder | View authorised project progress and reports |
| AI Agent | Execute a narrowly scoped task with controlled tools and permissions |
| Operations Administrator | Monitoring, backup, deployment and incident response |

Initially, the system may be operated by one owner with a small number of authorised collaborators. The role model must nevertheless support future team growth.

## 6. Project portfolio

Initial workspaces:

### 6.1 IICRS
- Website development and maintenance.
- Admissions CRM.
- LMS.
- Live classroom integrations.
- Course and content systems.
- SEO/AEO/GEO audits.
- Security and technical reviews.

### 6.2 Genie Learning
- Website and LMS.
- Learning applications.
- Student/faculty workflows.
- AI-enabled learning features.
- Administration and integrations.

### 6.3 AI Marketing Systems
- Campaign planning.
- Content and creative generation.
- SEO and analytics workflows.
- Publishing and notification automation.

### 6.4 SaaS Products
- Product requirements.
- Architecture.
- Development.
- QA and security.
- Release management.

### 6.5 Other Projects
A flexible workspace for future websites, applications, research or business systems.

Each workspace must have independent permissions, repository allowlists, project instructions and data-classification rules.

## 7. Principal use cases

### Use Case 1 — Multi-model research
A user submits a research question. The platform classifies the task, selects approved models, gathers source-backed results, compares findings and produces a consolidated report.

### Use Case 2 — Architecture creation and verification
1. User submits requirements.
2. Maker model creates architecture.
3. Checker model independently reviews the original requirements and architecture.
4. Evidence checks validate schema and completeness.
5. A third model is used if there is a material disagreement.
6. Owner approves or rejects the artifact.
7. Accepted architecture is versioned and locked as the baseline.

### Use Case 3 — AI-assisted software development
1. Task is linked to an approved specification.
2. Coding agent works in an isolated environment.
3. Changes are committed to a task branch.
4. Automated tests run.
5. Independent reviewer inspects code and test evidence.
6. Pull request is created.
7. Required CI checks and human review apply before merge.

### Use Case 4 — Website and SEO audit
The platform retrieves permitted site content and project standards, assigns technical and content reviews, checks findings for evidence and produces a prioritised report. Website modifications remain approval-gated.

### Use Case 5 — Document production
The platform retrieves approved project context, drafts a document, checks factual and structural quality and stores the accepted version with its review history.

### Use Case 6 — Cost monitoring
The platform aggregates fixed subscription charges, API usage estimates, provider-reported usage, actual invoices and infrastructure charges without misrepresenting estimates as actual spend.

## 8. Product capabilities

The application will contain the following principal modules:

1. Command Dashboard.
2. Project and Workspace Manager.
3. Task and Workflow Manager.
4. AI Provider and Model Registry.
5. Subscription and API Connection Manager.
6. Intelligent Model Router.
7. Agent Execution Manager.
8. Verification and Evidence Centre.
9. Approval Centre.
10. GitHub Development Centre.
11. Knowledge and Artifact Repository.
12. Cost and Usage Intelligence.
13. System Monitoring.
14. Audit and Governance Centre.
15. Administration and Security Settings.

Detailed functional requirements are maintained in `docs/product/PRD.md`.

## 9. Proposed technology strategy

The selected baseline is:

| Layer | Technology | Purpose |
|---|---|---|
| Web UI | Next.js + TypeScript | Dashboard and user interaction |
| Backend | Fastify + TypeScript | Application API and policy enforcement |
| Architecture | Modular monolith | Lower operational complexity |
| AI workflows | LangGraph.js | Stateful multi-agent orchestration |
| API gateway | LiteLLM | Approved API provider routing |
| Native agent integration | Official supported CLIs / ACP | Subscription-aware coding-tool execution |
| External automation | n8n | Webhooks, notifications and external integrations |
| Database | PostgreSQL + Prisma | Business records and audit metadata |
| Durable dispatch | AWS SQS + DLQ | Background task delivery |
| Artifact storage | Amazon S3 | Documents and generated artifacts |
| Identity | Amazon Cognito + MFA | Human authentication |
| Secrets | AWS Secrets Manager + KMS | Secret storage and encryption |
| Runtime | AWS ECS Fargate | Application and worker hosting |
| CI/CD | GitHub Actions | Build, test and deployment gates |
| Observability | OpenTelemetry + CloudWatch | Logs, metrics and traces |

The platform will start as a modular monolith with separately isolated workers. Microservices will only be introduced where measured workload, security isolation or deployment needs justify them.

## 10. Subscription and provider approach

The platform must maintain distinct access paths.

### API-based providers
Use provider-issued API credentials through LiteLLM for supported OpenAI, Anthropic, Gemini, DeepSeek and other APIs.

### Consumer subscriptions
Use official supported native clients only:
- Claude Pro through supported Claude Code functionality.
- Antigravity through its unmodified supported CLI or ACP interface.
- ChatGPT subscription capabilities through supported Codex sign-in where eligible.

The product must not scrape browser cookies, extract OAuth tokens, pool subscription credentials across unauthorised users or convert consumer entitlements into general-purpose inference APIs.

The user's currently stated subscriptions are:
- Claude Pro: ₹1,999/month.
- Google Antigravity: ₹1,999/month.
- Known combined fixed subscription charge: ₹3,998/month.

This is not a complete runtime budget. API charges, AWS infrastructure and other licences are separate.

Provider terms, product access methods, model catalogues and prices must be rechecked against official documentation during implementation and before production release.

## 11. Independent verification philosophy

The product will use a Maker–Checker–Evidence–Approval framework.

- Maker creates the deliverable.
- Checker independently evaluates the original requirements and deliverable.
- Evidence engine executes deterministic checks.
- Arbitrator is invoked only for material disagreements or high-risk decisions.
- Human owner approves high-risk architecture, code merges and production actions.

A model-generated PASS is never sufficient on its own.

The Checker must cite requirements, file locations, test cases or other evidence. Missing evidence must result in CONDITIONAL or FAIL, not automatic approval.

## 12. Security and governance principles

1. Least-privilege user and agent identities.
2. Project-level access isolation.
3. No secrets in prompts or frontend code.
4. Approved tool registry and argument validation.
5. Isolated execution for generated or untrusted code.
6. Restricted provider gateway and outbound network.
7. Immutable artifact versions and approval hashes.
8. Human approval for high-risk actions.
9. Encrypted storage and backups.
10. Prompt-injection and privilege-escalation testing.
11. Provider data-processing and retention review.
12. Incident response and credential rotation.
13. Audit trail for all privileged actions.
14. No automatic approval after timeout or provider failure.

## 13. Delivery strategy

The programme is planned in seven phases over approximately 10–12 weeks for a hardened initial production release, subject to scope and test outcomes.

- Phase 0: Requirements and architecture.
- Phase 1: Platform foundation.
- Phase 2: Provider integration.
- Phase 3: Workflow orchestration and routing.
- Phase 4: Verification and approval.
- Phase 5: Development Centre and GitHub.
- Phase 6: Cost, monitoring and security.
- Phase 7: Pilot and production release.

An internal MVP may be available earlier. A prototype or MVP must not be represented as production-ready until the relevant security, recovery and acceptance tests pass.

## 14. Cost philosophy

The business case is based on using AI-assisted development and existing subscriptions where technically and contractually permitted.

Cost reporting must distinguish:

1. Existing consumer subscriptions.
2. Additional consumer subscriptions.
3. Metered API usage.
4. AWS compute and managed services.
5. Storage, networking and data transfer.
6. Automation and observability licences.
7. Security and other third-party services.
8. Actual invoices and taxes.

The cost model will be developed from measured workload assumptions: task volume, model mix, input/output tokens, concurrency, retries, retention, availability target and deployment configuration.

No unsupported fixed total cost is claimed in this concept note.

## 15. Success measures

The platform will be evaluated using:

- Percentage of critical actions with complete audit records.
- Percentage of tasks with explicit acceptance criteria.
- Independent review coverage by risk category.
- Deterministic test pass rate.
- Number of approval bypasses (target: zero).
- Cross-project data leakage (target: zero).
- Unauthorised production changes (target: zero).
- API spend forecast versus actual.
- Average cost per completed task.
- Workflow recovery success.
- Model routing quality against benchmark datasets.
- User task completion time.
- System availability and recovery test results.

The 9+/10 quality objective can only be awarded after measurable testing. It is not a pre-build claim.

## 16. Key risks

- Provider terms or subscription interfaces change.
- API model quality or pricing changes.
- Prompt injection causes inappropriate tool use.
- Coding agent obtains excess permissions.
- Cost is inflated by retries or oversized context.
- Workflow state is lost or side effects are duplicated.
- Project knowledge leaks across workspaces.
- Gateway or dependency compromise.
- n8n licensing limits future commercial use.
- Infrastructure complexity exceeds operational capacity.

Each risk has a defined mitigation in `docs/security/THREAT_MODEL.md` and the project risk register to be maintained during implementation.

## 17. Decisions required from project sponsor

Before implementation:
1. Confirm internal-only initial scope.
2. Confirm project workspaces and initial authorised users.
3. Approve data classification and retention policy.
4. Approve provider integrations and API budget.
5. Confirm AWS account, region and environment approach.
6. Confirm GitHub repository and branch governance.
7. Approve the final architecture baseline.
8. Approve MVP acceptance criteria.

## 18. Proposal conclusion

Genie AI Command Centre is a practical internal platform proposal intended to make AI-assisted project work more coordinated, governed and measurable.

The system should not attempt to automate every decision. It should automate repeatable work, route tasks intelligently, collect evidence, prevent unauthorised actions and keep humans responsible for high-impact decisions.

The first release should prove one complete lifecycle: task definition, model execution, independent review, deterministic validation, human approval, GitHub-controlled implementation and auditable cost records.

Only after that lifecycle works reliably should the platform expand to additional projects, workflows and commercial capabilities.

---

**Document control:** This concept note is a project proposal. The approved requirements, architecture decisions, security policy and acceptance criteria in the linked repository documents govern implementation where details differ.
