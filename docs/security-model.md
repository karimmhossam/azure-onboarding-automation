# Security Model

This document explains the security design choices in the onboarding automation and why each one was made. The guiding principle is **least privilege**: every identity in the system has only the permissions it needs to do its job, no more.

## Identity model

The system has three identity types:

| Identity | Purpose | Authentication |
|---|---|---|
| HR user | Submits new hires via Power Apps | Microsoft 365 user account |
| Logic App | Orchestrates provisioning | System-assigned managed identity |
| New hire (created) | Receives onboarding credentials | Entra ID user with temporary password |

No service principals, no stored secrets, no shared accounts.

## Why managed identity over service principal

A service principal would have required:

- Generating a client secret or certificate
- Storing that secret somewhere (Key Vault at minimum)
- Rotating it on a schedule
- A secret-management strategy if it ever leaked

Managed identity removes all of this. The Logic App authenticates as itself; Azure handles the token lifecycle. There is no secret to leak, rotate, or store.

For any new Logic App or Function App in Azure, system-assigned managed identity should be the default choice unless there's a specific reason to prefer otherwise (e.g., needing the same identity across multiple resources, in which case user-assigned managed identity is the right pattern).

## Permissions granted to the managed identity

The Logic App's managed identity holds exactly two role assignments:

### 1. User Access Administrator on `rg-onboarding-prod`

**Why it's needed:** The Logic App creates RBAC role assignments via the ARM REST API. Only principals with `Microsoft.Authorization/roleAssignments/write` permission can do this, and User Access Administrator is the least-privilege built-in role that grants it.

**Why scoped to one RG:** Granting this at subscription scope would let the Logic App create role assignments anywhere in the subscription. Scoping to a single resource group contains the blast radius — if the Logic App were ever compromised, an attacker could only affect this one RG, not the entire environment.

**Why the Constrain Roles condition matters:** User Access Administrator by default permits assigning *any* role to *any* principal — including Owner, including User Access Administrator itself. This creates a privilege escalation path: a compromised Logic App could grant itself Owner on the RG, then do anything.

The Constrain Roles condition prevents this by limiting the *target roles* that can be assigned. The Logic App's assignable role list is constrained to exactly the roles the workflow legitimately uses:

- Reader
- Contributor

Even if compromised, the Logic App cannot assign Owner, cannot assign User Access Administrator, and cannot escalate its own privileges. This is the security control that makes User Access Administrator safe to grant.

### 2. Entra ID role: (not required for this workflow)

The Azure AD connector in Logic Apps uses a separate authentication flow (the user who authorized the connector, not the managed identity). For this project, the connector was authorized by an account with User Administrator role, which is what the Create user and Add member to group actions require.

In a production setup, a better pattern is to use Microsoft Graph directly via the HTTP action with the managed identity, and grant the managed identity Graph permissions like `User.ReadWrite.All` and `GroupMember.ReadWrite.All`. This unifies the auth model on managed identity for both ARM and Graph operations.

## Why one resource group instead of eight

An earlier design considered one RG per department for stricter isolation. The single-RG model was chosen because:

- **One IAM surface** — a single role-assignment table is much easier to audit than eight
- **One Constrain Roles condition** — same condition applies to all department assignments
- **Smaller managed identity footprint** — the Logic App needs User Access Administrator on one scope, not eight
- **Simpler cost reporting** — a single line item per month rather than per-department breakdowns

This trade-off makes sense for an onboarding flow where departments don't need hard isolation. For workloads where Sales must not see Finance data even at the resource level, multi-RG is the right call.

## The role assignment request

The role assignment created by the Logic App's HTTP action looks like this:

**Request:**

```
PUT https://management.azure.com/subscriptions/{sub-id}/resourceGroups/rg-onboarding-prod/providers/Microsoft.Authorization/roleAssignments/{new-guid}?api-version=2022-04-01
```

**Headers:**

