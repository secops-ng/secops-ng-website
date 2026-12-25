---
title: "NIS2 incident-handling rulebooks crosswalk lands in the framework"
description: "The framework now maps each of the nine NIS2 operational incident-handling rulebooks, section by section, to the playbooks that exercise it, and records the one rulebook with no playbook counterpart as an explicit gap."
pubDate: 2026-11-09
author: "The SecOps-NG commons"
tags: ["field-note", "nis2", "crosswalk", "incident-response", "framework"]
---

The framework now carries a crosswalk to the NIS2 operational incident-handling rulebooks (PR #1040). The Luxembourg NIS2 competent authorities and CSIRTs publish *Operational guidance for incident handling* as nine rulebooks under CC BY 4.0, in the [`nis2-rulebooks`](https://github.com/nis2-rulebooks/nis2-rulebooks) repository. Rulebook 0 covers triage and routing, and Rulebooks 1 to 8 each cover one incident class. The guidance is prose for a responder. The crosswalk says, for each section of each rulebook, which of our playbooks exercise it.

The mapping lives in `content/mappings/nis2/incident-handling-rulebooks.yaml`, with a walkthrough beside it in `incident-handling-rulebooks.md`. Each rulebook has seven sections: detection, containment, investigation, remediation, evidence, post-incident and communication. Each section either names the playbooks that cover it or carries a note saying what no shipped playbook performs. The mapping is pinned to version 1.0 of the guidance, dated 28 September 2026, so a later upstream revision arrives as a deliberate refresh. The entries paraphrase the source as pointers. They are not legal interpretation.

One rulebook is recorded as the gap it is. Rulebook 6, insider threat, has no playbook counterpart. Four playbooks overlap it in part, and the request for a dedicated one is open as [issue #1009](https://github.com/secops-ng/secops-ng-framework/issues/1009).

A test guards the mapping. It checks that all nine rulebooks are present in order, that every section maps to a playbook or names a gap, that every playbook reference resolves, and that the pinned revision is recorded.

For operators, the use is direct: pick the rulebook for the incident in front of you, open its entry, and compile the playbooks it names into the orchestrator you run.

https://github.com/secops-ng/secops-ng-framework/pull/1040
