# EU AI Act: human-centred governance and accessibility

**Double FW Ltd · Version 0.1.0 · 11 November 2026 · MIT licence**

Understand the EU AI Act, organise its delivery and evaluate what AI means for the people who use, operate or are affected by it. This knowledge base connects legal scope, organisational policy, day-to-day workflows, accessibility, evidence and reporting.

It covers AI in **websites, web apps, native mobile and desktop apps, APIs, back-office systems, workplace tools, voice interfaces, agents, media production, general-purpose models and regulated products**. A website or app is not automatically an AI system. Duties depend on the AI use, operator, EU connection, classification, applicable date and any specific exclusion or sectoral rule.

## Start with your task

| Your question | Start here | What you will produce |
| --- | --- | --- |
| What does the Act mean for people and organisations? | [Human-centred guide](docs/human-centred-guide.md) | An informed understanding of rights, responsibilities and practical choices. |
| Is this system or use in scope? | [Scope and surface coverage](docs/scope-and-surface-coverage.md) | A reasoned applicability record, including product and legacy-system routes. |
| How do we manage delivery? | [Governance runbook](docs/governance-runbook.md) | Policies, owners, repeatable workflows and operational decisions. |
| How can agentic experiences be evaluated alongside governance? | [LGIR+S workflow mapping](docs/governance-runbook.md#rb07--connect-workflows-with-lgirs) | Candidate experience questions and evidence to consider for the actual service. |
| How do we deliver accessibility? | [Accessibility delivery guide](docs/accessibility-delivery.md) | Requirements, methods, test coverage, user research and correction evidence. |
| What obligations need evidence? | [Obligations and evidence map](docs/obligations-and-evidence.md) | A local, role-specific requirement register. |
| How do other laws connect? | [Legal interfaces](docs/legal-interfaces.md) | Separate EAA, WAD, AVMSD, equality, privacy and sector conclusions. |
| Which Double-FW guidance should we use? | [Double-FW delivery map](docs/double-fw-delivery-map.md) | Task-specific routes to public guidance without duplicating it. |
| What should we report? | [Reporting guide](docs/reporting.md) | Management information, service information and correctly routed statutory reports. |
| How should an AI agent use this material? | [AGENTS.md](AGENTS.md) | Bounded source retrieval, drafting, evidence handling and authorised action. |

## First six actions

1. Choose one actual AI use and identify its human service owner.
2. Complete the [system and scope record](templates/system-and-scope-record.md), including the people affected and all connected surfaces.
3. Follow workflows WF01–WF03 in the [runbook](docs/governance-runbook.md) to verify sources, decide applicability and map duties.
4. Plan supplier, risk, data, accessibility and oversight work. Use the [assessment plan](templates/assessment-and-test-record.md).
5. Gather actual evidence, correct material problems and prepare the appropriate decision and reporting records.
6. Maintain the system through changes, complaints, monitoring, incident response and retirement.

An urgent access barrier can be addressed immediately through the service owner's support process while the wider assessment continues.

## Documents and working resources

- [Adoption and GitHub setup](ADOPTION.md).
- [Source register](sources/source-register.md), [dated legal and standards status](sources/legal-and-standards-status.md), and [research basis](sources/research-basis.md).
- [Policy starter](templates/policy-starter.md), [risk and impact record](templates/risk-and-impact-record.md), [supplier record](templates/supplier-and-change-record.md), [decision record](templates/decision-and-corrective-action.md), and [report pack](templates/report-pack.md).
- [Illustrative scenarios](examples/worked-scenarios.md), [contribution guidance](CONTRIBUTING.md), [validation record](VALIDATION.md), [changelog](CHANGELOG.md), and [licence](LICENSE).

## How to read requirements

**Law** means a sourced legal requirement with its role, scope, conditions and application date. **Interpretation** means a reasoned reading requiring the relevant facts. **Recommended practice** means a Double-FW delivery approach that an organisation can adopt. **Evidence** means an observation or authenticated decision from the actual system and context.

Published guidance, a supplier assertion, a passing scan and a completed template answer different questions. None alone establishes complete AI Act compliance. Keep technical accessibility, output quality, fair treatment, human control and remedy as separate findings.

The legal reference date is **11 November 2026**, using the AI Act as amended in July 2026. Check [status](sources/legal-and-standards-status.md) before a live classification, legal claim or standards decision. National and sector rules need local verification.

## For retrieval and agentic workflows

Retrieve the document relevant to the task, its legal anchors, applicability conditions and evidence limits together. Use this repository in isolation or with other Double-FW knowledge bases to inform Skills, RAG systems and MCP-enabled workflows. This documentation does not itself implement an agent runner, integrations, access control, monitoring service or regulator submission mechanism.

## Release and rights

This is an initial knowledge release and proposed organisational operating method. A real organisation must adopt responsibilities, resources and procedures; service-specific legal and technical assessments remain necessary. The package contains blank templates and explicitly illustrative scenarios, with no real participant data or service approvals.

Original Double FW material is available under the [MIT licence](LICENSE), including commercial reuse subject to its conditions. Linked legislation, standards and external repositories retain their own rights. Linking does not relicense those sources or imply their endorsement.


## Hugging Face dataset publication

The [Hugging Face dataset](https://huggingface.co/datasets/GarethFW/EU_AI_Act_accessibility_disability_rights_and_delivery) is published from approved committed sources. Follow the [complete setup and verification guide](huggingface/SETUP.md) to create a dataset-specific token, save the GitHub secret and run the first sync. Manual and weekly publication updates the dataset; it does not recheck legal currency, adopt organisational controls or deploy the regulatory workflows described above. Illustrative scenarios remain in GitHub and are excluded from dataset views.

## About the author

Gareth Ford Williams is a senior leader in accessibility and inclusive design and co-founder of Double FW Ltd. His work spans accessibility, UX, technical standards, assistive technology and inclusive media. At the BBC, he led accessibility and UX work and chaired standards governance, translating research and policy into practical guidance.

## About Double FW Ltd

Double FW Ltd is a UK accessibility and inclusive design consultancy. It helps organisations build accessibility into strategy, governance, brands, products, content and services. Its public repositories provide practical guidance for people and AI-assisted workflows.

## RAG and MCP review package

Use the [RAG review package](RAG%20Server%20Documentation/README.md) for a pinned, reproducible source selection, chunk manifest, task routing and retrieval checks. Default production retrieval is empty until authorised. Use the original committed source and applicable IDs for citations, keep guidance and evidence separate, and follow the existing instructions above. The package does not deploy a server or certify a service.
