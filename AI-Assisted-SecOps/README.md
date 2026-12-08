# AI-Assisted SecOps Orchestration with Codex

**Portfolio case study | Security automation, agent orchestration, and defensive engineering**

## [▶ Launch the interactive workflow animation](https://softmetapod.github.io/portfolio/AI-Assisted-SecOps/workflow.html)

**Live browser demo · 22 interactive chapters · No download or installation required.** Explore agent routing, evidence collection, validation, correction loops, and continuous improvement.

## Executive summary

This project documents a security operations architecture in which a lead Codex session scopes investigations and gathers authorized evidence, while specialized restricted workers analyze minimized evidence packets. An independent review checks material conclusions before the lead returns a finding. An optional dependency-aware graph runner coordinates repeatable workflows, and a controlled feedback process turns validated lessons into tested improvements.

The design addresses three common problems: duplicated investigative effort, inconsistent evidence quality, and the risk of giving autonomous agents unnecessary access to sensitive systems. The objective is to improve analyst efficiency without treating AI-generated conclusions as authoritative or allowing unrestricted production changes.

> Publication scope: this is a sanitized architectural case study and clean-room build guide, based on a project-local implementation described in a private reference. It is not the employer's configuration, source code, permissions, incident evidence, or a deployable copy of that environment. All examples are fictional. No operational performance claims are made.

## Explore the project

- [Build and implementation guide](BUILD.md) — from discovery and role design to isolation, orchestration, validation, and recovery.
- [Live interactive workflow animation](https://softmetapod.github.io/portfolio/AI-Assisted-SecOps/workflow.html) — browser-based simulation with chapter selection, playback, speed controls, and animated evidence flow. [HTML source / offline version](workflow.html).
- [Validation and operational checklist](BUILD.md#8-validation-and-acceptance) — tests and evidence requirements for deployment.

## Architecture

```mermaid
flowchart TD
    U[Analyst request] --> L[Lead Codex session]
    L -->|Simple question| F[Final response]
    L -->|Material investigation| S[Authorized source collection]
    K[Approved knowledge and skill catalog] --> L
    S --> P[Minimized redacted evidence packet]
    P --> W[Restricted specialist review]
    W --> R[Independent evidence review]
    R -->|Material gap within scope| S
    R -->|Sufficient evidence or explicit uncertainty| F
    F --> O[Sanitized outcome record]
    O --> T[Propose and test improvement]
    T --> V[Independent review and approval]
    V --> K
```

### Two separate layers

| Operational responsibility | Purpose |
|---|---|
| Lead | Scope, route, authorize source reads, reconcile evidence, deliver the answer. |
| Investigation | Reconstruct alerts and incidents across authorized endpoint, identity and cloud evidence. |
| Exposure | Assess vulnerabilities, threat relevance and asset ownership. |
| Engineering | Design and test defensive detection changes and automation. |
| Validation | Review material claims and verify remediation against current evidence. |

The responsibilities are not five independently privileged agents. The lead coordinates them using shared skills and, when appropriate, five illustrative worker roles: general evidence reviewer, triage, identity, endpoint, and cloud. Workers receive bounded packets, not unrestricted connector credentials.

### Skills and knowledge

Reusable capabilities include finding triage, explicitly invoked cybersecurity investigation, asset ownership mapping, threat intelligence enrichment, detection engineering, detection validation, and remediation validation. Knowledge retrieval suggests prior pivots; it does not establish that a current alert is benign.

### Example: repeated benign deployment alert

A fictional cloud IAM detection repeatedly fires during approved deployment activity. The lead retrieves current source evidence and compares it to validated historical observations. A restricted cloud reviewer assesses the packet. The validation step challenges the deployment explanation and requests any material missing records. After the analyst receives a supported disposition, a sanitized outcome can inform a candidate detection improvement.

Engineering can propose a narrowly scoped tuning change and replay benign and suspicious fixtures. Independent review must check detection coverage and approval requirements before promotion. A historical benign classification is never a blanket suppression rule.

### Example: remediation validation

For one fictional ticket, the lead identifies the original finding, the affected resource, and the deployed artifact. A deterministic supplied-evidence projection can check identifier consistency and summarize provided records without making network calls. It cannot establish that the control is fixed. A verdict requires corroboration with applicable current native evidence. Ticket comments remain drafts unless separately authorized.

## What makes this security engineering rather than a chatbot

- Separation of authorized source collection from restricted analysis.
- Explicit evidence provenance, uncertainty, and scope.
- Bounded dependency-aware execution and correction loops.
- Independent evidence review, not self-certification.
- Reusable skills and a controlled learning ledger.
- Regression and negative-fixture testing before promotion.
- Recovery and rollback checkpoints.

## Verification and limitations

The underlying project-local configuration was described as having completed synthetic worker checks, offline graph and learning checks, and a bounded read-only validation handoff. This portfolio does not reproduce or independently verify those workplace results. The interactive demo is a simulation, not an agent runtime or a live connector integration. The build guide specifies how to verify a separate implementation; hosted runtime isolation, provider grants, and live paths must be verified individually. No claim is made that the underlying model is retrained by feedback.

## Technologies

OpenAI Codex, Python, MCP-style integrations, structured JSON evidence, dependency graphs, Markdown, Mermaid, HTML/CSS/JavaScript, defensive security testing.

## Responsible use

Use only systems and data you are authorized to access. Keep credentials in approved stores; do not copy production evidence, private configuration, session histories, or internal identifiers into a public repository. All published examples are synthetic.
