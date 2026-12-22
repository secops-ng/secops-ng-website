---
title: "CRA Article 14 notification cascade gets deterministic primitives"
description: "The cra_srp_notify playbook models a manufacturer's reporting duty under Article 14 of the Cyber Resilience Act. Each of its five steps now has a tested deterministic primitive. The steps do not call them yet."
pubDate: 2026-12-12
author: "The SecOps-NG commons"
tags: ["field-note", "cra", "cra-art-14", "playbook", "primitives", "framework"]
---

The `cra_srp_notify` playbook now has a deterministic primitive for each of its five steps (PR #1079). The playbook models the manufacturer's notification cascade under Article 14 of the Cyber Resilience Act, Regulation (EU) 2024/2847: a 24-hour early warning, a 72-hour notification and a final report, submitted through the single reporting platform to the coordinator CSIRT and ENISA.

This is one stage of the work. The primitives are pure functions with 30 tests of their own. The playbook's steps do not call them yet, and the three compiled reference targets are unchanged. Binding the steps is the next stage, tracked in [issue #1085](https://github.com/secops-ng/secops-ng-framework/issues/1085). It waits on a design question in [issue #1080](https://github.com/secops-ng/secops-ng-framework/issues/1080): the playbook has no step yet for the intermediate report a CSIRT may request, or for informing users.

The primitives fix four decisions against the text of the Regulation:

- **Two clocks.** An actively exploited vulnerability and a severe incident are reported on separate clocks, and a case must carry the basis for the one it claims.
- **One coordinator CSIRT for the whole case.** The case records the Member State and the ground that selected it, and every stage goes to that CSIRT.
- **Each final report runs from its own event.** A vulnerability's final report is due 14 days after a corrective or mitigating measure is available. A severe incident's is due one month after the incident notification was submitted. Neither runs from the moment of awareness.
- **Late is recorded, never refused.** A submission after its deadline is kept and marked late, with the delay.

For operators, the gain at this stage is that the deadlines and the required content of each submission are now code that can be read and tested.

https://github.com/secops-ng/secops-ng-framework/pull/1079
