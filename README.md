# Go Media Archive

Go Media Archive is a production-oriented learning project for managing books,
documents, and videos through a versioned REST API. It is designed as a private,
multi-user archive for content that may be licensed and must not be exposed
publicly.

The source code is intended to be public. Managed media, metadata, credentials,
private keys, certificates, and database files are not.

## Current status

Milestone 23 is complete. The project currently provides:

- a Go 1.26 module;
- a versioned `GET /api/v1/health` endpoint;
- an automated HTTP handler test;
- an executable HTTP server with explicit timeouts and graceful shutdown;
- a typed HTTP client with response validation, cancellation, and timeouts;
- interactive end-user and administrator consoles with in-memory sessions;
- a CGO-free SQLite foundation with WAL, foreign keys, and embedded migrations;
- persistent user identities with global roles and a SQLite repository;
- a storage-independent application service for user administration;
- Argon2id password credentials and an atomic local administrator bootstrap;
- TLS 1.3 network transport with explicit CLI certificate trust;
- opaque server-side authentication sessions with login throttling;
- authenticated request identities and role-protected user read endpoints;
- administrator-only user creation, updates, safe activation management, and
  paginated directory access;
- irreversible administrator-only user deletion with confirmation,
  authentication-data cleanup, and last-administrator protection;
- minimal media identities with authors, content-integrity metadata, and
  path-safe original filenames;
- explicit per-user media permission bitmasks and a centralized authorization
  policy without implicit administrator content access;
- strict SQLite persistence for media identities, ordered authors, and compact
  per-user grants;
- user deletion that removes held grants while preserving identities that own
  media;
- storage-independent media application services for authorized metadata and
  per-user grant management;
- authenticated REST endpoints for media metadata and per-user grants without
  implicit administrator content access;
- typed client operations for every media metadata and grant endpoint;
- private server-managed filesystem storage with bounded authenticated uploads;
- server-derived media size and SHA-256 integrity metadata;
- coordinated deletion of managed files and their SQLite records;
- a typed client operation that streams multipart uploads;
- authorized inline content streaming with complete and single-range responses;
- safe content headers, masked availability errors, and no administrator bypass;
- a typed client operation that validates content headers before streaming into
  an `io.Writer`;
- append-only security audit events with administrator-only filtering and
  keyset pagination;
- a typed client operation that validates audit filters, event snapshots, and
  opaque continuation cursors;
- an authorization-aware media directory with bounded title-and-author search,
  media-type filtering, and immutable keyset pagination;
- a typed media-directory client with strict response and cursor validation;
- interactive end-user media discovery, pagination, and metadata inspection;
- one-time initial password enrollment and authenticated password changes;
- a cross-platform Go project tool for quality gates and release builds.

## Requirements

- Go 1.26.6 or newer within the Go 1.26 release line
- Git
- Git Bash on Windows for the documented commands
- VS Code with the official Go extension is recommended

## Run the server

For local loopback development, run plain HTTP with:

```bash
go run ./cmd/server \
  --addr 127.0.0.1:8080 \
  --database ./data/mediaarchive.db \
  --content-directory ./data/content
```

Check its health from another terminal:

```bash
curl --fail-with-body --silent --show-error \
  --header "Accept: application/json" \
  http://127.0.0.1:8080/api/v1/health
```

Expected response:

```json
{"status":"ok"}
```

Plain HTTP is rejected for wildcard, hostname, and non-loopback listener
addresses. For network access, provide a TLS certificate and matching private
key:

```bash
go run ./cmd/server \
  --addr 0.0.0.0:8443 \
  --database ./data/mediaarchive.db \
  --tls-certificate /path/to/server.crt \
  --tls-private-key /path/to/server.key
```

The server requires TLS 1.3 or newer. Both TLS files must be configured
together. Certificate and private-key files must remain outside version control.

Managed uploads are stored below `data/content` by default and are limited to
1 GiB. Configuration follows:

