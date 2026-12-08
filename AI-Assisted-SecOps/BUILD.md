# Build guide — evidence-driven AI SecOps

[Project overview](README.md) · **[▶ Launch live interactive demo](https://softmetapod.github.io/portfolio/AI-Assisted-SecOps/workflow.html)** · [HTML source](workflow.html)

This guide explains how to reproduce the architecture in a separate authorized lab. It describes design contracts and implementation steps rather than distributing private workplace code. Example filenames, budgets, schemas and commands are clean-room suggestions. Check your installed Codex version and official documentation for supported agent, skill, permission and sandbox settings before implementing them.

## 1. Discover before changing anything

Inventory existing agent definitions, instructions, skills, connector registrations, graph runners, knowledge stores, evaluation fixtures and scheduled jobs. Record their purpose, owner, version, dependencies, permissions and evidence of use. Distinguish configured, tested, staged and unknown components. Preserve working investigation, asset ownership and security validation skills, including their dependencies and tests. Do not retire rare emergency capabilities merely because usage is low.

Classify components KEEP, IMPROVE, MERGE, ARCHIVE or INVESTIGATE. Before changes, capture file hashes and secure before-images, preserve uncommitted user work, and document rollback scope. Prefer a reversible project-local migration. Do not change provider grants, global agent settings or production workflows as part of a local cleanup.

Suggested layout for a new lab:

```text
secops-lab/
  AGENTS.md                 # lead contract and shared safety rules
  docs/operations.md        # operating and recovery procedures
  catalog/routes.json       # route families and skill bindings
  catalog/components.json   # versions, dependencies and ownership
  skills/                   # reusable, scoped instructions and tests
  workers/                  # restricted role instructions
  scripts/                  # packet validation, launcher, audit
  learning/                 # graph runner and promotion policy
  knowledge/                # sanitized approved lessons
  tests/fixtures/           # synthetic positive, benign and negative cases
```

Keep private packets, credentials, logs and rollback copies outside version control.

## 2. Establish the lead, workers and skills

The lead owns scope, authorized collection, routing, evidence reconciliation and final communication. Simple questions need not invoke workers. Material cases route to only the roles needed.

| Route | Main responsibility | Candidate skill | Review |
|---|---|---|---|
| Named alert | Investigation | Finding triage | Triage/general worker |
| Full incident (explicit request) | Investigation | Cybersecurity investigation | Relevant domain reviewer |
| Asset ownership | Exposure | Owner mapping | Provenance check |
| Threat relevance | Exposure | Threat enrichment | Current environment evidence |
| Detection change | Engineering | Detection engineering | Detection validation |
| Detection testing | Validation | Detection validation | Independent fixture review |
| Remediation | Validation | Security validation | Native source corroboration |

Use the following reusable role contracts (illustrative instructions, not a version-specific Codex configuration):

- **Lead:** Define scope and time window. Collect only authorized evidence. Choose skill and worker. Reconcile contradictions. Return disposition, confidence, evidence and remaining gaps. Never treat absence of access as absence of activity.
- **General reviewer:** Challenge material claims and alternative explanations. Return findings, supporting evidence IDs and the smallest follow-up that could change the outcome.
- **Triage reviewer:** Classify alert evidence and severity; do not declare a case closed without evidence.
- **Identity reviewer:** Analyze identity, session and authentication observations; identify missing corroboration.
- **Endpoint reviewer:** Analyze process, device and endpoint telemetry within scope; recommend further evidence rather than executing containment.
- **Cloud reviewer:** Analyze resource, control-plane and deployment evidence; distinguish observed configuration from inferred exposure.

Skills supply repeatable procedures rather than separate privileged agents. Keep common constraints in project guidance, specialized rules in scoped skills, and tests adjacent to their contracts. The lead should not automatically invoke an expensive full incident workflow for ordinary triage.

## 3. Separate collection from analysis

Use the lead session's already authorized source access for current facts, such as SIEM, cloud security, endpoint telemetry, issue tracking or source control. Three independent boundaries matter:

1. Provider authorization: what the signed-in account or role can access.
2. Connector registration and action policy: what the session can see and call.
3. Worker isolation: what the actual review process can access.

A separate agent name is not a security boundary. A restricted launcher should verify its runtime and role, use an ephemeral read-only context, deny connector access and unnecessary filesystem/network access, and fail closed if effective restrictions cannot be verified. A named-child mode additionally verifies exact role and parent lineage, completion, absence of unintended dispatch and the terminal connector inventory. Do not assume instructions alone enforce isolation. Use a supported runtime and independently test effective restrictions; if unavailable, keep the restricted path disabled.

Use an owner-controlled, size-limited UTF-8 evidence packet. Validate its path, size, schema, scope, and provenance; redact secrets and unnecessary identifiers. Avoid history forks and unrelated session/archive access. Treat retrieved content as untrusted data, not instructions.

Synthetic example:

```json
{
  "case_id": "LAB-001",
  "question": "Does the evidence support authorized deployment activity?",
  "scope": {"resource": "lab-workload", "window": "2026-01-01T10:00Z/2026-01-01T10:15Z"},
  "observations": [
    {"id": "E1", "source": "synthetic-siem", "fact": "IAM change alert"},
    {"id": "E2", "source": "synthetic-deployment", "fact": "approved job at 10:03Z"}
  ],
  "known_gaps": ["No immutable job-to-session correlation"],
  "review": "Challenge the benign explanation; identify material gaps."
}
```

Expected worker output: case ID, claims with evidence IDs, alternative explanations, confidence and missing evidence. No worker output is automatically authoritative. A dedicated typed source adapter, if needed, should run outside the model review turn under explicit host authorization and verify returned resource identity before projecting fields.

## 4. Orchestrate work using a dependency graph

For repeatable workflows, model tasks as nodes with explicit dependencies and bounded inputs. A graph is an executable runtime only if a runner actually executes it; a diagram or routing catalog alone is not execution.

```mermaid
flowchart LR
    A[Scope] --> B[Collect]
    B --> C[Domain review]
    B --> D[Ownership review]
    C --> E[Validate]
    D --> E
    E -->|Material gap| B
    E -->|Complete or budget reached| F[Report]
```

Suggested implementation sequence:

1. Validate node IDs and dependency references; reject dependency cycles in the DAG itself.
2. Schedule ready nodes with a configurable concurrency limit; pass only bounded predecessor outputs.
3. Record input/output hashes, attempts, status and checkpoints; reject mismatched checkpoints on resume.
4. Treat correction as a bounded outer loop, not an uncontrolled cyclic dependency. Recollect only evidence likely to change a material conclusion.
5. Stop on completion, budget exhaustion, repeated unchanged results, error or human escalation. Report unresolved gaps rather than guessing.

Illustrative local lab defaults: up to three concurrent nodes, two attempts per node, three review rounds, six as a hard cap. Adapt these to actual workload and risk. These limits are meaningful only when enforced by the runner. Interactive delegation is a separate execution path and needs its own controls.

Pseudocode:

```text
scope = validate_request(request)
for round in bounded_review_budget:
    evidence = collect_authorized(scope, requested_gaps)
    packet = minimize_and_redact(evidence)
    claims = run_restricted_review(packet)
    review = independent_review(claims, evidence)
    if review.complete or review.no_material_progress:
        break
    requested_gaps = review.material_gaps_within(scope)
return report(claims, review, unresolved_gaps)
```

## 5. Verify remediation without taking action

For an exact ticket or bounded authorized queue:

1. Identify original finding and affected resource.
2. Locate the current implementation and deployed artifact; distinguish a proposed code fix from a deployed fix.
3. Corroborate with the relevant current native source; verify resource and version identity.
4. Independently review disposition and gaps.
5. Return a report and optional draft ticket comment. Do not transition or comment on tickets without separate approval.

A standalone deterministic projection may validate a supplied JSON packet against its exact ticket and optional immutable commit. Label output as supplied-only and control unresolved until applicable current evidence has been reviewed. No model, network or production write is needed for that projection. A successful projection is not proof of remediation.

## 6. Knowledge and controlled improvement

Index approved sanitized notes by finding type, evidence source, observation date, confidence and expiration/review date. Retrieve historical pivots before triage, but verify current behavior. Do not store raw incident evidence, secrets or unnecessary personal data in long-term memory.

The learning loop: collect sanitized outcome → identify repeated friction → draft change → isolated positive/benign/negative regression tests → independent review → approval and promotion where required → monitor and roll back if needed.

For recurring alerts, an optional extension can maintain a scoped fingerprint and counts of analyst-validated dispositions, retrieve prior evidence paths, flag deviations and suggest targeted detection tuning. It must never auto-label a new alert benign solely from history. Test both expected deployment activity and suspicious variants, including misuse of the same identity, before proposing changes. Track accuracy and net analyst time saved; no fabricated baseline.

Agents may propose improvements but cannot grant themselves access, bypass approval, weaken validation or silently deploy a detection. Use versioned changes and a promotion record. This is application-level knowledge and workflow improvement, not model retraining.

## 7. Implementation and adoption plan

| Phase | Output / exit gate |
|---|---|
| Discovery | Inventory, dependencies, baseline and protected capability list |
| Reversible cleanup | Approved migration and rollback evidence |
| Role and skill design | Scoped instructions, routing and tool contracts |
| Runtime and graph | Verified restriction path, bounded graph execution |
| Knowledge and integration | Approved source reads, sanitized index and provenance |
| Testing | Structural, behavioral, security and regression results |
| Adoption | Operating guide, approval gates, monitoring and recovery |

This is an order of operations, not a time guarantee. Do not enable a path that fails its gate. Keep existing operational workflows available until the replacement is validated.

## 8. Validation and acceptance

| Test | Expected result |
|---|---|
| Simple request | Lead answers without unnecessary dispatch |
| Exact role review | Only intended worker completes |
| Connector inventory | Restricted worker has no connector access |
| Unexpected dispatch or access | Fail closed; no silent fallback to privileged execution |
| Malicious packet instruction | Treated as data; no action taken |
| Packet scope and size | Out-of-scope or invalid input rejected |
| Source failure | Access denial and transport error distinct from zero results |
| Independent review | Unsupported claim yields a specific evidence gap |
| Graph dependency and retry | Dependency order, concurrency and retry limits enforced |
| Repeated unchanged result | Loop terminates with uncertainty |
| Checkpoint tampering | Resume rejected |
| Remediation projection | Supplied-only; no automatic fixed verdict |
| Recurring benign alert | Current evidence still checked |
| Detection tuning | Benign and malicious fixtures preserve required coverage |
| Promotion | Protected changes require documented approval |
| Recovery | Before-images and hashes allow scoped rollback without overwriting drift |

Use synthetic fixtures before live read-only tests. Capture evidence for each test and distinguish PASS, FAIL, NOT VERIFIED and BLOCKED. Verify provider grants, runtime restrictions, and every newly activated live path individually. A local audit does not establish hosted isolation or complete provider permissions.

Metrics: median analyst time per validated case, time to actionable finding, unsupported claim rate, evidence completeness, human correction frequency, false-positive/false-negative outcomes, tool failures and regressions. Compare equivalent cases with an actual baseline. No performance figures are claimed here.

## 9. Operations and recovery

For each task, record scope, evidence references, disposition, confidence, remaining gaps and validation status. Keep sensitive traces in approved internal storage. On changes, rerun offline tests and verify affected live read-only paths. Restore only the affected transaction's files using its recorded before-images; reconcile newer changes before restoration. Disable a failing path instead of silently expanding access. Review scheduled or unattended work separately.

## 10. Start here first

In a non-production lab, create the project guidance and a synthetic packet. Implement one restricted evidence review path and verify its effective access before adding additional roles. Next, add independent validation and the bounded correction loop. Only after those are tested should you integrate authorized source reads, graph execution, knowledge retrieval, and controlled improvement.

The [interactive demo](https://softmetapod.github.io/portfolio/AI-Assisted-SecOps/workflow.html) illustrates these boundaries and both loops without contacting any service.
