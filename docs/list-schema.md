# SharePoint List Schema: New Hires

The `New Hires` SharePoint list is the data source and trigger for the onboarding workflow. HR submits entries via the Power App; the Logic App polls the list and processes each new item.

## Columns

| Column | Type | Required | Notes |
|---|---|---|---|
| Title | Single line of text | Auto | Default SharePoint column; not used by the workflow but kept to satisfy SharePoint's schema |
| FirstName | Single line of text | Yes | Used to build UPN, Display Name, Mail Nickname |
| LastName | Single line of text | Yes | Used to build UPN, Display Name, Mail Nickname |
| Department | Choice | Yes | Drives Switch action routing and DepartmentRoleMap lookup |
| JobTitle | Single line of text | Yes | Set on the Entra ID user's `jobTitle` property |
| PersonalEmail | Single line of text | Yes | Welcome email destination (corporate mailbox doesn't exist yet at provisioning time) |
| ManagerUPN | Single line of text | No | For future manager assignment via Graph API |
| StartDate | Date and time | Yes | Reference field — included in the welcome email |
| OfficeLocation | Choice | No | Set on the Entra ID user's `officeLocation` property |
| Country | Choice | No | Maps to Entra ID `usageLocation` (required for license assignment) |

## Choice values

### Department

Each value must exactly match a case in the Logic App's Switch action and a key in the `DepartmentRoleMap` Compose action. Case-sensitive, no leading or trailing whitespace.

- Sales
- Engineering
- HR
- Finance
- Marketing
- IT
- Operations
- Executive

### OfficeLocation

Adjust to match your organization's offices.

- London
- New York
- Remote

### Country

Two-letter ISO 3166-1 alpha-2 codes. Maps directly to Entra ID's `usageLocation` requirement.

- GB
- US
- EG
- DE
- FR

## Why Choice columns (and the gotcha)

The Department and OfficeLocation fields use Choice columns rather than free-text for two reasons:

1. **Data validation at the entry point** — HR can't typo a department name
2. **Power App rendering** — Choice columns automatically render as dropdowns in the Edit Form control

The trade-off: SharePoint serializes Choice columns as JSON objects with the chosen value nested in a `Value` property. The Logic App expressions must drill into this property explicitly:

```
@{triggerBody()?['Department']?['Value']}
```

This caught me during the build — see [lessons-learned.md](../docs/lessons-learned.md) for the full story.

## Sample entry

```json
{
  "Title": "Onboarding: Jane Doe",
  "FirstName": "Jane",
  "LastName": "Doe",
  "Department": {
    "Value": "Engineering"
  },
  "JobTitle": "Junior Software Engineer",
  "PersonalEmail": "jane.doe.personal@gmail.com",
  "ManagerUPN": "alice.smith@MngEnvMCAP276019.onmicrosoft.com",
  "StartDate": "2026-06-01T00:00:00Z",
  "OfficeLocation": {
    "Value": "London"
  },
  "Country": {
    "Value": "GB"
  }
}
```

## Creating the list

In SharePoint Online:

1. **+ New** → **List** → **Blank list**
2. **Name**: `New Hires`
3. **Create**

Then add each column above via **+ Add column**, picking the matching type and configuring choices where applicable.

## Permissions

The list should be visible to:

- **HR team**: Contribute (can add new entries; should not edit or delete existing ones)
- **IT team**: Read (for investigation when something fails)
- **Logic App service account**: Read (via the SharePoint connector — handled at connector authorization, not list-level permissions)

Existing entries should not be deleted after processing — they form the audit trail of who was onboarded and when. For data retention, consider a Power Automate flow that archives entries older than 90 days to a secondary list rather than deleting them.

## Notes for the Power App

When the Power App's Edit Form is bound to this list, the form auto-generates fields based on column types. The default rendering is usable but worth customizing:

- **Department, OfficeLocation, Country**: render as dropdowns by default. Confirm the choices list correctly.
- **StartDate**: renders as a date picker. The Logic App expects ISO 8601 format, which SharePoint produces natively.
- **PersonalEmail**: validate as an email format using the form's `Update` property or a custom regex on the text input.
- **Title**: hide from the form or auto-populate (`Default: "Onboarding: " & FirstName_DataCard.Default & " " & LastName_DataCard.Default`).