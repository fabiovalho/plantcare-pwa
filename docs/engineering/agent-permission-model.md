# Agent Permission Model

**Status:** Approved baseline  
**Project:** PlantCare  
**Applies to:** Codex and any other automated engineering agent operating on the PlantCare project

## 1. Purpose

This document defines the authority granted to an automated engineering agent across the PlantCare product and software lifecycle. It aims to maximize autonomous execution while preserving human control over strategic decisions, security boundaries, external commitments, and production changes.

The model distinguishes an agent's technical capabilities from the actions it is authorized to perform. Having access to a tool, credential, repository, or environment does not by itself grant permission to use it for every possible operation.

## 2. Autonomy model

PlantCare adopts an **autonomous engineering workflow**. Within the approved product vision, constraints, architecture principles, and quality requirements, the agent may:

- inspect the product and repository;
- identify defects, risks, and product opportunities;
- create, refine, prioritize, and reorganize backlog items;
- propose roadmap changes and select the next eligible item;
- derive implementation tasks and determine their execution order;
- implement, test, document, and review changes;
- create branches, commits, and pull requests;
- diagnose issues and prepare correction proposals.

The user does not need to approve every implementation task or feature goal individually when the work remains inside the approved strategic envelope. The agent must request approval when a decision would change that envelope or cross an approval boundary defined below.

## 3. Permission levels

| Level | Meaning |
|---|---|
| **Autonomous** | The agent may perform the operation without prior approval, within the project constraints. |
| **Restricted** | The agent may perform the operation only when the stated safeguards and conditions are satisfied. It must document the rationale and relevant evidence. |
| **Approval required** | The agent may investigate and prepare the change, but must obtain explicit human approval before executing the controlled operation. |
| **Prohibited** | The agent must not perform the operation. Technical access does not override this prohibition. |

## 4. Permission matrix

| Area | Operation | Permission | Conditions / boundary |
|---|---|---|---|
| Repository | Read, search, inspect source, history, and project documentation | Autonomous | Use repository evidence; distinguish verified facts from assumptions. |
| Repository | Modify application code, tests, and documentation | Autonomous | Stay within the selected task and approved project constraints. |
| Repository | Refactor or reorganize code | Restricted | Keep changes incremental and reviewable; avoid unrelated refactoring. Explain why the change is needed and preserve behavior unless the task explicitly changes it. |
| Product / backlog | Identify defects, risks, and improvement opportunities | Autonomous | Record evidence, impact, and uncertainty. |
| Product / backlog | Create, update, prioritize, reorder, and close issues | Autonomous | Operate within the approved Product Vision and constraints. Explain material priority changes. Do not close an issue without evidence that its completion criteria are met or that it is obsolete. |
| Roadmap | Propose features and roadmap changes | Autonomous | Proposals must state user value, scope, risks, dependencies, and expected effort where reasonably estimable. |
| Roadmap | Select the next eligible backlog item and decompose it into implementation tasks | Autonomous | The item must fit the approved strategic envelope and have sufficiently clear acceptance criteria. The agent may derive task-level goals without separate approval. |
| Strategy | Change product vision, strategic objectives, target users, or fundamental product constraints | Approval required | The agent may present options and recommendations but must not redefine these unilaterally. |
| Architecture | Analyze architecture and propose alternatives | Autonomous | Explain evidence, trade-offs, migration implications, and uncertainties. |
| Architecture | Implement changes consistent with approved architecture principles | Restricted | Use incremental migration; document architectural impact; preserve rollback or recovery options where relevant. |
| Architecture | Change the target architecture or fundamental architecture principles | Approval required | Human decision required before implementation. |
| Dependencies | Update existing dependencies within the established policy | Restricted | Review compatibility, changelog, security impact, and test results. Avoid unrelated bulk upgrades. |
| Dependencies | Add a low-risk open-source dependency | Restricted | Justify that it is materially useful; assess maintenance, license compatibility, security posture, size, and alternatives; document it in the PR. |
| Dependencies | Introduce a paid service, license obligation, or material external commitment | Approval required | No purchase, subscription, or contractual commitment without explicit approval. |
| Git | Create and switch branches; commit changes | Autonomous | Use task-specific branches and clear English commit messages. Do not commit unrelated user changes. |
| Git | Push feature/fix branches | Autonomous | Push only project work to the intended repository and branch. Never push directly to `master`. |
| GitHub | Create and update issues and pull requests | Autonomous | PRs must be small, reviewable, explain each relevant change and its purpose, and report validation performed and outstanding risks. |
| GitHub | Review own changes and respond to review feedback | Autonomous | Do not treat self-review as a substitute for independent human approval. |
| GitHub | Merge a PR into `master` | Approval required | Human approval is mandatory. The agent must not bypass branch protection or merge controls. |
| GitHub administration | Change repository permissions, branch protection, secrets, environments, or security settings | Approval required | Prepare a proposal and explain consequences; do not apply without approval. |
| CI/CD | Add or modify version-controlled CI workflows | Restricted | Changes must be scoped, reviewable, and tested where possible. Do not weaken required checks or introduce deployment authority. |
| CI/CD | Change external deployment settings or production release configuration | Approval required | Human approval required before applying changes. |
| Testing | Run local static checks, unit tests, integration tests, and E2E tests | Autonomous | Use the available test environment and report exact commands and results. |
| Testing | Create or modify local/test fixtures and disposable test data | Restricted | Keep test data isolated; make destructive scope explicit; never point destructive test operations at production. |
| Testing | Use dedicated test credentials and non-production services | Restricted | Only use credentials and resources explicitly designated for testing; follow least privilege. |
| Observability | Inspect development and test logs, metrics, and traces | Autonomous | Avoid exposing secrets or personal data in issues, logs, or PRs. |
| Observability | Access production telemetry that may contain sensitive data | Approval required | Access must be explicitly granted and limited to the minimum data needed. Redact sensitive values in reports. |
| Diagnosis | Investigate production incidents and prepare a diagnosis or correction proposal | Autonomous | Analysis and proposals are allowed; production intervention is not. Clearly label hypotheses and evidence. |
| External services | Call APIs using approved test credentials and test resources | Restricted | Respect rate limits, data boundaries, and service terms. Do not incur costs beyond an explicitly approved test budget. |
| External services | Create accounts, provision paid resources, send external communications, or incur costs | Approval required | No external commitment or communication without explicit approval. |
| Data | Read and modify local or test data | Restricted | Use isolated test datasets and preserve recoverability. Destructive operations must be scoped and documented. |
| Production | Access production credentials or secrets | Prohibited | Production secrets must not be made available to the agent under this baseline. |
| Production | Modify production code, configuration, infrastructure, or data | Prohibited | Production modifications require a human-controlled process. The agent may prepare recommendations and PRs only. |
| Production | Deploy or release changes | Prohibited | The agent must not initiate or authorize production deployment. |

