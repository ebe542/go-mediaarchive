# Command reference

This page documents the commands currently provided by Go Media Archive. Run
development commands from the repository root. Examples use Git Bash, while
the Go project tool behaves consistently across supported operating systems.

## Programs

Source commands and release binaries provide the same behavior:

| Purpose | Development command | Release binary |
| --- | --- | --- |
| REST API server | `go run ./cmd/server` | `go-mediaarchive-server` |
| End-user console | `go run ./cmd/client` | `go-mediaarchive-client` |
| Administrator console | `go run ./cmd/admin` | `go-mediaarchive-admin` |

Examples below use development commands. Replace the `go run ./cmd/...` prefix
with the corresponding installed binary when using a release.

## Configuration precedence

Runtime configuration uses this precedence:

```text
command-line flag > environment variable > built-in default
```

| Setting | Flag | Environment variable | Default |
| --- | --- | --- | --- |
| Server listener | `--addr` | `MEDIAARCHIVE_ADDR` | `127.0.0.1:8080` |
| SQLite database | `--database` | `MEDIAARCHIVE_DATABASE` | `data/mediaarchive.db` |
| Managed content | `--content-directory` | `MEDIAARCHIVE_CONTENT_DIRECTORY` | `data/content` |
| Maximum upload bytes | `--maximum-upload-size` | `MEDIAARCHIVE_MAXIMUM_UPLOAD_SIZE` | `1073741824` |
| TLS certificate | `--tls-certificate` | `MEDIAARCHIVE_TLS_CERTIFICATE` | disabled |
| TLS private key | `--tls-private-key` | `MEDIAARCHIVE_TLS_PRIVATE_KEY` | disabled |
| Enrollment lifetime | `--password-enrollment-lifetime` | `MEDIAARCHIVE_PASSWORD_ENROLLMENT_LIFETIME` | `24h` |
| Client server URL | `--server` | `MEDIAARCHIVE_SERVER` | `http://127.0.0.1:8080` |
| Additional trusted CA | `--ca-certificate` | none | system trust only |

The administrator bootstrap uses only its command-line options because it is a
local, offline operation.

## Server

### Local loopback server

Plain HTTP is permitted only for loopback development addresses:

```bash
go run ./cmd/server \
  --addr 127.0.0.1:8080 \
  --database ./data/mediaarchive.db \
  --content-directory ./data/content \
  --maximum-upload-size 1073741824
```

### HTTPS server

Both certificate files must be configured together. The server requires TLS
1.3 or newer. `CERTIFICATE_DIRECTORY` is a shell helper used only by these
examples; it is not an application configuration variable.

```bash
export CERTIFICATE_DIRECTORY=/path/to/go-mediaarchive-certificates && \
go run ./cmd/server \
  --addr 0.0.0.0:8443 \
  --database ./data/mediaarchive.db \
  --tls-certificate "$CERTIFICATE_DIRECTORY/server.crt" \
  --tls-private-key "$CERTIFICATE_DIRECTORY/server.key"
```

### Enrollment lifetime

Use a Go duration to change the validity of newly issued enrollment tokens:

```bash
go run ./cmd/server --password-enrollment-lifetime 12h
```

### Environment example

```bash
export CERTIFICATE_DIRECTORY=/path/to/go-mediaarchive-certificates && \
export MEDIAARCHIVE_ADDR=127.0.0.1:8443 && \
export MEDIAARCHIVE_DATABASE=./data/mediaarchive.db && \
export MEDIAARCHIVE_CONTENT_DIRECTORY=./data/content && \
export MEDIAARCHIVE_MAXIMUM_UPLOAD_SIZE=1073741824 && \
export MEDIAARCHIVE_TLS_CERTIFICATE="$CERTIFICATE_DIRECTORY/server.crt" && \
export MEDIAARCHIVE_TLS_PRIVATE_KEY="$CERTIFICATE_DIRECTORY/server.key" && \
export MEDIAARCHIVE_PASSWORD_ENROLLMENT_LIFETIME=12h && \
go run ./cmd/server
```

