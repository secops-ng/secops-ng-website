---
title: "DORA major incident reporting playbook now declares and stamps its metrics"
description: "The DORA major incident reporting playbook reported against regulator deadlines but measured nothing. Its notification steps and its archive step now declare three metrics and stamp them on every reporting cycle."
pubDate: 2026-11-16
author: "The SecOps-NG commons"
tags: ["field-note", "dora", "kpi", "kri", "incident-reporting", "framework"]
---

The `dora_major_incident_reporting` playbook now declares and stamps its per-cycle metrics (PR #1069). Before this change it reported against regulator deadlines but measured nothing: it had no metric references, and no primitive returned a metric stamp.

Three metrics are now attached, each to the step that produces what it reads:

- The initial, intermediate and final notification steps declare `kpi.notification_sla_compliance@v1` and `kri.regulator_notification_overrun@v1`. Both read whether each report was submitted within its deadline under Article 5 of Commission Delegated Regulation (EU) 2025/301.
- The close-and-archive step declares `kpi.timeline_completeness@v1`, read from the archive that closes the cycle.

Each primitive returns the metrics it stamps, and a stamp is always one its step declares.

For operators, a run of the playbook now records, for each reporting cycle, whether every report met its statutory deadline and whether the timeline was closed. The references sit on the playbook. They do not reach the compiled workflow bodies, so the three reference targets changed only in their mirrored playbook copies.

One question is left open. Whether this playbook should also stamp the DORA latency metrics is tracked in [issue #1071](https://github.com/secops-ng/secops-ng-framework/issues/1071).

https://github.com/secops-ng/secops-ng-framework/pull/1069
