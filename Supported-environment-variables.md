# Environment Variables

This document describes all environment variables supported by the Ark MCP server.

| Category | Variable | Description | Default | Example |
| -------- | -------- | ----------- | ------- | ------- |
| Configuration | `ARK_CONFIG_PATH` | Path to the configuration file | Windows: `%HOME%\ark\config` or `%USERPROFILE%\ark\config`<br>Linux/Unix: `/etc/ark/config` | `/etc/ark/config.yaml` |
| Server | `ARK_TRANSPORT` | MCP transport protocol | `stdio` | `sse` |
| Server | `ARK_MCP_BIND_ADDRESS` | Bind address for MCP server | `127.0.0.1:3001` | `0.0.0.0:3001` |
| Server | `ARK_MANAGEMENT_BIND_ADDRESS` | Bind address for management server | `127.0.0.1:8000` | `0.0.0.0:8000` |
| Server | `ARK_DISABLE_API` | Disable the management API server | `false` | `true` |
| Security | `ARK_INSECURE_SKIP_SIGNATURE` | Skip OCI image signature verification (not recommended for production) | `false` | `true` |
| Security | `ARK_USE_SIGSTORE_TUF_DATA` | Use Sigstore TUF data for signature verification | `true` | `false` |
| TLS | `ARK_TLS_KEY` | Path to TLS private key file | Windows: `%PROGRAMDATA%\ark\tls\key.pem`<br>Linux/Unix: `/etc/ark/tls/key.pem` | `C:\ProgramData\ark\tls\key.pem` |
| TLS | `ARK_TLS_CERT` | Path to TLS certificate file | Windows: `%PROGRAMDATA%\ark\tls\cert.pem`<br>Linux/Unix: `/etc/ark/tls/cert.pem` | `C:\ProgramData\ark\tls\cert.pem` |
| TLS | `ARK_TLS_SILENT_INSECURE` | Suppress insecure connection warnings | `false` | `true` |
| Database | `ARK_DB_PATH` | Path to the database file | Windows: `%PROGRAMDATA%\ark\ark.db`<br>Linux/Unix: `/var/lib/ark/ark.db` | `C:\data\ark.db` |
| Database | `ARK_AUTO_APPLY_MIGRATIONS` | Automatically apply database migrations on startup | `true` | `false` |
| Database | `ARK_MIGRATIONS_DIR` | Directory containing database migration files | Built-in migrations directory | `/custom/migrations` |
| Logging | `RUST_LOG` | Logging level and filtering | `info,log=warn` | `ark=debug,warn` |
| Authentication | `ARK_AUTH_ENABLED` | Enable/disable authentication | `false` | `true` |
| Authentication | `ARK_AUTH_PROVIDER` | Active identity provider (microsoft/google) | None | `microsoft` |
| Authentication | `ARK_AUTH_AUTHORITY` | OIDC authority URL (optional, overrides tenant-based construction) | None | `https://login.microsoftonline.com/12345678-1234-1234-1234-123456789abc/v2.0` |
| Authentication | `ARK_AUTH_CLIENT_ID` | OAuth client ID (for selected provider) | None | `fd9bf055-5f72-49af-9bd7-c40905586de9` |
| Authentication | `ARK_AUTH_CLIENT_SECRET` | OAuth client secret (for selected provider) | None | `your-client-secret-here` |
| Authentication | `ARK_AUTH_SCOPES` | OAuth scopes to request (space-separated) | `openid profile email` | `openid profile email https://graph.microsoft.com/User.Read` |
| Authentication | `ARK_AUTH_GROUPS_ADMIN` | Group ID/name for admin users | None | `e7f3a8a8-8b3a-4f88-9c3a-0123456789ab` |
| Authentication | `ARK_AUTH_GROUPS_USERS` | Group ID/name for regular users (optional, restricts non-admin access) | None | `b12c3456-789d-4e2f-a123-456789abcdef` |
| Authentication | `ARK_AUTH_ENTRA_TENANT_ID` | Microsoft Entra ID tenant ID (used to construct authority if not provided) | None | `24e533d9-0000-0000-0000-f76ece3ee6e2` |


## Notes

- Environment variables take precedence over configuration file settings for their corresponding options
- Boolean values should be set to `true` or `false` (case-insensitive)
- Path variables should use the appropriate path separator for your operating system