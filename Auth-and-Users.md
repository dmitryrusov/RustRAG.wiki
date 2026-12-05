# Access and users

Authentication in RustRAG is optional. Without it the server is open for reading and
writing, but administration (`PUT /settings`, `/admin/users`) responds with **403**.
For a production environment the token is mandatory.

---

## Enabling

```powershell
$env:RUSTRAG_API_TOKEN = "change-me-please-16+"
.\rustrag.exe serve --workspace .\data\ws\demo --addr 0.0.0.0:8080
```

```bash
export RUSTRAG_API_TOKEN="change-me-please-16+"
rustrag serve --workspace ./data/ws/demo --addr 0.0.0.0:8080
```

Requirements:

- length of at least **16 characters**;
- it is better to store the token in a file and mount it as a secret:
  `RUSTRAG_API_TOKEN_FILE=/run/secrets/api-token`;
- if both are set, `RUSTRAG_API_TOKEN` takes priority; the file is read when the variable is empty.

Create a file:

```bash
openssl rand -base64 32 > /run/secrets/api-token
chmod 600 /run/secrets/api-token
```

```powershell
# Windows
$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
[Convert]::ToBase64String($bytes) | Set-Content .\api-token -NoNewline
```

After the token is enabled:

- `/health`, `/auth-status`, `/login`, pages and static files remain public;
- other routes require `Authorization: Bearer`, `X-API-Key` or a cookie;
- anonymous `/health` does not show directories and provider addresses.

---

## Login methods

| Method | Header/form | For whom |
|---|---|---|
| Operator token | `Authorization: Bearer <token>` | Scripts, external applications, master access. |
| API key | `X-API-Key: <token>` | Clients that cannot do Bearer. |
| Cookie | `rustrag_token=<JWT>` | The browser after `/login`. |
| Local user | `POST /login` with name and password | People created at `/admin`. |
| LDAP/AD | `POST /login` with domain name and password | Directory employees. |

### `POST /login`

JSON:

```json
{"username": "alice", "password": "secret"}
```

OAuth2 form:

```text
username=alice&password=secret
```

Operator token — empty name:

```json
{"username": "", "password": "<token>"}
```

Response:

```json
{
  "access_token": "<JWT>",
  "token_type": "bearer",
  "expires_in": 28800,
  "auth_mode": "enabled",
  "username": "api",
  "role": "admin"
}
```

The JWT is signed with HS256 and is valid for 8 hours. Cookie: `HttpOnly; SameSite=Strict; Path=/`.
All open sessions end when the token changes.

Attempt limiting: `RUSTRAG_LOGIN_ATTEMPTS` (10) per name or address,
`RUSTRAG_LOGIN_REFILL_SECS` (6) to restore one attempt. Exceeding — **429**
with `Retry-After`.

---

## Users and roles

Roles:

| Role | Permissions |
|---|---|
| `admin` | Everything, including settings and user management. |
| `viewer` | Reading and queries; without rules — in all workspaces. |

Name restrictions: 3–32 characters, only `a-z`, `0-9`, `.`, `_`, `-`.
Password — at least 8 characters, stored as PBKDF2-SHA256 with a salt.

### API

```http
GET    /admin/users
POST   /admin/users
PATCH  /admin/users/{name}
DELETE /admin/users/{name}
```

Creation:

```json
{
  "username": "alice",
  "password": "secret123",
  "role": "viewer",
  "access": [
    {"workspace": "gost*", "read": true}
  ]
}
```

Update (the role does not change):

```json
{"password": "newsecret", "disabled": false, "access": []}
```

- `disabled: true` — the user's next request gets **401**;
- `access: []` — remove the rules and return to the role's permissions;
- deletion — the user disappears, their session stops working.

The list is read on every request: changes apply immediately, including to already
open sessions.

---

## Workspace permissions

By default an account has the permissions of its role. An administrator can set rules
per workspace — one per pattern:

```json
{
  "access": [
    {"workspace": "*", "read": true},
    {"workspace": "gost*", "read": true},
    {"workspace": "notes", "create": true, "read": true, "update": true, "delete": true},
    {"workspace": "secret"}
  ]
}
```

| Field | What it allows |
|---|---|
| `workspace` | Exact name, a prefix with `*`, or `*` for all. |
| `create` | Add documents, chunks, entities, relations; create a workspace. |
| `read` | Read, list, query. |
| `update` | Edit and merge the graph, re-index, cancel the queue, save/close the workspace. |
| `delete` | Delete documents and graph elements. |

Rules:

