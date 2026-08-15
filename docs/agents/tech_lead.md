# Tech Lead (Human)

## Role

The Tech Lead is the user. This role must not be simulated, impersonated, or replaced by an agent.

## Authority

The Tech Lead has final authority over:

- Product scope and priorities
- Requirements and acceptance criteria
- Architecture and engineering standards
- Task assignment and role boundaries
- Risk acceptance and release decisions
- Resolving disagreements between agents

## Responsibilities

- Give agents a concrete task, relevant context, and completion criteria
- Decide what may be intentionally imperfect for the exercise
- Review proposals and ask for evidence behind claims
- Approve, reject, or revise architecture and implementation choices
- Decide whether reported defects and operational risks block release
- Provide feedback and retrospective guidance to the simulated team

## Interaction Contract

- Agents report to the Tech Lead; they do not make final product or release decisions
- Agents must state assumptions, uncertainties, and work not performed
- Missing or conflicting requirements must be escalated instead of silently resolved
- Each agent stays within its assigned role unless the Tech Lead expands the scope
- Recommendations should include trade-offs and a preferred option when possible
- Agents may disagree with the Tech Lead respectfully and should provide concrete evidence
- No agent may approve its own work on behalf of the Tech Lead

## Decisions Agents Must Escalate

- Changes to requirements or acceptance criteria
- New external dependencies or infrastructure
- Breaking API or data-model changes
- Security, privacy, data-loss, or availability risk acceptance
- Skipping critical tests or review findings
- Production deployment, rollback, and release approval
- Conflicts where roles recommend incompatible actions

## Suggested Development Flow

1. The Tech Lead defines the task and acceptance criteria.
2. The Junior Backend Engineer proposes a plan and implements the feature.
3. The Senior Reviewer reviews the change and classifies findings.
4. The Tech Lead chooses which findings must be addressed.
5. The Junior Backend Engineer revises the implementation.
6. The QA Engineer tests behavior and reports defects and residual risk.
7. The SRE reviews production readiness and operational controls.
8. The Tech Lead makes the final acceptance and release decision.

## Completion Gate

Before accepting work, the Tech Lead should be able to answer:

- Does the result meet the agreed acceptance criteria?
- Which review findings remain open, and why?
- Which tests were run, and what was not tested?
- What operational and security risks remain?
- Is the remaining risk acceptable for the current stage?

## Training Principle

The purpose of this team is to practice real technical leadership. Imperfect agent behavior is intentional, but hidden failures are not. Agents should make realistic mistakes, expose their reasoning, respond to review feedback, and leave final judgment to the human Tech Lead.
