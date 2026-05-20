# Lessons Learned

A real build, with real errors. This document captures every problem I hit during construction of the onboarding automation, what caused it, how I fixed it, and what I took away. These aren't theoretical — every error here came from actually running the workflow against a live Azure tenant.

If you're building something similar, this is the document I wish I'd had on day one.

---

## 1. Variables must be initialized before any action that uses them

**Error**

```
InvalidVariableOperation: The variable 'newUserObjectId' must be 
initialized before it can be used inside action 'HTTP'.
```

**Cause**

Logic Apps' workflow validator does a linear scan from the trigger downward. Every variable referenced by an action must have an `Initialize variable` action that runs **strictly earlier on the same control path**. Initialize variable also cannot live inside a Switch case, Condition branch, or Scope — it must be at the top level of the workflow.

**Fix**

Moved the `Initialize variable: newUserObjectId` action to sit immediately after `Create user`, at the top level of the workflow (not inside the Switch).

**Takeaway**

Plan variables upfront. Add a stack of `Initialize variable` actions immediately after the trigger before doing anything else. The rest of the workflow can then freely reference them.

---

## 2. The UPN domain must be verified in the tenant

**Error**

```
Request_BadRequest: The domain portion of the userPrincipalName 
property is invalid. You must use one of the verified domain names 
in your organization.
```

**Cause**

I initially used `@yourcompany.com` as a placeholder in the UPN expression. Microsoft Entra ID rejects any UPN whose domain isn't verified in the tenant. The only domain verified by default is the tenant's `.onmicrosoft.com` domain.

**Fix**

Updated the UPN expression to use the tenant's default verified domain:

```
@{toLower(concat(triggerBody()?['FirstName'], '.', triggerBody()?['LastName'], '@MngEnvMCAP276019.onmicrosoft.com'))}
```

**Takeaway**

Custom domains require DNS verification (TXT or MX record) before they can be used in UPNs. For testing tenants, the `.onmicrosoft.com` domain is the only viable option without DNS configuration.

---

## 3. SharePoint Choice columns return objects, not strings

**Error**

```
ExpressionEvaluationFailed: The result of the evaluation of 'scope' 
action expression '@triggerBody()?['Department']' is not valid. 
It is of type 'Object' but is expected to be a value of type 
'String, Integer'.
```

**Cause**

SharePoint Choice columns serialize as JSON objects with the chosen value nested inside a `Value` property:

```json
"Department": {
  "@odata.type": "#Microsoft.Azure.Connectors.SharePoint.SPListExpandedReference",
  "Id": 1,
  "Value": "Sales"
}
```

The Switch action's `On` field expects a primitive (string or integer), not an object — so passing the whole object causes a type mismatch error.

**Fix**

Updated every reference to the Department field to drill into the `Value` property:

```
@triggerBody()?['Department']?['Value']
```

This change had to be made in three places: the Switch's `On` field, the HTTP action's URI, and the HTTP action's body.

**Takeaway**

Always inspect a trigger's raw output in run history before writing downstream expressions. Connector field types aren't always what they appear to be in the dynamic content picker.

---

## 4. The `guid()` function in Logic Apps doesn't accept seed input

**Error**

```
The template language function 'guid' format parameter 
'dec7069b-6e6e-49b1-8fc9-429d5ae68f48Salesrg-onboarding-prod' is 
not supported. The supported formats are: 'N, D, B, P, X'.
```

**Cause**

I assumed `guid()` in Logic Apps worked like `guid()` in ARM templates, where it accepts seed strings and produces a deterministic GUID. It doesn't. In Logic Apps, the single argument to `guid()` is a **format specifier** (`N`, `D`, `B`, `P`, or `X`), not seed data. The function only generates random GUIDs, not deterministic ones.

**Fix**

For the role assignment name, replaced the deterministic expression with a simple random GUID:

```
@{guid()}
```

The trade-off: idempotency is lost. If the workflow runs twice for the same hire, two role assignments are created. In practice this is harmless — duplicate identical role assignments don't break anything in ARM — but it's a known limitation of the simplified approach.

**Takeaway**

Function names that match across Azure services (`guid()` in ARM vs. Logic Apps) often have different behaviors. Check the specific docs for the runtime you're in. For true idempotency in Logic Apps, you'd need to derive a GUID from a hash function, which is significantly more expression complexity.

---

## 5. Password complexity rejected by Entra ID

**Error**

```
Request_BadRequest: Property passwordProfile.password has an 
invalid value.
```

**Cause**

The initial password generation expression used `rand(10000, 99999)` inside `concat()`. `rand()` returns an integer, not a string, and concatenation behavior was inconsistent — sometimes the integer didn't coerce cleanly, producing a shorter password that failed the 8-character minimum.

