# Group membership setup for Ark — Administrator guide

This guide provides clear, actionable steps for Entra ID (Azure AD) and Google Workspace administrators to make group membership available to Ark so the application can determine whether an authenticated user is an administrator or a regular user.


Quick action checklist (minimum required)

- Create two groups: `Ark-Administrators` and `Ark-Users`.
- Add the appropriate users to each group.
- For Entra: enable group claims for your App Registration (ID token). Record the `Ark-Administrators` group's object id (GUID).
- For Google: enable Admin SDK access and grant Ark permission to read groups (record the group's email or id).
- Provide the chosen group identifier (GUID or group email) to your Ark operator or deployment configuration.

## Entra ID (Azure AD)

Required steps

1. Create the groups

  - In the Azure portal: **Azure Active Directory** > **Groups** > **New group**.
  - Create security groups named `Ark-Administrators` and `Ark-Users`.

2. Add users to the groups

  - Open each group > **Members** > **Add members** and add the correct users.

3. Enable the `groups` claim for your application (mandatory)

  - **Azure Active Directory** > **App registrations** > select your application.
  - **Token configuration** > **Add groups claim**.
  - Select **Security groups** and enable the claim for the **ID token** (and Access token if required).
  - Record the object id (GUID) of the `Ark-Administrators` group — this is the identifier your Ark deployment needs.

When users sign in, Ark uses the `groups` claim (the group's object id) to decide whether a user is an administrator. Enabling the claim is therefore mandatory for role resolution.

Optional (large-tenants / many-groups)

- If users may belong to many groups (token "overage"), grant Microsoft Graph permissions so an administrator can query group membership when required:
  - **App registrations** > **API permissions** > **Add a permission** > **Microsoft Graph** > **Application permissions** > add `GroupMember.Read.All` or `Directory.Read.All` and **Grant admin consent**.

Optional (narrow evaluation per app)

- To limit evaluation to a specific set of groups for this application only:
  - **Azure Active Directory** > **Enterprise applications** > select your application.
  - **Users and groups** > **Add user/group** and assign `Ark-Administrators` and `Ark-Users`.

Testing (quick)

- Sign in using a member of `Ark-Administrators`.
- Decode the ID token (for example, at https://jwt.ms) and verify the `groups` claim contains the `Ark-Administrators` group's object id (GUID).

Troubleshooting

- No `groups` claim in token: ensure the App Registration's Token configuration includes a groups claim and that the user is a member of the group in the same tenant.
- `hasgroups` / overage: grant Microsoft Graph permissions and ensure admin consent is granted.

## Google Workspace

Required steps

1. Create the groups

  - In the Google Admin console: **Groups** > **Create group**.
  - Create `Ark-Administrators` and `Ark-Users`, and note their group email addresses.

2. Add users to the groups

  - Open each group > **Members** > **Add members** and add the correct users.

3. Grant Ark permission to read groups (mandatory)

  - In Google Cloud Console, enable the **Admin SDK** API for the project used by your Ark installation.
  - Ensure Ark's service account or OAuth client has the `admin.directory.group.readonly` permission granted and that any necessary admin consent or domain-wide delegation is configured.
  - Record the group's email or id — this is the identifier your Ark deployment needs.

Testing (quick)

- Verify, as an administrator, that the account Ark uses to read groups can list the groups for a test user and that the `Ark-Administrators` group appears.

Troubleshooting

- Permission errors: ensure Admin SDK is enabled, domain-wide delegation is configured (if using a service account), and the correct scopes and admin consent are in place.

## Provide the group identifiers to Ark (required)

Ark requires explicit, stable identifiers for both the Admin and User groups so it can classify authenticated users.

- Entra (Azure AD): supply both `groups.admin` and `groups.users` using the groups' object ids (GUIDs). The `groups` claim in tokens contains GUIDs, so matching is done by GUID.
- Google Workspace: supply both `groups.admin` and `groups.users` using the group's canonical email address or group id.

Example configuration (illustrative — replace with your deployment's configuration mechanism):

```yaml
# Example (illustrative)
auth:
  provider: "microsoft"
  providers:
    - name: "microsoft"
      client_id: "..."
      authority: "https://login.microsoftonline.com/<tenant_id>/v2.0"
      groups:
        admin: "e7f3a8a8-8b3a-4f88-9c3a-0123456789ab"
        users: "b12c3456-789d-4e2f-a123-456789abcdef"
```

Notes:

- Ark does not rely on display names for role mapping — display names can change and are not unique. Provide canonical identifiers for reliable behavior.