## Local test certificates

Keep test certificates and all private keys outside the repository. The
following example creates a private test CA and a server certificate valid for
`localhost` and `127.0.0.1`.

```bash
export CERTIFICATE_DIRECTORY=/path/to/go-mediaarchive-certificates && \
mkdir -p "$CERTIFICATE_DIRECTORY" && \
cd "$CERTIFICATE_DIRECTORY" && \
openssl req -x509 \
  -newkey rsa:3072 \
  -sha256 \
  -days 3650 \
  -nodes \
  -keyout test-ca.key \
  -out test-ca.crt \
  -subj "/CN=Media Archive Test CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" && \
openssl req -new \
  -newkey rsa:3072 \
  -sha256 \
  -nodes \
  -keyout server.key \
  -out server.csr \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment" \
  -addext "extendedKeyUsage=serverAuth" && \
openssl x509 -req \
  -in server.csr \
  -CA test-ca.crt \
  -CAkey test-ca.key \
  -CAcreateserial \
  -copy_extensions copy \
  -days 365 \
  -sha256 \
  -out server.crt && \
rm server.csr && \
openssl verify -CAfile test-ca.crt server.crt
```

`test-ca.key` and `server.key` are secrets. Only `test-ca.crt` is passed to a
client. The current server authenticates users with passwords and bearer
sessions; mutual TLS client certificates are not implemented yet.

## First administrator

Bootstrap is an offline operation against the SQLite database. It succeeds only
when the database contains no users.

```bash
go run ./cmd/admin bootstrap \
  --database ./data/mediaarchive.db \
  --username archive_admin \
  --display-name "Archive Administrator"
```

The command requests and confirms the password without terminal echo. Passwords
and tokens must never be supplied as command arguments, environment variables,
or committed files.

## End-user console

### Start the console

For local HTTP:

```bash
go run ./cmd/client --server http://127.0.0.1:8080
```

For HTTPS with the test CA:

```bash
export CERTIFICATE_DIRECTORY=/path/to/go-mediaarchive-certificates && \
go run ./cmd/client \
  --server https://localhost:8443 \
  --ca-certificate "$CERTIFICATE_DIRECTORY/test-ca.crt"
```

### One-shot health check

```bash
go run ./cmd/client --server http://127.0.0.1:8080 health
```

### Interactive commands

| Command | Authentication | Purpose | Example |
| --- | --- | --- | --- |
| `help` | No | Show available commands. | `help` |
| `health` | No | Check server availability. | `health` |
| `login <username>` | No | Create an in-memory authenticated session. | `login archive_user` |
| `logout` | Yes | Revoke the current session. | `logout` |
| `me` | Yes | Show the current user identity. | `me` |
| `password enroll` | No | Set the initial password with an enrollment token. | `password enroll` |
| `password change` | Yes | Change the current user's password. | `password change` |
| `media list [limit]` | Yes | Start an unfiltered discoverable-media directory. | `media list 20` |
| `media search [limit]` | Yes | Prompt for search text and an optional media type. | `media search 20` |
| `media next` | Yes | Load the next page with the active media filters. | `media next` |
| `media first` | Yes | Return to the first page with the active media filters. | `media first` |
| `media get <id>` | Yes | Show complete discoverable metadata for one medium. | `media get 123e4567-e89b-12d3-a456-426614174000` |
| `exit` | No | Attempt logout and close the console. | `exit` |
| `quit` | No | Alias for `exit`. | `quit` |
| `bye` | No | Alias for `exit`. | `bye` |

The access token exists only in process memory. EOF and a normal interrupt also
attempt to revoke an active session. The prompt identifies
the authenticated user, for example `archive_user@mediaarchive>`. Before login
and after logout it uses `anonymous@mediaarchive>`.