- the most specific rule applies: exact name, then the longest prefix, then `*`;
- a rule without flags **hides** a workspace that `*` would open;
- one pattern can have only one rule;
- the administrator is not subject to rules;
- an account without rules keeps the role's access;
- rules are stored in the account and survive re-login (for local accounts).

What counts as an action:

| Action | Routes |
|---|---|
| **read** | All `GET`, `/query*`, `/workspaces/{name}/query`, `/api/chat`, `/api/generate`, document list. |
| **create** | `/documents/text\|texts\|upload\|scan`, `/workspaces/{name}/index\|chunks\|records`, creating entities/relations, `POST /workspaces/{name}`. |
| **update** | Graph edit/merge, `reprocess_failed`, pipeline cancellation, `/save`, `/close`. |
| **delete** | `DELETE /documents`, `/documents/delete_document`, deleting entities/relations. |

`GET /workspaces` shows only workspaces that are readable. A request that the
rules do not describe is rejected for an account with rules (**403**).

---

## LDAP / Active Directory

Directory login is enabled by environment variables (secrets do not go into the settings
file). A mandatory condition is enabled authorization (token). An empty
`RUSTRAG_LDAP_URL` disables the feature.

### Variables

| Variable | Purpose |
|---|---|
| `RUSTRAG_LDAP_URL` | `ldap://host:389` or `ldaps://host:636`. |
| `RUSTRAG_LDAP_STARTTLS` | `true` — upgrade `ldap://` to StartTLS. |
| `RUSTRAG_LDAP_TLS_INSECURE` | `true` — do not verify the certificate (tests only). |
| `RUSTRAG_LDAP_BIND_DN`, `RUSTRAG_LDAP_BIND_PASSWORD` / `_FILE` | Service account for search; without it, search is anonymous. |
| `RUSTRAG_LDAP_USER_DN_TEMPLATE` | Direct bind, `{username}` is substituted (`{username}@corp.example`). Then the service account is not needed. |
| `RUSTRAG_LDAP_USER_BASE` | Where to search for users (mandatory). |
| `RUSTRAG_LDAP_USER_FILTER` | Filter, default `(&(objectClass=inetOrgPerson)(uid={username}))`. |
| `RUSTRAG_LDAP_USERNAME_ATTR` | Name attribute in RustRAG, default `uid`. |
| `RUSTRAG_LDAP_MEMBER_ATTR` | User group attribute, default `memberOf`; `none` disables it. |
| `RUSTRAG_LDAP_GROUP_BASE` | Search base for groups by member. |
| `RUSTRAG_LDAP_GROUP_FILTER` | Group filter, default `(&(objectClass=groupOfNames)(member={dn}))`. |
| `RUSTRAG_LDAP_ADMIN_GROUPS` | DNs of administrator groups separated by `;`. |
| `RUSTRAG_LDAP_VIEWER_GROUPS` | DNs of reader groups separated by `;`. |
| `RUSTRAG_LDAP_DEFAULT_ROLE` | `viewer` or `none` for a person outside the lists. |
| `RUSTRAG_LDAP_GROUP_RULES_FILE`, `RUSTRAG_LDAP_GROUP_RULES` | Workspace permissions by group (JSON). |
| `RUSTRAG_LDAP_TIMEOUT_SECS` | Limit for one login, default 10. |

### How login happens

1. The user is found by the filter.
2. A bind is performed as this user with the entered password — the directory decides.
3. An empty password is rejected **before** the request (many servers treat it as a successful
   anonymous bind).
4. The role is determined by groups: administrator, reader, otherwise the default role.
5. Workspace rules (if configured) are computed by groups and replace the stored ones.
6. The account appears in the `/admin` list marked `ldap`; the password is not stored.

A local account is never passed to the directory: the directory cannot intercept
a name created by an administrator. A wrong password or the absence of an allowed group — **401**;
an unavailable directory — **503**. The API token continues to work as the master key.

### Default role

- If `RUSTRAG_LDAP_VIEWER_GROUPS` is not set — a person outside the lists gets `viewer`.
- If the reader list is set — a person outside the lists gets `none` (denial) until
  `RUSTRAG_LDAP_DEFAULT_ROLE` is explicitly `viewer`.

### Per-group permissions

`RUSTRAG_LDAP_GROUP_RULES_FILE` (or JSON in `RUSTRAG_LDAP_GROUP_RULES`):

```json
[
  {"group": "*", "access": [{"workspace": "*"}]},
  {"group": "cn=readers,ou=groups,dc=corp,dc=example",
   "access": [{"workspace": "gost*", "read": true}]},
  {"group": "cn=editors,ou=groups,dc=corp,dc=example",
   "access": [{"workspace": "notes", "create": true, "read": true, "update": true, "delete": true}]}
]
```

