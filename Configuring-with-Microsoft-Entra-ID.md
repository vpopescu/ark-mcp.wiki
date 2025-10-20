# Entra ID (Azure AD) Integration Guide — 2025 Portal UI

This guide walks you through creating an Entra ID application, configuring redirect URIs, collecting required identifiers, and wiring them into the Ark server `auth` configuration and frontend (Node/Vite) app.

---

## 1. Terminology

- **Tenant ID**: Found under **Microsoft Entra admin center → Identity → Overview**
- **Application (Client) ID**: Found in **App registrations → Overview**
- **Redirect URI**: Configured under **Authentication → Platform configurations**
- **Public vs Confidential App**: SPA = public (no secret), Web = confidential (requires secret)
- **PKCE**: Supported natively for SPA apps; no extra config needed

---

## 2. Create an Application Registration

1. Go to [https://entra.microsoft.com](https://entra.microsoft.com)
2. Navigate: **Applications → App registrations → + New registration**
3. Name: `Ark MCP Admin Console` or your preferred name
4. Supported account types: Choose **Single tenant** for dev
5. Redirect URI: Skip or add later under **Platform configurations**
6. Click **Register**

After registration, copy:
- **Directory (tenant) ID**
- **Application (client) ID**

These map to:
- `tenant_id` → used in authority URL
- `client_id` → used in config


> Note: this **creates a registration for the console app**. You may want to 
create an additional registration for any other app you may want accessing the APIs. Depending on your application type (SPA vs other types), it may need to be configured slightly different below.

---

## 3. Configure Authentication (Redirect URIs)

1. Go to **Authentication** tab in your app registration
2. Under **Platform configurations**, click **+ Add a platform**
3. **IMPORTANT**: Choose **Web** (not Single-page application)
   - Web applications support server-side token exchange
   - SPA applications only support client-side flows and will cause token exchange errors
4. Add redirect URIs under the **Web** platform:
   - `http://localhost:8000/auth/callback`  (for local development)
   - `https://localhost:8000/auth/callback` (for local HTTPS development)
   - `https://127.0.0.1:8000/auth/callback` (alternative for local HTTPS)
   - (Optional) `https://your-domain.example.com/auth/callback` (for production)
5. Add **Front-channel logout URL**:
   - `https://localhost:8000/auth/logout` (note: HTTP is not supported here)
6. Under **Implicit grant and hybrid flows**:
   - ✅ **UNCHECK "Access tokens (used for implicit flows)"**
   - ✅ **UNCHECK "ID tokens (used for implicit and hybrid flows)"**
7. Under **Advanced settings**:
   - ✅ **Set "Allow public client flows" to "No"**
8. Click **Save**

**For production deployments:**
- Go to **Certificates & secrets → + New client secret**
- Save the **Value** securely (you'll need this for the `client_secret` config)
- Client secrets provide additional security for server-side applications

---

## 4. API Permissions in config file

Default OpenID scopes are sufficient for basic authentication:
- `openid`
- `profile`
- `email`

For profile picture fetching, add the Microsoft Graph API scope:
- `https://graph.microsoft.com/User.Read`

You may want to add `offline-access` if your application needs it

---

## 4.5. Configure Group Claims in Tokens

By default, Entra ID does not include group membership information in JWT tokens. To enable role-based access control in Ark, you need to configure your application to include group claims.

### Option 1: Token Configuration (Recommended)

1. In your app registration, go to **Token configuration** tab
2. Click **+ Add groups claim**
3. Choose **Security groups** (recommended for most scenarios)
4. For **Customize token properties by type**:
   - **ID tokens**: ✅ Add groups claim
   - **Access tokens**: ✅ Add groups claim
5. Click **Add**

### Option 2: Application Manifest

If Token Configuration is not available:

1. In your app registration, go to **Manifest** tab
2. Find the `"groupMembershipClaims"` property
3. Set it to one of:
   - `"SecurityGroup"` - Include security groups (recommended)
   - `"All"` - Include all groups, directory roles, and distribution lists
   - `"ApplicationGroup"` - Include groups assigned to the application
4. Click **Save**

### Assigning Groups to Applications (Selective Group Inclusion)

**When to use this:** If you have many groups in your organization but only want specific groups included in JWT tokens, use the `"ApplicationGroup"` option above combined with assigning groups to your application. This provides better security and performance by limiting group exposure.

**To assign specific groups to your application:**

1. In your app registration, go to **App roles** tab
2. Click **+ Create app role**
3. Fill in the details:
   - **Display name**: `Ark Access` (or your preferred name)
   - **Allowed member types**: `Users/Groups`
   - **Value**: `ark.access` (or your preferred value)
   - **Description**: `Allows access to Ark MCP server`
4. Click **Apply**

5. Go to **Enterprise applications** in the Entra ID portal
6. Find your application (it will have the same name as your app registration)
7. Go to **Users and groups** tab
8. Click **+ Add user/group**
9. Select only the specific groups you want included in tokens
10. Assign them the app role you created (e.g., `Ark Access`)
11. Click **Assign**

**Result:** Only the groups you explicitly assign to the application will appear in JWT tokens, providing selective group inclusion when you have many groups in your organization.

### Group Scopes (Optional)

For advanced scenarios, you can add Microsoft Graph permissions:

1. Go to **API permissions** tab
2. Click **+ Add a permission**
3. Choose **Microsoft Graph**
4. Select **Delegated permissions**
5. Add: `GroupMember.Read.All` or `Directory.Read.All`
6. Add the scope to your Ark config: `https://graph.microsoft.com/GroupMember.Read.All`

---

## 5. Authority URL 

Use:
```
https://login.microsoftonline.com/<TENANT_ID>/v2.0
```

Ark uses this for discovery and token exchange.

---

## 6. Ark Configuration Snippet

```yaml
auth:
  enabled: true
  provider: microsoft
  session:
    timeout_seconds: 3600
    cookie_name: ark_session
    cookie_secure: true      # Set to true for HTTPS (recommended)
    cookie_http_only: true
    same_site: Lax
  providers:
    - name: microsoft
      authority: "https://login.microsoftonline.com/<TENANT_ID>/v2.0"
      client_id: "<APPLICATION_CLIENT_ID>"
      discovery: true
      scopes: "openid profile email https://graph.microsoft.com/User.Read"
      # client_secret: "<CLIENT_SECRET>"  # Required for production Web apps
      # Group configuration for role-based access control
      groups:
        admin: "00000000-0000-0000-0000-000000000000"  # Object ID of admin group
        users: "11111111-1111-1111-1111-111111111111"   # Object ID of user group
```

**Notes:**
- For local development with HTTPS, set `cookie_secure: true`
- For local development with HTTP only, set `cookie_secure: false`
- The `client_secret` is optional for development but recommended for production
- Group IDs should be the **Object ID** (GUID) of the security groups in Entra ID
- **Important**: Use the Object ID, not the display name! Display names like "Administrators" won't work
- Users must be members of the configured groups to access Ark with appropriate permissions

**Finding Group Object IDs:**
To get the Object ID of your admin group:
1. Go to **Microsoft Entra admin center → Identity → Groups**
2. Find your admin group (e.g., "Administrators")
3. Click on the group → copy the **Object ID** from the Overview page
4. Use this GUID in your `groups.admin` configuration

**Note:** The group display name ("Administrators") is different from the Object ID (a GUID like "550e8400-e29b-41d4-a716-446655440000"). Ark needs the Object ID.

---

## 7. Frontend Flow

- `GET /auth/status` → check login
- `GET /auth/login` → returns redirect URL
- Browser → Entra login → `/auth/callback`
- Ark exchanges code, validates token, sets cookie

---

## 8. Local Testing

1. Start Ark on `https://localhost:8000` (with TLS enabled)
2. Access the login at `https://127.0.0.1:8000/auth/login` or `https://localhost:8000/auth/login`
3. Trigger login → check redirect includes:
   - `client_id`
   - `redirect_uri` (should use HTTPS)
   - `code_challenge` + `S256`
4. Sign in → verify `ark_session` cookie is set
5. Check that callback URL uses HTTPS (not HTTP)

---

## 10. Production Tips (prleiminary)

- Use HTTPS and `cookie_secure: true`
- Consider `SameSite: Strict`
- Rotate secrets via environment variables
- Monitor JWKS refresh logs

---

## 11. Configuration samples

```yaml
auth:
  enabled: true
  provider: microsoft
  session:
    timeout_seconds: 3600
    cookie_name: ark_session
    cookie_secure: true      # Required for HTTPS
    cookie_http_only: true
    same_site: Strict        # More secure for production
  providers:
    - name: microsoft
      authority: "https://login.microsoftonline.com/<TENANT_ID>/v2.0"
      client_id: "<CLIENT_ID>"
      client_secret: "<CLIENT_SECRET>"  # Required for Web apps in production
      discovery: true
      scopes: "openid profile email https://graph.microsoft.com/User.Read"
      groups:
        admin: "<ADMIN_GROUP_OBJECT_ID>"  # Object ID of admin group
        users: "<USER_GROUP_OBJECT_ID>"   # Object ID of user group
```

---