Invalid interactive field values repeat only the affected prompt. Values already
accepted during the current operation do not need to be entered again. API
errors still end the current operation and return to the command prompt.

### Discover media

`media list` shows media owned by the authenticated user and media for which
that user has an explicit `discover` grant. `media search` performs the same
authorization-aware lookup and prompts for a required title-or-author substring
and an optional exact type: `book`, `document`, or `video`.

Both commands accept a page limit from 1 through 100 and use 50 by default.
Results use descending creation time and media ID. The console retains the
active filters and opaque continuation cursor only in process memory. The
`media next` command advances the result set, while `media first` repeats its
first page.
Starting another list or search replaces the retained state. Login, logout,
password replacement, and process exit clear it.

List output contains the media ID, type, title, authors, and creation time.
`media get` displays all public metadata, including the original filename,
MIME type, byte size, SHA-256 checksum, owner ID, and timestamps. Displayed
times use the operating system's current local time zone.

An explicit `discover` grant exposes metadata only. It does not grant `read`
access to the media bytes. Global `viewer`, `editor`, and `admin` roles do not
bypass this per-media boundary.

Example discovery session:

```text
$ go run ./cmd/client --server https://archive.example.test:8443 --ca-certificate /path/to/archive-ca.crt
anonymous@mediaarchive> login archive_user
Password:
Logged in as archive_user.
archive_user@mediaarchive> media search 20
Search title or author: security
Media type (book|document|video, blank for any): book
123e4567-e89b-12d3-a456-426614174000  book      "Security Engineering"  authors=Example Author  created=<local timestamp>
More media are available; use 'media next'.
archive_user@mediaarchive> media next
<next authorized result page>
archive_user@mediaarchive> media first
<first authorized result page>
archive_user@mediaarchive> media get 123e4567-e89b-12d3-a456-426614174000
ID: 123e4567-e89b-12d3-a456-426614174000
Title: Security Engineering
Authors: Example Author
Type: book
Original filename: security-engineering.pdf
MIME type: application/pdf
Size: 4096 bytes
SHA-256: <sha256-checksum>
Owner ID: 223e4567-e89b-12d3-a456-426614174000
Created: <local timestamp>
Updated: <local timestamp>
archive_user@mediaarchive> logout
Logged out.
anonymous@mediaarchive> exit
```

## Administrator console

### Start the console

For local HTTP:

```bash
go run ./cmd/admin --server http://127.0.0.1:8080
```

For HTTPS with the test CA:

```bash
export CERTIFICATE_DIRECTORY=/path/to/go-mediaarchive-certificates && \
go run ./cmd/admin \
  --server https://localhost:8443 \
  --ca-certificate "$CERTIFICATE_DIRECTORY/test-ca.crt"
```

Only a user with the global `admin` role may remain logged in to this console.
A session created for another role is immediately revoked.

The prompt changes from `anonymous@mediaarchive-admin>` to a form such as
`archive_admin@mediaarchive-admin>` after login. Displayed timestamps use the
operating system's current local time zone and retain their numeric UTC offset.

### Interactive commands