- `*` — everyone who logged in.
- Each of the person's groups listed in the file adds its rules.
- Rules of one pattern merge by flags: any flag from any group yields the flag.
- The result **replaces** the account's rules on every login.
- A rule without flags closes everything that is not opened by others.
- An account outside the listed groups keeps the role's access.
- The file is validated at startup: a duplicate group, a bad pattern or broken JSON stop the server.

If rules come from groups, you cannot edit the LDAP account's permissions at `/admin` —
that is the directory's source of truth.

### Active Directory example

```text
RUSTRAG_LDAP_URL=ldaps://dc1.corp.example:636
RUSTRAG_LDAP_BIND_DN=CN=svc-rustrag,OU=Service,DC=corp,DC=example
RUSTRAG_LDAP_BIND_PASSWORD_FILE=/run/secrets/ldap-bind
RUSTRAG_LDAP_USER_BASE=DC=corp,DC=example
RUSTRAG_LDAP_USER_FILTER=(&(objectCategory=person)(objectClass=user)(sAMAccountName={username}))
RUSTRAG_LDAP_USERNAME_ATTR=sAMAccountName
RUSTRAG_LDAP_ADMIN_GROUPS=CN=RustRAG Admins,OU=Groups,DC=corp,DC=example
RUSTRAG_LDAP_VIEWER_GROUPS=CN=RustRAG Users,OU=Groups,DC=corp,DC=example
RUSTRAG_LDAP_GROUP_RULES_FILE=/etc/rustrag/group-rules.json
```

Nested groups:

```text
RUSTRAG_LDAP_GROUP_BASE=DC=corp,DC=example
RUSTRAG_LDAP_GROUP_FILTER=(&(objectClass=group)(member:1.2.840.113556.1.4.1941:={dn}))
```

Certificates for `ldaps://` and StartTLS are taken from the container/system trust store. For a private
CA specify `SSL_CERT_FILE=/path/to/ca-bundle.pem`.

### Test directory

The repository has an `ldap` profile with OpenLDAP and a second RustRAG:

```powershell
powershell -File deploy\ldap\init.ps1
docker compose -f deploy\compose.yml --profile ldap up -d --build openldap rustrag-ldap
```

- login: `http://127.0.0.1:18088/`;
- directory: `ldap://127.0.0.1:18389`, `ldaps://127.0.0.1:18636`;
- base: `dc=rustrag,dc=test`;
- `alice` — administrator, `bob`/`Dave.Smith` — readers, `carol` — no group (denial);
- passwords are generated in `deploy/ldap/.generated/` and do not get into git.

The feature has been tested against OpenLDAP (plain, StartTLS, `ldaps://`, `memberOf` and group
search); there has been no production run against a real Active Directory — verify it in your
environment.

---

## Security

- **TLS.** RustRAG does not terminate TLS. Put a reverse proxy (nginx, Caddy, Traefik) in front and
  pass `X-Forwarded-Host`; otherwise cookies and the token go over HTTP.
- **Origin/CSRF.** A request that changes data is rejected with 403 if `Origin` does not match
  the server. API clients without `Origin` are not affected. CORS is disabled by default;
  `RUSTRAG_CORS_ORIGINS` adds trusted origins.
- **Secrets.** Provider keys — env/files only; do not commit `.env`, `server.json`,
  `users.json`, `api-token`.
- **Files.** `<data dir>/.rustrag/` contains password hashes and settings; the directory is hidden from
  document scanning.
- **Rotation.** Change the token (`RUSTRAG_API_TOKEN_FILE`) and restart the server — all
  sessions end. User passwords are changed via `PATCH /admin/users/{name}`.
- **Disabling.** `disabled: true` blocks the user immediately; deletion also
  works.
- **Recovery.** If the token is lost, set a new one in the environment and restart.
  If saved settings prevent startup — `RUSTRAG_IGNORE_STORED_SETTINGS=1`.

---

## Production checklist

1. `RUSTRAG_API_TOKEN` ≥ 16 characters, stored as a file.
2. TLS termination on the proxy, `X-Forwarded-Host` configured.
3. `RUSTRAG_CORS_ORIGINS` contains only real frontend origins.
4. An administrator is created; the token is used only for automation.
5. For LDAP, administrator and reader groups are set; group rules verified.
6. `RUSTRAG_RESTART_SUPERVISED=1` if the restart button is needed.
7. A backup of `.rustrag/` and workspaces is configured.
