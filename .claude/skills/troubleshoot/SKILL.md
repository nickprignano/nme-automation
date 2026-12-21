---
name: troubleshoot
description: Diagnose Nerdio Manager, Azure Virtual Desktop, FSLogix, Private Link, and Terraform state issues using the knowledge base and read-only readiness engine.
---

# Troubleshoot Skill (`nme-automation`)

Use this skill when diagnosing deployment failures, unhealthy session hosts, FSLogix profile mount
errors, or Nerdio Manager health issues.

## Workflow

1. **Run Targeted Readiness Checks**:
   - Pre-install: `./nerdio preflight --stage pre-install`
   - Post-install: `./nerdio preflight --stage post-install --resource-group <rg>`
   - Post-wizard: `./nerdio preflight --stage post-wizard --features all`
2. **Consult Knowledge Base**:
   - Search the knowledge base (the `nerdio_kb_search` tool of the kit's MCP server, or `docs/knowledge/README.md`) and `docs/knowledge/troubleshooting/README.md` for known error slugs (for example, `smart-detection-action-group-blocks-destroy`).
   - Check `avd.host_health` output for failing session host health checks (`DomainJoinedCheck`, `FSLogixNotHealthy`, `SxSStackListenerNotReady`).
3. **Day-2 Operational Checks (Read-Only)**:
   - **Hosts left running / low auto-scale savings:** Query *both* hosts started and never stopped during the period *and* auto-scale configuration changes (who and when) via the Nerdio Manager MCP server or an exported task log, quoting exact task IDs and log lines rather than only inspecting scale-in actions.
   - **Unexpected Log Analytics monitoring spend:** Using the read-only Azure MCP Server (`monitor` namespace), rank billable AVD performance counters (`_BilledSize` where `_IsBillable` is true) over the last 30 days (for example, `User Input Delay per Process` frequently dominates ingestion) before proposing sampling changes.
   - **Scripted action / REST API errors:** Cross-check `docs/knowledge/nerdio/terraform-provider.md` for Windows PowerShell 5.1 syntax, here-string wrapper breaks, and REST endpoint/child-job limitations.
4. **Log Findings**:
   - When a new verified behavior or error is discovered, draft a sanitized finding for a KB feedback or known-error issue (`.github/ISSUE_TEMPLATE/`), following `docs/guardrails.md`; pass any output through `./nerdio redact` first.
