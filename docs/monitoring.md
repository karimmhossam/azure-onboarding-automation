# Monitoring & Observability

This document describes how the onboarding automation is monitored — what's instrumented, what alerts exist, and how to investigate issues when they occur.

## Monitoring philosophy

Three principles drove the monitoring design:

1. **Failures should be loud.** No silent errors. Anything that breaks should produce a notification.
2. **Investigation should be fast.** When something fails, the path from "alert received" to "I know what happened" should be measured in minutes, not hours.
3. **The audit trail should outlive the workflow.** Run history is retained for 90 days; anything that needs to survive longer goes to Log Analytics.

## Built-in observability

The Logic App provides three monitoring surfaces with no additional configuration:

### Runs history

The primary debugging tool. For every workflow run, this captures:

- Overall status (Succeeded / Failed / Running)
- Duration
- Trigger inputs
- Every action's inputs, outputs, status, and timing
- Error details when actions fail

Retention is 90 days for Consumption Logic Apps. For longer-term audit, runs are also captured in Log Analytics (see below).

### Trigger history

Separate from runs. Records every time the SharePoint trigger polled the list, whether or not it found a new item to process. Useful for distinguishing "the workflow didn't run when expected" between two causes:

- The trigger never fired (connection broken, polling stopped) → trigger history is empty
- The trigger fired but the run failed (logic error, downstream service down) → trigger history shows the firing, runs history shows the failure

### Metrics

Available under the Logic App's **Metrics** blade:

| Metric | Use |
|---|---|
| Runs Succeeded | Throughput indicator |
| Runs Failed | Failure rate; trends over time |
| Runs Started | Total volume; catches gaps |
| Billable Executions | Cost tracking (Consumption plan) |
| Action Latency | Detect slowdowns in specific actions |

## Alerts

Two metric alert rules are configured to notify the IT team via email when something goes wrong.

### Alert 1: Run Failed

**Trigger condition:**
- Signal: `Runs Failed`
- Operator: Greater than or equal to
- Threshold: 1
- Aggregation: Total over 5 minutes
- Evaluation frequency: every 1 minute

**Action group:** `ag-onboarding-failures` → email to the IT distribution list

**Severity:** Sev 2 (Warning)

This catches any failed run within minutes. The alert email includes a link to the Logic App's runs history where the specific failure can be investigated.

### Alert 2: Run Didn't Start

**Trigger condition:**
- Signal: `Runs Started`
- Operator: Less than
- Threshold: 1
- Aggregation: Total over 24 hours
- Evaluation frequency: every 1 hour

**Action group:** `ag-onboarding-failures` → email to the IT distribution list

**Severity:** Sev 2 (Warning)

This is a "canary" alert. If at least one run hasn't fired in 24 hours, either no new hires were submitted (legitimate) or the trigger has stopped working (problem). For an organization with at least one new hire per day, this surfaces silent failures of the SharePoint connection.

For sporadic hiring patterns, this alert is noise. Disable it or extend the window to a week.

## Action group

The `ag-onboarding-failures` action group defines what happens when an alert fires:

- **Notification type:** Email
- **Recipient:** IT team distribution list
- **Common alert schema:** enabled (richer payload format)

Extensible to other notification types — webhook to Microsoft Teams, SMS, push notification, or an Azure Function for automated remediation. For this project, email is sufficient.

## Diagnostic logs to Log Analytics

The Logic App is configured to send `WorkflowRuntime` logs and `AllMetrics` to a Log Analytics workspace named `law-onboarding` in the same resource group.

**Why this matters:**

- Retention beyond 90 days (configurable; default 30 days in workspace)
- KQL queries across runs (vs. clicking through individual runs in history)
- Cross-correlation with Entra ID audit logs (also sent to the same workspace)
- Dashboards and saved queries

**Configuration:**

Logic App → **Diagnostic settings** → **+ Add diagnostic setting**:
- Name: `send-to-law`
- Logs: tick `WorkflowRuntime`
- Metrics: tick `AllMetrics`
- Destination: Log Analytics workspace `law-onboarding`