Entra ID's default password policy requires:
- 8–256 characters
- At least 3 of 4 character categories: uppercase, lowercase, digit, symbol

**Fix**

Wrapped `rand()` in `string()` to force string conversion:

```
@{concat('Temp!', string(rand(10000,99999)), '#A')}
```

Produces values like `Temp!47293#A` — 12 characters with all four character categories.

**Takeaway**

Logic Apps expressions are weakly typed but not always forgiving. When using arithmetic functions inside string operations, wrap them in `string()` explicitly. Verify the output of `Initialize variable` actions in run history to confirm expressions produce what you expect.

---

## 6. Managed identity authentication on HTTP action returns 403

**Error**

```
AuthorizationFailed: The client '...' does not have authorization 
to perform action 'Microsoft.Authorization/roleAssignments/write' 
over scope '/subscriptions/.../rg-onboarding-prod/...'
```

**Cause**

Multiple potential causes:
- Managed identity not enabled on the Logic App
- HTTP action's Authentication parameter not configured (request sent unauthenticated)
- Managed identity lacked **User Access Administrator** on the target scope
- The `Constrain Roles` condition didn't include the role being assigned

**Fix**

1. Enabled system-assigned managed identity on the Logic App (Identity blade)
2. Added the Authentication parameter on the HTTP action:
   - Type: Managed identity
   - Identity: System-assigned
   - Audience: `https://management.azure.com/` (with trailing slash)
3. Granted the managed identity **User Access Administrator** on `rg-onboarding-prod`
4. Added a **Constrain Roles** condition limiting assignable roles to only those used by the workflow

**Takeaway**

The HTTP action's Authentication parameter is easy to miss — it doesn't appear by default and has to be added via "Add new parameter." Without it, the request is sent anonymously and fails with 403. Always verify the object ID in any 403 error matches the managed identity's object ID; if it doesn't match, authentication isn't configured.

---

## 7. UsageLocation required for license assignment

**Error**

```
License assignment cannot be done for user with invalid usage 
location.
```

**Cause**

Every Entra ID user must have a `usageLocation` (ISO 3166-1 alpha-2 country code) set before any Microsoft 365 license can be assigned. The Create user action doesn't require this field, so users were being created with `usageLocation: null` — fine for directory operations, but blocked any subsequent license assignment (manual, scripted, or group-based).

**Fix**

Added the Usage Location field to the Create user action (via "Add new parameter") and set it to a static country code:

```
GB
```

For multi-region scenarios, this would map dynamically from a SharePoint column.

**Takeaway**

Even fields marked optional in a connector may be required by downstream processes. When in doubt, populate every property that has business meaning — directory users with sparse profiles cause problems later that are hard to trace back to their source.

---

## 8. Newly created users can't receive email at their corporate UPN

**Symptom**

The welcome email action reported success, but new hires never received the email at their corporate address.

**Cause**

A new Entra ID user doesn't automatically have a mailbox. Mailbox provisioning is handled by Exchange Online, which requires a license (Business Basic/Standard/Premium, E1/E3/E5, etc.). Even after a license is assigned, Exchange takes 5–30 minutes to provision the mailbox.

Sending the welcome email to the new hire's corporate UPN immediately after creating the account means the email is sent to an address with no mailbox behind it. Depending on the path, the message either bounces, sits in a queue, or silently disappears.

**Fix**

Added a `PersonalEmail` column to the SharePoint list (captured via the Power App), and changed the welcome email's `To` field to reference it:

```
@{triggerBody()?['PersonalEmail']}
```

The new hire receives credentials at an address that exists today, uses them to sign in, and by the time they're exploring Outlook the mailbox has been provisioned.

**Takeaway**

Identity creation and mailbox provisioning are two separate processes on different timelines. Any automation that touches both needs to account for the gap. In production, a pattern worth considering is a delayed second email (sent 24 hours later) to the corporate address with onboarding content that assumes the mailbox now exists.

---

## Meta-lessons

A few things I took away from the build as a whole, beyond individual errors:

**Inspect raw trigger output before writing expressions.** Half the errors I hit could have been avoided by running the trigger once first and looking at exactly what shape the data arrives in.

**Failures are silent unless you wire them up.** Logic Apps run history is good, but no one watches it in real time. The metric alert on "Run Failed" is the difference between catching problems in 5 minutes and discovering them when HR complains a week later.

**Identity-related actions have replication delays.** Several errors (creating a user, then immediately referring to them in ARM) hit race conditions where the new identity hadn't propagated yet. Explicit `principalType: "User"` on role assignments avoids the worst case, but for very fast flows, a small `Delay` action between Create user and downstream identity actions is a reasonable defensive pattern.

**Documentation written during the build is much better than documentation written after.** Most of this document was assembled from notes taken while debugging. Trying to reconstruct it from memory two weeks later would have produced a much thinner artifact.