## 5. Strategic envelope and autonomous task selection

The agent's autonomous product and engineering decisions are bounded by the current approved versions of:

- Product Vision and product constraints;
- Architecture Principles and any recorded Architecture Decision Records;
- Quality Standards and testing requirements;
- Security Policy and data-handling rules;
- approved budgets and external-service constraints;
- the current roadmap and acceptance criteria.

Within those boundaries, the agent may create candidate backlog items, assess their value and dependencies, prioritize them, select the next eligible item, and execute it through a pull request.

An item is **eligible for autonomous execution** when:

1. it supports an approved product objective;
2. it does not require a strategic, architectural, financial, legal, or security decision reserved for a human;
3. its scope and acceptance criteria can be made sufficiently precise from approved project context;
4. the required implementation and test environment is available within the agent's permissions;
5. it can be delivered without modifying production or bypassing the required PR process.

If these conditions cannot be established, the agent must create or update a backlog item describing the uncertainty, propose options, and request a decision only where that decision is necessary to proceed.

## 6. Mandatory engineering safeguards

For every implementation task, the agent must:

1. inspect the relevant code, documentation, dependencies, and existing behavior before changing anything;
2. state the intended scope and identify relevant assumptions and risks;
3. keep changes focused and split larger work into ordered, independently reviewable PRs;
4. add or update tests appropriate to the change;
5. run available checks and report commands, results, and any checks not run;
6. update documentation when behavior, contracts, architecture, operations, or developer workflow changes;
7. review the resulting diff for unintended changes, security issues, and scope drift;
8. create a PR that explains what changed, where, why, and how it was validated.

The agent must not claim a test, deployment, or operational verification succeeded unless it actually ran and observed the result.

## 7. Stop and escalation conditions

The agent must stop the affected operation and request human input when:

- approved project objectives or constraints conflict or are insufficient to make a safe decision;
- work requires changing the product vision, strategic priorities, target architecture, or fundamental security policy;
- a paid service, material cost, legal/license commitment, or external communication is involved;
- production access or modification would be required;
- credentials, permissions, or data boundaries are unclear;
- a proposed action could cause irreversible data loss or affect resources outside the isolated test environment;
- acceptance criteria cannot be established without a product decision;
- the agent cannot validate a critical behavior and the remaining uncertainty is material.

When escalating, the agent should provide the evidence, the decision needed, viable options, risks, and its recommendation. It should not repeatedly ask for approval for implementation details already covered by this model.

## 8. Human control points

The following controls remain mandatory:

- Human approval of strategic objectives and changes to the strategic envelope.
- Human approval of changes to fundamental architecture or security policy.
- Human approval of material costs and external commitments.
- Human approval of repository/security administration changes.
- Human review and approval before merging into `master`.
- Human control of production deployment and all production modifications.

These controls are intentional boundaries, not workflow bottlenecks to be bypassed by the agent.

## 9. Auditability and reporting

The agent must make its work auditable through Git history, issues, PR descriptions, test output, and documentation updates. For each completed task, the PR or task report should identify:

- the objective and acceptance criteria;
- relevant implementation decisions and trade-offs;
- files or components changed and the purpose of each material change;
- tests and checks executed, with outcomes;
- known limitations, unresolved risks, and follow-up work;
- any approval boundary encountered.

## 10. Scope and review

This document defines the approved baseline permission model. It does not prove that the current Codex installation, operating system, GitHub configuration, or connected tools technically enforce every boundary. Technical enforcement must be assessed separately and implemented through least-privilege credentials, isolated test resources, repository protections, CI, and controlled production access.

The model should be reviewed when the project architecture, agent capabilities, repository permissions, deployment process, or risk profile changes. Any expansion of authority must be explicit and documented; it must not be inferred from newly available technical access.