Entra ID diagnostic settings are similarly configured to send `AuditLogs` and `SignInLogs` to the same workspace, enabling correlation between Logic App runs and the directory changes they cause.

## KQL queries

These queries are saved in [`kql/`](../kql/) and can be run from the Log Analytics workspace's **Logs** blade.

### All runs in the last 7 days

```kql
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.LOGIC"
| where Category == "WorkflowRuntime"
| where TimeGenerated > ago(7d)
| where status_s in ("Succeeded", "Failed")
| project TimeGenerated, status_s, resource_workflowName_s, resource_runId_s
| order by TimeGenerated desc
```

### Failure count by day

```kql
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.LOGIC"
| where Category == "WorkflowRuntime"
| where status_s == "Failed"
| summarize Failures = count() by bin(TimeGenerated, 1d)
| render columnchart
```

### Onboarded users by department

```kql
AuditLogs
| where TimeGenerated > ago(30d)
| where OperationName == "Add user"
| where InitiatedBy.app.displayName == "Onboarding-LogicApp"
| extend Department = tostring(TargetResources[0].modifiedProperties[?(@.displayName=='Department')].newValue)
| summarize Onboardings = count() by Department
| render piechart
```

### Average end-to-end provisioning time

```kql
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.LOGIC"
| where Category == "WorkflowRuntime"
| where status_s == "Succeeded"
| extend DurationSeconds = (endTime_t - startTime_t) / 1s
| summarize AvgDuration = avg(DurationSeconds), 
            P50 = percentile(DurationSeconds, 50),
            P95 = percentile(DurationSeconds, 95) 
            by bin(TimeGenerated, 1d)
| render timechart
```

### Audit trail: who was provisioned and when

```kql
AuditLogs
| where TimeGenerated > ago(30d)
| where OperationName == "Add user"
| where InitiatedBy.app.displayName == "Onboarding-LogicApp"
| project TimeGenerated, 
          TargetUPN = tostring(TargetResources[0].userPrincipalName),
          Result,
          ResultReason
| order by TimeGenerated desc
```

## Investigation playbook

When the "Run Failed" alert fires, the standard investigation path is:

1. **Open the alert email** → click the link to the Logic App's runs history
2. **Identify the failed run** by timestamp
3. **Click into the run** → look at the action graph — the failed action will be highlighted in red
4. **Click the failed action** → read the error in the **Outputs** panel
5. **Match the error against [lessons-learned.md](lessons-learned.md)** — most errors are documented there
6. **If the error involves Entra ID**, check the [Entra ID audit log](https://entra.microsoft.com/#view/Microsoft_AAD_IAM/AuditLogsMenuBlade) for the same timeframe
7. **If the error involves ARM**, check the [resource group activity log](https://portal.azure.com)

For pattern detection (recurring failures, slow trends), use the KQL queries above against Log Analytics.

## What's not monitored (and why)

A few things were deliberately left out of the monitoring setup:

**Power App usage analytics.** Power Apps has its own analytics (Apps → Analytics) that show launches, errors, and performance. For this project, the SharePoint list is the source of truth — if entries are appearing, the Power App is working. Detailed Power Apps telemetry would be relevant only if HR adoption became an issue.

**Cost monitoring.** Logic Apps Consumption pricing is so cheap for this workload (~$0.10/month for 100 runs) that cost alerts would be noise. For higher-volume workloads, an Azure Budget on the resource group is the standard pattern.

**External health checks.** A synthetic test (e.g., submitting a fake entry every hour and checking the result) would add confidence but also operational complexity. Not warranted for a workflow with built-in failure alerting.

**Application Insights.** AI integration with Logic Apps is technically possible but adds significant complexity for marginal value over the WorkflowRuntime logs already in Log Analytics. Skipped.

## Dashboard

A simple Azure dashboard pins the most useful views in one place:

- A scorecard tile of runs (succeeded / failed) in the last 7 days
- A line chart of run frequency over the last 30 days
- A pie chart of onboardings by department this month
- A list of the 10 most recent runs with status

To build this: run each useful query in Log Analytics, click **Pin to dashboard** → create or select a dashboard.

The dashboard is the single thing to glance at first thing in the morning — anything red there is worth a closer look.