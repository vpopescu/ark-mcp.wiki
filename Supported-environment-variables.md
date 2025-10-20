# Environment Variables

This document describes all environment variables supported by the Ark MCP server, grouped by their functional domain.

## Configuration

| Variable          | Description                    | Default                                                                                     | Example                |
| ----------------- | ------------------------------ | ------------------------------------------------------------------------------------------- | ---------------------- |
| `ARK_CONFIG_PATH` | Path to the configuration file | Windows: `%HOME%\ark\config` or `%USERPROFILE%\ark\config`<br>Linux/Unix: `/etc/ark/config` | `/etc/ark/config.yaml` |

## Server Configuration

| Variable                      | Description                        | Default          | Example        |
| ----------------------------- | ---------------------------------- | ---------------- | -------------- |
| `ARK_TRANSPORT`               | MCP transport protocol             | `stdio`          | `sse`          |
| `ARK_MCP_BIND_ADDRESS`        | Bind address for MCP server        | `127.0.0.1:3001` | `0.0.0.0:3001` |
| `ARK_MANAGEMENT_BIND_ADDRESS` | Bind address for management server | `127.0.0.1:8000` | `0.0.0.0:8000` |
| `ARK_DISABLE_API`             | Disable the management API server  | `false`          | `true`         |

## Security & Verification

| Variable                      | Description                                                            | Default | Example |
| ----------------------------- | ---------------------------------------------------------------------- | ------- | ------- |
| `ARK_INSECURE_SKIP_SIGNATURE` | Skip OCI image signature verification (not recommended for production) | `false` | `true`  |
| `ARK_USE_SIGSTORE_TUF_DATA`   | Use Sigstore TUF data for signature verification                       | `true`  | `false` |

## TLS Configuration

These environment variables allow TLS configuration to be set through environment variables, overriding any TLS settings in the YAML configuration file.

| Variable                  | Description                           | Default                                                                          | Example                           |
| ------------------------- | ------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------- |
| `ARK_TLS_KEY`             | Path to TLS private key file          | Windows: `%PROGRAMDATA%\ark\tls\key.pem`<br>Linux/Unix: `/etc/ark/tls/key.pem`   | `C:\ProgramData\ark\tls\key.pem`  |
| `ARK_TLS_CERT`            | Path to TLS certificate file          | Windows: `%PROGRAMDATA%\ark\tls\cert.pem`<br>Linux/Unix: `/etc/ark/tls/cert.pem` | `C:\ProgramData\ark\tls\cert.pem` |
| `ARK_TLS_SILENT_INSECURE` | Suppress insecure connection warnings | `false`                                                                          | `true`                            |

## Database & Persistence

| Variable                    | Description                                        | Default                                                                  | Example              |
| --------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------ | -------------------- |
| `ARK_DB_PATH`               | Path to the database file                          | Windows: `%PROGRAMDATA%\ark\ark.db`<br>Linux/Unix: `/var/lib/ark/ark.db` | `C:\data\ark.db`     |
| `ARK_AUTO_APPLY_MIGRATIONS` | Automatically apply database migrations on startup | `true`                                                                   | `false`              |
| `ARK_MIGRATIONS_DIR`        | Directory containing database migration files      | Built-in migrations directory                                            | `/custom/migrations` |

## Logging

| Variable   | Description                 | Default         | Example          |
| ---------- | --------------------------- | --------------- | ---------------- |
| `RUST_LOG` | Logging level and filtering | `info,log=warn` | `ark=debug,warn` |

## Authentication

These environment variables allow authentication to be configured entirely through environment variables, overriding any authentication settings in the YAML configuration file. When any `ARK_AUTH_*` variables are set, they take precedence over YAML config.

| Variable                   | Description                                                                | Default                | Example                                                                       |
| -------------------------- | -------------------------------------------------------------------------- | ---------------------- | ----------------------------------------------------------------------------- |
| `ARK_AUTH_ENABLED`         | Enable/disable authentication                                              | `false`                | `true`                                                                        |
| `ARK_AUTH_PROVIDER`        | Active identity provider (microsoft/google)                                | None                   | `microsoft`                                                                   |
| `ARK_AUTH_AUTHORITY`       | OIDC authority URL (optional, overrides tenant-based construction)         | None                   | `https://login.microsoftonline.com/12345678-1234-1234-1234-123456789abc/v2.0` |
| `ARK_AUTH_CLIENT_ID`       | OAuth client ID (for selected provider)                                    | None                   | `fd9bf055-5f72-49af-9bd7-c40905586de9`                                        |
| `ARK_AUTH_CLIENT_SECRET`   | OAuth client secret (for selected provider)                                | None                   | `your-client-secret-here`                                                     |
| `ARK_AUTH_SCOPES`          | OAuth scopes to request (space-separated)                                  | `openid profile email` | `openid profile email https://graph.microsoft.com/User.Read`                  |
| `ARK_AUTH_GROUPS_ADMIN`    | Group ID/name for admin users                                              | None                   | `e7f3a8a8-8b3a-4f88-9c3a-0123456789ab`                                        |
| `ARK_AUTH_GROUPS_USERS`    | Group ID/name for regular users (optional, restricts non-admin access)     | None                   | `b12c3456-789d-4e2f-a123-456789abcdef`                                        |
| `ARK_AUTH_ENTRA_TENANT_ID` | Microsoft Entra ID tenant ID (used to construct authority if not provided) | None                   | `24e533d9-0000-0000-0000-f76ece3ee6e2`                                        |

## Notes

- Environment variables take precedence over configuration file settings for their corresponding options
- Boolean values should be set to `true` or `false` (case-insensitive)

