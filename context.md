# Packy — Project Context

## Task Breakdown

1. **Registry REST API** — build the FastAPI server for publishing and reading packages
2. **CLI Client** — build the `pkg` CLI that runs build scripts and interfaces with the registry API

Currently focused on: **Registry REST API**

## Design Decisions

- **No P2P layer** — central server model with direct HTTP downloads
- **Per-platform uploads** — publishing happens per platform, not batched per version. A package not existing for a given platform is acceptable; the client just returns an error
- **Client detects its own platform** — using Python's `platform` module at runtime, no manual specification
- **Publisher chooses which platforms to support** — they write their build script to target the platforms they care about. Common platforms: `linux-x86_64`, `linux-arm64`, `darwin-x86_64`, `darwin-arm64`, `windows-x86_64`
- **Platform naming** — `{os}-{arch}` format, convention-based (not formally standardized but universally used)
- **Binary upload mechanism** — can't send binaries as JSON; need multipart/form-data or similar for file uploads
- **Versioning** — system must support multiple versions of a package. DB schema TBD

## Stack

- FastAPI / Python
- Postgres
- Cloudflare R2