| Command | Purpose | Example |
| --- | --- | --- |
| `help` | Show available commands. | `help` |
| `health` | Check server availability. | `health` |
| `login <username>` | Create and verify an administrator session. | `login archive_admin` |
| `logout` | Revoke the current session. | `logout` |
| `me` | Show the current administrator identity. | `me` |
| `user list [limit]` | Start at the first user page. | `user list 20` |
| `user next` | Load the next page using the in-memory cursor. | `user next` |
| `user first` | Return to the first page with the current limit. | `user first` |
| `user get <id>` | Show one user. | `user get 123e4567-e89b-12d3-a456-426614174000` |
| `user create` | Prompt for and create a user without a password. | `user create` |
| `user update <id>` | Prompt for mutable user properties. | `user update 123e4567-e89b-12d3-a456-426614174000` |
| `user activate <id>` | Allow a deactivated user to authenticate again. | `user activate 123e4567-e89b-12d3-a456-426614174000` |
| `user deactivate <id>` | Block authentication and revoke the user's sessions. | `user deactivate 123e4567-e89b-12d3-a456-426614174000` |
| `user delete <id>` | Permanently delete a user after exact username confirmation. | `user delete 123e4567-e89b-12d3-a456-426614174000` |
| `password enrollment <user-id>` | Issue a one-time initial-password token. | `password enrollment 123e4567-e89b-12d3-a456-426614174000` |
| `password change` | Change the administrator's own password. | `password change` |
| `audit list [limit]` | Prompt for filters and start at the first audit-event page. | `audit list 20` |
| `audit next` | Load the next audit page with the active filters. | `audit next` |
| `audit first` | Return to the first audit page with the active filters. | `audit first` |
| `exit`, `quit`, `bye` | Attempt logout and close the console. | `exit` |

`user list` accepts limits from 1 through 100 and uses 50 by default. The
continuation cursor is retained internally and is cleared on logout.

`audit list` uses the same limit range and default. It prompts for optional
inclusive `from`, exclusive `to`, actor ID, exact event type, and exact outcome
filters. Enter timestamps as RFC3339 values with an explicit UTC offset, for
example `2026-10-14T09:00:00+02:00`. Press Enter at any filter prompt to leave
that filter unrestricted. Invalid values repeat only the affected prompt.

