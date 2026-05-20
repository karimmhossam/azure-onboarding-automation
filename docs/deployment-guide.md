# Deployment Guide

This guide walks through deploying the onboarding automation from scratch. It assumes a clean Azure environment and a working Microsoft 365 tenant.

If you've never built a Logic App before, expect ~3 hours end-to-end. If you have, expect ~90 minutes.

## Prerequisites

Before starting, you'll need:

| Requirement | Notes |
|---|---|
| Azure subscription | Free tier is sufficient for the Logic App and Log Analytics workspace |
| Microsoft Entra ID tenant | Comes free with any Azure subscription |
| SharePoint Online site | Requires Microsoft 365 license |
| Power Apps license | Per-user or per-app — free for development with a Microsoft 365 dev tenant |
| Azure role: Owner or User Access Administrator | On the subscription or target resource group |
| Entra ID role: User Administrator or Global Administrator | To create users via the Logic App |

## Architecture overview

The deployment creates these resources in a single resource group (`rg-onboarding-prod`):

- One Logic App (Consumption)
- One Log Analytics workspace
- One action group for alerting
- Two metric alert rules
- API connections for SharePoint, Office 365, and Azure AD

Plus, outside the resource group:

- A SharePoint list (`New Hires`)
- A Power App (canvas, three screens)
- Security groups in Entra ID (`grp-Sales`, `grp-Engineering`, etc.)

## Step 1: Create the resource group

In the Azure portal:

1. **Resource groups** → **Create**
2. **Subscription**: select yours
3. **Resource group name**: `rg-onboarding-prod`
4. **Region**: choose one geographically close to you (e.g. West US, West Europe)
5. **Review + create** → **Create**

## Step 2: Create the security groups in Entra ID

For each department your organization has, create a security group:

1. Microsoft Entra ID → **Groups** → **New group**
2. **Group type**: Security
3. **Group name**: `grp-Sales` (repeat for each department)
4. **Membership type**: Assigned
5. **Create**

Recommended groups for this project:
- `grp-Sales`
- `grp-Engineering`
- `grp-HR`
- `grp-Finance`
- `grp-Marketing`
- `grp-IT`
- `grp-Operations`
- `grp-Executive`

After creating each group, copy its **Object ID** from the group's overview page. You'll need these in the Logic App.

## Step 3: Create the SharePoint list

In your SharePoint site:

1. **+ New** → **List** → **Blank list**
2. **Name**: `New Hires`
3. **Create**

Then add the columns described in [`sharepoint/list-schema.md`](../sharepoint/list-schema.md).

## Step 4: Create the Power App

1. Go to **make.powerapps.com**
2. **+ Create** → **Blank canvas app**
3. **App name**: `Onboarding Form`
4. **Format**: Tablet
5. **Create**

In the app, add a SharePoint data source:

1. **Data** → **+ Add data** → **SharePoint** → select your site → select `New Hires`

Build three screens:

**Screen 1 — Welcome:**
- A title label ("New Hire Onboarding")
- A subtitle ("Submit a new employee for provisioning")
- A button labeled "Start" with `OnSelect: Navigate(Screen2)`

**Screen 2 — Form:**
- A `Edit Form` control bound to the SharePoint list as its data source
- `DefaultMode: FormMode.New`
- A submit button with `OnSelect: SubmitForm(Form1)`
- A cancel button with `OnSelect: Navigate(Screen1); ResetForm(Form1)`
- On the form's `OnSuccess` property: `Navigate(Screen3); ResetForm(Form1)`

**Screen 3 — Confirmation:**
- A success message ("New hire submitted! IT will receive notification shortly.")
- A button to return: `OnSelect: Navigate(Screen1)`

Save and publish the app.

## Step 5: Create the Logic App

1. Azure portal → **Create a resource** → **Logic App**
2. **Plan type**: Consumption
3. **Logic App name**: `Onboarding-LogicApp`
4. **Resource group**: `rg-onboarding-prod`
5. **Region**: same as the resource group
6. **Review + create** → **Create**

After deployment, open the Logic App and click **Logic app designer**.

## Step 6: Enable the managed identity

1. Logic App → left menu → **Identity**
2. **System assigned** tab → **Status**: On → **Save**
3. Copy the **Object (principal) ID** shown — you'll need it for RBAC

## Step 7: Build the workflow

The complete workflow definition is in [`workflows/onboarding-logicapp.json`](../workflows/onboarding-logicapp.json). You can import it via **Logic app code view** → paste → save.

If building manually, the structure is:

1. **Trigger**: SharePoint — "When an item is created" → select your site and `New Hires` list
2. **Initialize variable**: `tempPassword` (String) with value `@{concat('Temp!', string(rand(10000,99999)), '#A')}`
3. **Create user** (Entra ID connector) — populate all fields from trigger dynamic content
4. **Initialize variable**: `newUserObjectId` (String) with value `@{body('Create_user')?['id']}`
5. **Switch** on `@{triggerBody()?['Department']?['Value']}` — one case per department, each adding the user to the matching group
6. **Compose** named `DepartmentRoleMap` with the department → role GUID lookup
7. **HTTP** action calling ARM REST API to assign the role (see [security-model.md](security-model.md) for the exact request)
8. **Send an email (V2)** with the welcome message

## Step 8: Configure RBAC for the managed identity

On `rg-onboarding-prod`:

1. **Access control (IAM)** → **+ Add** → **Add role assignment**
2. **Role**: User Access Administrator
3. **Assign access to**: Managed identity
4. **Members**: select your Logic App's managed identity
5. **Conditions**: under **What user can do**, select **Allow user to only assign selected roles to selected principals (recommended)**
6. **Configure** the condition:
   - **Add action**: roleAssignments / write
   - **Build expression**: Role name In `{Reader, Contributor}` (or whichever roles your DepartmentRoleMap uses)
7. **Review + assign**

## Step 9: Set up monitoring

See [monitoring.md](monitoring.md) for full details. The short version:

1. Create a Log Analytics workspace called `law-onboarding` in the same resource group
2. On the Logic App, configure **Diagnostic settings** to send `WorkflowRuntime` logs to the workspace
3. Create an action group `ag-onboarding-failures` with email notification
4. Create two metric alert rules: "Run Failed" and "Run Didn't Start"

## Step 10: Test end-to-end

1. Open the Power App
2. Submit a test entry with your own personal email in the `PersonalEmail` field
3. Wait up to 3 minutes for the SharePoint trigger to poll
4. In the Logic App's **Runs history**, watch the run complete
5. Verify:
   - The user appears in Entra ID with all properties populated
   - The user is a member of the right department group
   - The user has the correct RBAC role on `rg-onboarding-prod`
   - The welcome email arrives at your personal address

## Cleanup

To tear down everything created by this guide:

1. Delete `rg-onboarding-prod` — removes the Logic App, Log Analytics, alerts, and action group
2. Delete any test users created in Entra ID
3. Delete the SharePoint list (or just clear its entries)
4. Delete the Power App from `make.powerapps.com`
5. Delete the security groups from Entra ID

## Troubleshooting

If something fails, check in this order:

1. **Runs history** in the Logic App — every action's input/output and error message
2. **Trigger history** — confirms the trigger fired
3. **Entra ID audit log** — confirms or denies what happened on the directory side
4. **Resource group activity log** — confirms or denies ARM operations
5. The [lessons learned](lessons-learned.md) document — most likely your error is in there

If the issue isn't in lessons learned, the workflow's HTTP action error body usually points directly at the cause.