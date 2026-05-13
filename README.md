# Binary Distribution System — Project Spec

## Overview

A personal learning project implementing a minimal binary distribution system. The system lets you build, package, publish, and install platform-specific binaries via a CLI tool and a central registry server.

---

## Components

### 1. Registry Server

A simple HTTP server. Stores and serves packages.

**Responsibilities:**
- Accept package uploads (binary + manifest)
- Store packages on disk, organized by name/version/platform
- List available packages and versions
- Serve a specific package tarball for download

**API:**
```
GET  /packages                               → list all packages
GET  /packages/{name}                        → list versions of a package
GET  /packages/{name}/{version}/{platform}   → download tarball
POST /packages/{name}/{version}              → upload a package (with manifest in body)
```

**Storage layout on disk:**
```
packages/
  {name}/
    {version}/
      {platform}.tar.gz
      {platform}.sha256
```

---

### 2. CLI Client

The tool the user runs. Wraps the build pipeline, publish, and install workflows into single commands.

**Commands:**

`pkg publish`
1. Read `pkg.json` from the current directory
2. Run the `build` script defined in `pkg.json`
3. Collect binaries from the `output` directory defined in `pkg.json`
4. For each binary, compute its SHA256
5. Wrap each binary + manifest into a `.tar.gz`
6. Upload each tarball to the registry

`pkg install <name>[@version]`
1. Query the registry for the package
2. Detect the current platform
3. Download the correct tarball
4. Verify SHA256 matches the manifest
5. Unpack to install directory (e.g. `~/.local/bin`)

`pkg list`
- Query the registry and print all available packages and versions

---

### 3. Package Format

A package is a `.tar.gz` containing:

```
mytool-1.2.3-linux-x86_64.tar.gz
  ├── bin/mytool          ← the compiled binary
  └── manifest.json       ← metadata
```

**`manifest.json` schema:**
```json
{
  "name": "mytool",
  "version": "1.2.3",
  "platform": "linux-x86_64",
  "sha256": "abc123..."
}
```

Platform format: `{os}-{arch}` (e.g. `linux-x86_64`, `darwin-arm64`, `windows-x86_64`)

---

### 4. Build Pipeline

A user-defined shell script invoked by `pkg publish`. The CLI doesn't care what's inside it — only that binaries appear in the `output` directory afterward.

**`pkg.json` (project config file, lives in project root):**
```json
{
  "name": "mytool",
  "version": "1.2.3",
  "build": "sh build.sh",
  "output": "dist/"
}
```

**Example `build.sh`:**
```sh
#!/bin/sh
mkdir -p dist/

# Build for current platform
go build -o dist/mytool-linux-x86_64 .

# Or cross-compile for multiple platforms
GOOS=darwin GOARCH=arm64 go build -o dist/mytool-darwin-arm64 .
GOOS=windows GOARCH=amd64 go build -o dist/mytool-windows-x86_64 .
```

The user writes their own `build.sh`. The CLI just runs whatever `build` says in `pkg.json`.

**Expected `dist/` layout after build:**
```
dist/
  mytool-linux-x86_64
  mytool-darwin-arm64
  mytool-windows-x86_64
```

The CLI infers the platform tag from the filename suffix.

---

## Full Flow

```
[source code + pkg.json + build.sh]
         ↓
   pkg publish
         ↓
   runs build.sh  →  binaries appear in dist/
         ↓
   CLI computes SHA256 for each binary
         ↓
   CLI wraps each into a .tar.gz with manifest.json
         ↓
   CLI uploads each tarball to registry

   ─────────────────────────────────────

   pkg install mytool
         ↓
   CLI detects platform (e.g. linux-x86_64)
         ↓
   CLI fetches mytool tarball from registry
         ↓
   CLI verifies SHA256
         ↓
   CLI unpacks binary to ~/.local/bin/mytool
```

---

## What's Explicitly Out of Scope

- Dependency resolution
- Authentication / API tokens
- Multi-user support
- CI/CD integration
- Cross-compilation (user handles this in their own build.sh)
- Package signing

---

## Directory Structure (Implementation)

```
bindist/
  registry/         ← registry server code
  cli/              ← client CLI code
  packages/         ← registry storage (runtime, not committed)
  README.md
```


# Stack

FAST API/Python
Postgres
Cloudflare R2