```
Content-Type: application/json
Authorization: Bearer {managed-identity-token}
```

**Body:**

```json
{
  "properties": {
    "roleDefinitionId": "/subscriptions/{sub-id}/providers/Microsoft.Authorization/roleDefinitions/{role-guid}",
    "principalId": "{new-user-object-id}",
    "principalType": "User"
  }
}
```

A few security-relevant details:

**`principalType: "User"`** — without this, ARM tries to validate that the principal exists in the directory at the time of the request. Newly created Entra ID users haven't fully replicated to ARM yet, and validation can fail with "Principal does not exist." Setting `principalType` explicitly tells ARM to skip this check. The trade-off: if the principal ID is wrong, the role assignment is created pointing at a non-existent principal, which is meaningless but harmless.

**Bearer token from managed identity** — the token comes from Azure's instance metadata service, scoped to the audience `https://management.azure.com/`. The Logic App doesn't see or store this token; it's acquired and used by the HTTP action transparently.

## Password handling

Temporary passwords are generated per-user with this expression:

```
@{concat('Temp!', string(rand(10000,99999)), '#A')}
```

This produces 12-character passwords with all four character categories required by Entra ID's complexity policy. Each user gets a unique password.

The password is stored in the `tempPassword` variable for the duration of the workflow run (used by both Create user and Send email actions), then discarded when the run completes. No password is logged in workflow output if **Secure Inputs/Outputs** is enabled on the relevant actions.

**Force change on first sign-in** is set to `true` in the password profile, so the temporary password is single-use. After the new hire signs in once, they must set their own password.

### Known limitations

The current approach emails the temp password in plaintext to a personal address. This is a known weakness. Better patterns for production:

- **Manager-mediated delivery**: email the manager the password with instructions to share verbally, and email the new hire only the username and sign-in URL
- **Password reset link via Graph**: instead of generating a password, create the user with a random unknown password and email a one-time setup link generated via the Graph API's `authenticationMethods` endpoint
- **Self-service registration**: create the user without a password and require them to complete registration via a secure URL

For a learning project the current approach is acceptable, and the gap is documented. For production, this would be the first thing to harden.

## Audit trail

Every action taken by the Logic App is recorded in two places:

**Entra ID audit logs** capture:
- User creation events (with all properties)
- Group membership changes
- The initiating principal (the managed identity)

**Resource group activity log** captures:
- Role assignment creation
- The principal who initiated the action (the managed identity)
- Success or failure status

These logs are immutable, retained per Microsoft's retention policy, and cannot be deleted by the managed identity (the managed identity has no audit-log permissions).

Combined with the Logic App's own run history and the diagnostic logs forwarded to Log Analytics, this provides three independent audit surfaces. An attacker who gained control of the Logic App would still leave traces in Entra ID and ARM activity logs that the managed identity cannot suppress.

## What this design doesn't protect against

Being honest about the threat model:

**A compromised HR account.** If an attacker controls the Power App credentials, they can submit malicious entries to the SharePoint list. The Logic App will dutifully create users for them. Mitigations would include SharePoint list-item approval workflows, multi-person authorization for new hires, or anomaly detection on submission rates.

**A compromised Azure subscription owner.** Anyone with Owner on the subscription can override every protection here — disable the Constrain Roles condition, grant the managed identity broader permissions, or directly create users themselves. Subscription-level access control is upstream of this design.

**Data exfiltration via the workflow.** The Logic App has access to all SharePoint list items, all Entra ID user properties it creates, and the temporary passwords it generates. A malicious modification to the workflow (e.g., adding an action to POST data to an external endpoint) would not be blocked by any of the RBAC controls described here. Mitigation: workflow change reviews, locking the Logic App's resource via Azure resource locks, and monitoring deployment activity.

These are real residual risks. A complete security design would address them with additional controls (approval workflows, resource locks, deployment automation with code review). For an onboarding automation at small scale, accepting these risks and documenting them is reasonable.