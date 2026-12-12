---
title: "Field note — CRA Article 14 cascade mapping ships: CORE-PRIM primitives land"
description: "Field note for the CRA Article 14 cascade mapping — deterministic CORE-PRIM primitives now available, closing the CRA supply-chain risk ring. The cra_srp_notify framework PR lands the crosswalk, with byte-parity compilation to n8n, Temporal, and LangGraph."
pubDate: 2026-12-12
author: "The SecOps-NG commons"
tags: ["field-note", "g-01", "g-02", "playbook", "cra", "cra-art-14", "cra-art-14-cascade", "primitives", "cacao", "n8n", "temporal", "langgraph", "digital-commons"]
---


We now have deterministic CORE-PRIM primitives for the CRA Article 14 cascade — a crosswalk mapping CRA requirements to observable security primitives. These primitives close the CRA supply-chain risk ring by providing observable security controls against the Art. 14 provisions on software component integrity and provenance.

- PR #1079 (CORE-PRIM) lands the three-target compile examples (n8n, Temporal, LangGraph) with byte-parity golden tests holding each target against the CACAO v2 source.
- Operators can now measure compliance posture against the Art. 14 supply-chain risk provisions using concrete, auditable security primitives rather than generic checklists.
- The cra_srp_notify content item walks the Art. 14 cascade from software bill-of-materials through to compiled workflow enforcement across the three reference targets.

Three-target byte-parity is the property that matters for a Digital Commons: an operator on n8n can migrate to Temporal or LangGraph without re-arguing CRA conformance with a supervisor. The artifact is the compliance surface; the runtime is a swap.

The practitioner walkthrough maps the Art. 14 cascade step by step: from SBOM generation, through component provenance verification, to compiled workflow enforcement. This walkthrough is published alongside the framework PR and is designed for the operator who needs to discharge Art. 14 obligations under the Cyber Resilience Act.

The CRA Chapter IV reporting surface now has a portable, dated, per-milestone-auditable artifact in the commons — CACAO v2, byte-parity across n8n, Temporal, and LangGraph. The G-01 counter advances against the target of ≥ 25 CACAO v2 playbooks in the commons, and G-02 closes on CRA Art. 14 as a primary anchor with Art. 15 as cross-regime sibling named at the mapping layer.

This field note stands alongside the NIS2 Article 21 self-assessment shipped earlier this week and the GDPR breach-notification ring covered in earlier commons material: three EU regulatory obligations, three portable artifacts, one durable commons.

Read more:
- Framework repository: <https://github.com/secops-ng/secops-ng-framework>
- Merged PR #1079: content(cra_srp_notify): CORE-PRIM — deterministic primitives for the Art. 14 cascade
- Roadmap goals: G-01 (content coverage) and G-02 (regulatory-graph closure)