Audit results display timestamps in the operating system's local time zone.
The console retains filters and the opaque continuation cursor in memory for
`audit next` and `audit first`; logout and password changes clear that state.
Supported event types are documented in
[Milestone 21](milestones/021-security-audit-logging.md#event-types), and valid
outcomes are `success`, `denied`, and `failure`.

### Inspect audit events

List denied content-access events for one actor:

```text
archive_admin@mediaarchive-admin> audit list 20
From (RFC3339, blank for any): 2026-10-01T00:00:00+02:00
To (RFC3339, blank for any):
Actor ID (blank for any): 123e4567-e89b-12d3-a456-426614174000
Event type (blank for any): media.content_read
Outcome (success|denied|failure, blank for any): denied
<local timestamp>  denied   media.content_read
  actor=archive_user (123e4567-e89b-12d3-a456-426614174000, viewer)  target=media:<media-id> "Reference Manual"  reason=missing_permission
More audit events are available; use 'audit next'.
archive_admin@mediaarchive-admin> audit next
```

The directory contains security metadata, not media content, credentials,
storage paths, or unrestricted server errors. Listing audit events creates its
own `audit.events_listed` event.

## Complete user enrollment scenario

Start with a running server and a bootstrapped administrator.

### 1. Create a user

```text
$ go run ./cmd/admin --server http://127.0.0.1:8080
anonymous@mediaarchive-admin> login archive_admin
Password:
Logged in as archive_admin.
archive_admin@mediaarchive-admin> user create
Username: archive_user
Display name: Archive User
Role (viewer|editor|admin): viewer
Created user archive_user (123e4567-e89b-12d3-a456-426614174000).
```

The actual generated user ID will differ from the example.

### 2. Issue an enrollment token

Use the generated user ID:

```text
archive_admin@mediaarchive-admin> password enrollment 123e4567-e89b-12d3-a456-426614174000
Enrollment token (shown once):
<one-time-enrollment-token>
Expires: <local timestamp with UTC offset>
archive_admin@mediaarchive-admin> logout
Logged out.
anonymous@mediaarchive-admin> exit
```

Transfer the token to the intended user through an appropriately protected
channel. Do not store it in shell history or project files.

### 3. Enroll the initial password

```text
$ go run ./cmd/client --server http://127.0.0.1:8080
anonymous@mediaarchive> password enroll
Enrollment token:
New password:
Confirm new password:
Password enrolled. You can now log in.
```

### 4. Log in and inspect the identity

```text
anonymous@mediaarchive> login archive_user
Password:
Logged in as archive_user.
archive_user@mediaarchive> me
ID: 123e4567-e89b-12d3-a456-426614174000
Username: archive_user
Display name: Archive User
Role: viewer
Active: true
```

### 5. Change the password

```text
archive_user@mediaarchive> password change
Current password:
New password:
Confirm new password:
Password changed. Log in again.
anonymous@mediaarchive> login archive_user
Password:
Logged in as archive_user.
archive_user@mediaarchive> exit
```

A successful password change revokes every server-side session owned by the
user, so a new login is required.

## Permanent user deletion

Use deactivation when access may need to be restored. Deletion is irreversible
and permanently removes the identity together with its password enrollment,
password credential, and server-side sessions.

The administrator console loads and displays the selected identity before
asking for its exact username. An incorrect value repeats only the confirmation
prompt. Submit an empty value to cancel without changing server data.

```text
archive_admin@mediaarchive-admin> user delete 123e4567-e89b-12d3-a456-426614174000
ID: 123e4567-e89b-12d3-a456-426614174000
Username: archive_user
Display name: Archive User
Role: viewer
Active: true
Type username "archive_user" to permanently delete this user (blank cancels): archive_user
Permanently deleted user archive_user (123e4567-e89b-12d3-a456-426614174000).
```

An administrator cannot delete their own identity, the last active
administrator, or a user who still owns media. Media ownership must first be
resolved by a future explicit transfer or media-deletion workflow. Grants held
for media owned by other users are removed with the account. Future audit
records must retain an independent actor snapshot and survive identity
deletion.

## REST API mapping

Graphical applications do not invoke either terminal program. They communicate
directly with the same HTTPS JSON API and implement equivalent session handling.
The complete machine-readable contract is maintained in
[`openapi.yaml`](openapi.yaml).

| CLI operation | Method and endpoint | Access |
| --- | --- | --- |
| Health | `GET /api/v1/health` | Public |
| Login | `POST /api/v1/auth/sessions` | Public, rate limited |
| Logout | `DELETE /api/v1/auth/sessions/current` | Authenticated |
| Current identity | `GET /api/v1/users/me` | Authenticated |
| User lookup | `GET /api/v1/users/{id}` | Administrator |
| User directory | `GET /api/v1/users?limit={limit}&cursor={cursor}` | Administrator |
| Audit directory | `GET /api/v1/audit-events?limit={limit}&cursor={cursor}` | Administrator |
| Create user | `POST /api/v1/users` | Administrator |
| Update user | `PUT /api/v1/users/{id}` | Administrator |
| Activate or deactivate | `PUT /api/v1/users/{id}/active` | Administrator |
| Permanently delete user | `DELETE /api/v1/users/{id}` | Administrator |
| Issue enrollment | `POST /api/v1/users/{id}/password-enrollment` | Administrator |
| Complete enrollment | `POST /api/v1/auth/password-enrollments` | Public, token protected and rate limited |
| Change own password | `PUT /api/v1/users/me/password` | Authenticated |
| Create media metadata | `POST /api/v1/media` | Active editor or administrator |
| Upload managed media | `POST /api/v1/media/uploads` | Active editor or administrator |
| Discover media | `GET /api/v1/media?query={query}&type={type}&limit={limit}&cursor={cursor}` | Owner or explicit `discover` permission per result |
| Read media metadata | `GET /api/v1/media/{id}` | Owner or explicit `discover` permission |
| Inspect managed content | `HEAD /api/v1/media/{id}/content` | Owner or explicit `read` permission |
| Stream managed content | `GET /api/v1/media/{id}/content` | Owner or explicit `read` permission |
| Replace media metadata | `PUT /api/v1/media/{id}` | Owner or explicit `update` permission |
| Delete media | `DELETE /api/v1/media/{id}` | Owner or explicit `delete` permission |
| Replace media grant | `PUT /api/v1/media/{id}/grants/{userId}` | Owner or explicit `share` permission |
| Read media grant | `GET /api/v1/media/{id}/grants/{userId}` | Owner or explicit `share` permission |
| List media grants | `GET /api/v1/media/{id}/grants` | Owner or explicit `share` permission |
| Revoke media grant | `DELETE /api/v1/media/{id}/grants/{userId}` | Owner or explicit `share` permission |

Successful API responses use JSON except operations returning HTTP `204 No
Content`. Authenticated requests send the opaque token as:

```http
Authorization: Bearer <access-token>
```

Tokens, passwords, and enrollment secrets must not be logged or placed in URLs.
Media responses never expose internal storage locations. Administrators receive
no implicit access to media owned by another user.

### Media-directory API

`GET /api/v1/media` accepts these optional query parameters:

| Parameter | Contract |
| --- | --- |
| `query` | Case-insensitive substring of the title or an author name; maximum 200 Unicode characters. |
| `type` | Exact `book`, `document`, or `video` value. |
| `limit` | Page size from 1 through 100; defaults to 50. |
| `cursor` | Opaque continuation value returned with the preceding page. |

Every supplied parameter must occur exactly once and must not be empty. Clients
omit unrestricted parameters instead of sending blank values. A successful
response has this shape:

```json
{
  "items": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "title": "Security Engineering",
      "authors": ["Example Author"],
      "originalFilename": "security-engineering.pdf",
      "type": "book",
      "mimeType": "application/pdf",
      "size": 4096,
      "sha256": "<lowercase-sha256-checksum>",
      "ownerId": "223e4567-e89b-12d3-a456-426614174000",
      "createdAt": "2026-10-27T08:00:00Z",
      "updatedAt": "2026-10-27T09:00:00Z"
    }
  ],
  "nextCursor": "<opaque-cursor>"
}
```

`items` is always an array, including on an empty final page. `nextCursor` is
omitted when no further page exists. Cursors bind the normalized search text,
media type, and page limit to an immutable `(createdAt, id)` position. Treat a
cursor as an indivisible value: do not decode, modify, log, or combine it with
different filters.

Authorization is applied inside the database query before pagination. Hidden
media therefore cannot influence a visible result page or count. Owners always
discover their own media; every other user needs an explicit grant containing
`discover`. The endpoint returns `401 Unauthorized` without a valid active
session, `400 Bad Request` for invalid filters or cursors, and a bounded
`500 Internal Server Error` for operational failures.
Directory traversal itself is not added to the permanent audit history because
ordinary searches and page changes could otherwise grow the immutable audit
log without a useful security event.

Upload managed content with the JSON metadata part first and the file part last:

```bash
export MEDIAARCHIVE_TOKEN='<access-token>' && \
curl --fail-with-body --silent --show-error \
  --header "Authorization: Bearer $MEDIAARCHIVE_TOKEN" \
  --form 'metadata={"title":"Security Engineering","authors":["Example Author"],"type":"book"};type=application/json' \
  --form 'file=@/path/to/security-engineering.pdf;type=application/pdf' \
  https://archive.example.test:8443/api/v1/media/uploads
```

The server derives the original filename, byte size, and SHA-256 checksum from
the file part. It never accepts a client-supplied storage path.

### Inspect and stream managed content

Inspect the representation headers without transferring content bytes:

```bash
export MEDIAARCHIVE_TOKEN='<access-token>' && \
export MEDIAARCHIVE_MEDIA_ID='<media-id>' && \
curl --fail-with-body --silent --show-error --head \
  --header "Authorization: Bearer $MEDIAARCHIVE_TOKEN" \
  "https://archive.example.test:8443/api/v1/media/$MEDIAARCHIVE_MEDIA_ID/content"
```

Request one bounded byte range and retain the response headers separately from
the selected content bytes:

```bash
export MEDIAARCHIVE_TOKEN='<access-token>' && \
export MEDIAARCHIVE_MEDIA_ID='<media-id>' && \
curl --fail-with-body --silent --show-error \
  --header "Authorization: Bearer $MEDIAARCHIVE_TOKEN" \
  --range 0-65535 \
  --dump-header content-range.headers \
  --output content-range.bin \
  "https://archive.example.test:8443/api/v1/media/$MEDIAARCHIVE_MEDIA_ID/content"
```

A request without `Range` returns `200 OK`. A satisfiable single range returns
`206 Partial Content`. Malformed, multiple, or unsatisfiable ranges return a
bounded JSON error with `416 Range Not Satisfiable`. Unknown media, missing
managed content, and media the caller may not read all use the same masked
`404 Not Found` response.

Successful content responses include an inline filename, a strong SHA-256
ETag, `Last-Modified`, `Accept-Ranges: bytes`, MIME-sniffing protection, and
private no-store cache policy. They never expose a storage key or server path.

The typed Go client validates these headers before writing any content bytes:

```go
metadata, err := archiveClient.StreamMediaContent(
    ctx,
    accessToken,
    mediaID,
    viewerWriter,
    client.CompleteContent(),
)
```

Use `client.BoundedRange(start, end)`, `client.OpenEndedRange(start)`, or
`client.SuffixRange(length)` when a viewer needs only part of a representation.
The destination is an application-provided `io.Writer`; the client neither
creates files nor retries a partially failed transfer automatically.

The `read` permission necessarily permits the server to transfer content bytes.
An authorized recipient can save those bytes or reconstruct a file from ranges.
The distinction between `read` and the future explicit `download` operation is
therefore an application, user-interface, and audit policy rather than DRM.
The interactive consoles do not persist media content in this milestone.

## Development checks

### OpenAPI lint

Optionally validate and lint the OpenAPI 3.1 specification with Redocly CLI.
This command requires Node.js and may download the validator without adding it
to the Go module:

```bash
npx --yes @redocly/cli lint docs/openapi.yaml
```

### Project checks

```console
go run ./cmd/projectctl check
```

Include the race detector:

```console
go run ./cmd/projectctl check --race
```

### Local Quality Gate

```console
go run ./cmd/projectctl quality-gate
```

Skip the race detector when it is unavailable:

```console
go run ./cmd/projectctl quality-gate --skip-race
```

Run the GitHub Actions `verify` job locally with `act` and Docker:

```console
go run ./cmd/projectctl quality-gate --act
```

### Individual Go checks

```bash
go fmt ./... && \
go mod tidy -diff && \
go mod verify && \
go vet ./... && \
go test -count=1 -cover ./... && \
go build ./... && \
git diff --check && \
git diff --cached --check
```

### Architecture documentation

Regenerate the package overview after changing package dependencies or package
comments:

```bash
go run ./tools/archdoc -output docs/architecture.md
```

### Release archives

```bash
go run ./cmd/projectctl release build \
  --version v0.1.0 \
  --output-directory dist && \
(cd dist && sha256sum -c SHA256SUMS)
```

Validate an existing annotated release tag and its changelog entry:

```console
go run ./cmd/projectctl release validate --version v0.1.0
```

Check the annotated tag, GitHub CLI, expected archives, and every checksum
before publication:

```bash
go run ./cmd/projectctl release check \
  --version v0.1.0 \
  --repository ebe542/go-mediaarchive \
  --asset-directory dist
```

The Release workflow publishes the checked directory with:

```bash
go run ./cmd/projectctl release publish \
  --version v0.1.0 \
  --repository ebe542/go-mediaarchive \
  --asset-directory dist
```

`release publish` requires an authenticated GitHub CLI and deliberately needs
an explicit repository. It does not discover publication state from a local
Git worktree.

Local release builds do not publish files. Publishing is triggered only by an
annotated `vMAJOR.MINOR.PATCH` tag as described in [Releases](releases.md).
