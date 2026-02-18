# Incident Response Plan

## Severity Levels
- **Sev1 (Critical)**: Production down, data loss, security breach. (SLA: 15 mins)
- **Sev2 (Major)**: Core feature broken, workaround available. (SLA: 1 hour)
- **Sev3 (Minor)**: User annoyance, cosmetic, non-blocking. (SLA: 24 hours)

## Response Steps
1. **Acknowledge**: Confirm receipt of alert (OpsGenie, Slack).
2. **Triage**: Determine severity and impact.
3. **containment**: Stop the bleeding (rollback, restart, block traffic).
4. **Resolution**: Fix the root cause.
5. **Post-Mortem**: Document what happened and how to prevent it.

## Communication Template
**Incident**: [Short Description]
**Status**: Investigating / Identified / Monitoring / Resolved
**Impact**: [Who is affected?]
**ETA**: [Estimated time to fix]
