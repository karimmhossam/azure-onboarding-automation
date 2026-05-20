# Azure Employee Onboarding Automation

> An event-driven workflow that automates new-hire provisioning across 
> Microsoft Entra ID and Azure resources, with a Power Apps front-end 
> for HR, conditional RBAC, and full observability.

<img width="450" height="676" alt="AdobeExpressPhotos_1b4a98ef639e4cba85d23abd11073cd4_CopyEdited" src="https://github.com/user-attachments/assets/f6145c20-80ef-4168-a549-ab7d3d9df3b4" />


## The problem

Onboarding a new employee manually involves 6+ steps across multiple 
systems: creating the Entra ID user, setting properties correctly, 
adding to the right groups, granting RBAC permissions, assigning 
licenses, and sending credentials. Done by hand, this is slow, 
inconsistent, and error-prone — especially as a company scales.

## The solution

A self-service Power App for HR feeds a SharePoint list. A Logic App 
watches that list and automates the rest end-to-end:

- Creates the user in Entra ID with all required properties
- Assigns department-specific security groups
- Grants RBAC roles on the resource group based on department
- Sends a welcome email to the new hire's personal address
- Logs everything to Log Analytics
- Alerts IT when anything fails

End-to-end provisioning time: **under 90 seconds**, with zero manual steps.

## The Power App (HR-facing interface)

HR uses a three-screen Power App to submit new hires:

| Screen | Purpose |
|---|---|
| Welcome | Entry point with Start button |
| Form | All hire details: name, department, job title, start date, manager, personal email |
| Confirmation | Success message after submission |

The form writes to a SharePoint list, which triggers the Logic App.

<img width="442" height="839" alt="AdobeExpressPhotos_17ba2e1da59343bda4d14121e8f55c54_CopyEdited" src="https://github.com/user-attachments/assets/bbbddaa9-1688-4a30-af02-82a21f02004f" />
<img width="444" height="842" alt="AdobeExpressPhotos_b87bf3a45fb7467880623359b5d783cf_CopyEdited" src="https://github.com/user-attachments/assets/4579791a-c9c9-4cc3-9c51-48329b39d426" />
<img width="440" height="839" alt="AdobeExpressPhotos_df54047242e34fea882854fb25b61087_CopyEdited" src="https://github.com/user-attachments/assets/33397992-4009-4627-aafa-3dd887ca8c2f" />


## Architecture decisions

A few choices worth explaining:

**Why managed identity?** No service principal secrets to rotate. The 
Logic App authenticates to ARM and Graph as itself.

**Why one resource group?** Simpler IAM, single audit surface, single 
cost line. The 8-RG-per-department pattern would have been 
over-engineering for an onboarding flow.

**Why Constrain Roles condition?** Even though the managed identity has 
User Access Administrator, the condition limits it to assigning only 
{Reader, Contributor, …}. Without this, a compromised Logic App could 
grant itself Owner. This is least-privilege done right.

**Why send welcome emails to personal addresses?** A new Entra ID user 
doesn't have a mailbox until Exchange Online finishes provisioning 
(5-30 minutes after licensing). Sending the welcome email to the 
corporate UPN would bounce. The flow uses a `PersonalEmail` field 
captured in the Power App.

## Tech stack

- **Power Apps** — three-screen canvas app for HR data entry
- **SharePoint Online** — list as the data store and trigger source
- **Azure Logic Apps** (Consumption) — orchestration
- **Microsoft Entra ID** — identity and group management
- **Azure Resource Manager REST API** — RBAC role assignment
- **Log Analytics workspace** — centralized logging
- **Azure Monitor** — failure alerts via action groups

## Workflow in detail

<img width="1915" height="945" alt="AdobeExpressPhotos_f0dbbe3e6cb94dd4a6a78d5c04fe6e30_CopyEdited" src="https://github.com/user-attachments/assets/58e017f8-0a2b-4527-a645-f827a4c842a9" />


The Logic App has these stages:

1. **Trigger**: SharePoint "When an item is created"
2. **Initialize variables**: temp password and user object ID placeholder
3. **Create user**: Entra ID connector, all properties pulled from the trigger
4. **Switch on Department**: routes to the matching `Add member to group` action for each of 8 departments
5. **Compose: DepartmentRoleMap**: lookup table mapping each department to its target RBAC role GUID
6. **HTTP PUT**: calls ARM REST API to create a role assignment, authenticated via managed identity
7. **Send email**: welcome email with credentials to the personal address

## Security model

- System-assigned managed identity, no stored credentials
- User Access Administrator scoped to a single resource group, not the subscription
- Constrain Roles condition limiting assignable roles
- `principalType: "User"` to handle ARM replication delay
- Temporary password forces reset on first sign-in

## Monitoring

Diagnostic logs flow to a Log Analytics workspace. Two alert rules 
notify the IT team via email:

- **Run Failed**: triggers on any failed run
- **Run Didn't Start**: catches connector outages


## Lessons learned

A real build, with real errors. The [`docs/lessons-learned.md`](docs/lessons-learned.md) 
covers what went wrong and how I fixed it — including the UPN domain 
constraint, the SharePoint Choice column type mismatch, the Logic Apps 
`guid()` function format limitation, password complexity rejection, 
the UsageLocation requirement for licensing, and the mailbox 
provisioning delay.

## Deployment

See [`docs/deployment-guide.md`](docs/deployment-guide.md) for the 
step-by-step setup, including required permissions, prerequisites, 
and configuration.

## Repo structure
├── README.md
├── docs/
│   ├── architecture.md
│   ├── deployment-guide.md
│   ├── security-model.md
│   ├── monitoring.md
│   └── lessons-learned.md
├── power-app/
│   └── onboarding-form.msapp
├── workflows/
│   └── onboarding-logicapp.json
├── infrastructure/
│   └── arm-template.json
├── sharepoint/
│   └── list-schema.md
├── kql/
│   ├── failed-runs.kql
│   ├── onboarding-by-department.kql
│   └── audit-trail.kql
└── screenshots/

## Author

[Karim Soliman] — aspiring Azure Administrator / Cloud Engineer.

Find me on [LinkedIn](https://www.linkedin.com/in/karimmhossam/).