```text
--content-directory flag > MEDIAARCHIVE_CONTENT_DIRECTORY environment variable > data/content default
--maximum-upload-size flag > MEDIAARCHIVE_MAXIMUM_UPLOAD_SIZE environment variable > 1073741824 default
```

Password enrollment tokens remain valid for 24 hours by default. Override the
lifetime with a Go duration such as `12h`:

```bash
go run ./cmd/server \
  --password-enrollment-lifetime 12h
```

The enrollment lifetime follows the project configuration precedence:

```text
--password-enrollment-lifetime flag > MEDIAARCHIVE_PASSWORD_ENROLLMENT_LIFETIME environment variable > 24h default
```

## Run the CLI

With the server running, check its status from another terminal:

```bash
go run ./cmd/client --server http://127.0.0.1:8080 health
```

Expected output:

```text
Server status: ok
```

The server URL uses the following configuration precedence:

```text
--server flag > MEDIAARCHIVE_SERVER environment variable > built-in default
```

When an HTTPS server uses a private certificate authority, add that CA to the
CLI trust configuration:

```bash
go run ./cmd/client \
  --server https://archive.example.test:8443 \
  --ca-certificate /path/to/archive-ca.crt \
  health
```

The additional CA extends the system trust store. Certificate verification
cannot be disabled.

## OpenAPI specification

The complete versioned HTTP contract is available as
[`docs/openapi.yaml`](docs/openapi.yaml). It uses OpenAPI 3.1.1 and documents
authentication, roles, object-level media permissions, JSON schemas, multipart
uploads, byte-range content responses, pagination, and safe error responses.

Open the file with an OpenAPI-capable editor or render it with Swagger UI,
Redoc, or a comparable OpenAPI 3.1 tool. An optional command-line lint requires
Node.js and downloads the validator outside the Go module:

```bash
npx --yes @redocly/cli lint docs/openapi.yaml
```

## Bootstrap the first administrator

Create the first administrator directly in a local SQLite database before the
first API login:

```bash
go run ./cmd/admin bootstrap \
  --database ./data/mediaarchive.db \
  --username archive-admin \
  --display-name "Archive Administrator"
```

The command requests and confirms the password interactively without terminal
echo. Passwords contain between 15 and 1,024 Unicode characters. They are hashed
with Argon2id and are never accepted as command-line arguments or environment
variables.

Bootstrap succeeds only while the database contains no users. It atomically
creates the initial administrator and password credential. Subsequent user
administration requires authenticated and authorized API operations through the
administrator console.

## Verify a milestone

Run the standard checks:

```console
go run ./cmd/projectctl check
```

Run the additional race detector when the local toolchain supports it:

```console
go run ./cmd/projectctl check --race
```

Validate the GitHub Actions workflow and reproduce its project checks locally:

```console
go run ./cmd/projectctl quality-gate
```

Run the complete `verify` job locally with `act` and Docker:

```console
go run ./cmd/projectctl quality-gate --act
```

## Project direction

The first production scope will use SQLite for metadata and local managed file
storage. A later learning milestone will add PostgreSQL and run shared repository
contract tests against both database implementations.

The first client will be a command-line application. The server will not provide
a web interface. Network deployments will require TLS, with mutual TLS (mTLS)
planned as an advanced security milestone in addition to user authentication and
authorization.

See [Project goals](docs/project-goals.md), the
[milestone overview](docs/milestones/README.md), and the
[architecture overview](docs/architecture.md) for details. All program,
interactive-console, verification, and release commands are collected in the
[Command reference](docs/commands.md). Product versioning and binary publication
are described in [Releases](docs/releases.md). The audit threat model,
data exclusions, query contract, and operational limits are documented in the
[Security audit guide](docs/audit.md).
The machine-readable REST contract is defined by the
[OpenAPI specification](docs/openapi.yaml).
Notable product changes are recorded in the [Changelog](CHANGELOG.md).

## License

This project uses the MIT License.
