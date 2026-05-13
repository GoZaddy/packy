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

# Follow up project 1
# Managed Deployment System — Project Spec

## Overview

A personal learning project implementing a minimal managed deployment system. You define a job (a binary + how to run it), submit it to a control plane, and the system places it on a worker machine, runs it, and keeps it alive.

---

## Concepts

**Job** — the unit of work. Describes what to run and how.

**Instance** — a single running copy of a job. A job can request multiple instances.

**Worker (Node)** — a machine that runs instances. Runs an agent process at all times.

**Control Plane (Scheduler)** — the brain. Tracks all jobs, all workers, and decides where each instance goes.

**Agent** — a process running on each worker. Receives instructions from the control plane, starts/stops processes locally, and reports health back.

---

## Components

### 1. Control Plane

The central server. Owns all state.

**Responsibilities:**
- Accept job submissions from the CLI
- Track all registered workers and their available capacity
- Schedule job instances onto workers (decide which worker runs what)
- Track the state of every instance (pending, running, crashed, stopped)
- Receive heartbeats from agents
- Restart instances that have crashed or gone silent
- Serve status queries from the CLI

**Scheduling logic (minimal):**
- Round-robin or least-loaded worker
- No bin packing, no resource awareness

**State it tracks:**
```
Jobs:      id, name, binary, replicas, status
Workers:   id, address, last_heartbeat, capacity
Instances: id, job_id, worker_id, status, started_at
```

**API:**
```
POST /jobs                    → submit a job
GET  /jobs                    → list all jobs
GET  /jobs/{id}               → job status + instance list
DELETE /jobs/{id}             → stop a job and all its instances

GET  /workers                 → list registered workers

POST /workers/register        → agent registers itself on startup
POST /workers/{id}/heartbeat  → agent reports instance health
```

---

### 2. Agent

A long-running process on each worker machine. Takes orders from the control plane and manages local processes.

**Responsibilities:**
- Register itself with the control plane on startup
- Poll the control plane for instructions (or receive push via long-poll)
- Start instances: download binary, spawn process
- Monitor local processes (is it still running?)
- Restart crashed processes
- Send periodic heartbeats to the control plane with instance statuses
- Stop instances on instruction

**Process management:**
- Spawns each instance as a child process
- Watches the PID — if it dies, marks it crashed and attempts restart
- Captures stdout/stderr to a local log file per instance

**Heartbeat payload:**
```json
{
  "worker_id": "worker-1",
  "instances": [
    { "instance_id": "abc123", "status": "running", "pid": 4821 },
    { "instance_id": "def456", "status": "crashed" }
  ]
}
```

---

### 3. CLI Client

The interface for the operator (you).

**Commands:**

`deploy submit <job.json>`
- POST the job definition to the control plane
- Print the assigned job ID

`deploy status <job-id>`
- Show job details: how many instances requested, how many running, which workers they're on

`deploy list`
- List all jobs and their current status

`deploy stop <job-id>`
- Tell the control plane to stop all instances of a job

`deploy logs <instance-id>`
- Fetch logs for a specific instance from the worker running it

---

### 4. Job Definition File

A JSON file the user writes describing their job.

```json
{
  "name": "myservice",
  "binary": "http://registry/packages/myservice/1.0.0/linux-x86_64",
  "replicas": 2,
  "env": {
    "PORT": "8080",
    "ENV": "production"
  },
  "restart": "always"
}
```

**Fields:**
- `name` — human-readable identifier
- `binary` — URL to download the binary from (pairs naturally with the binary distribution system)
- `replicas` — how many instances to run
- `env` — environment variables to pass to the process
- `restart` — restart policy: `always` (always restart on crash) or `never`

---

## Full Flow

```
[user writes job.json]
        ↓
  deploy submit job.json
        ↓
  control plane receives job
        ↓
  scheduler picks a worker for each replica
        ↓
  agent on each worker receives instruction
        ↓
  agent downloads binary, spawns process
        ↓
  agent monitors process, sends heartbeats
        ↓
  control plane updates instance state

  ──────────────────────────────────────

  if process crashes:
        ↓
  agent detects dead PID
        ↓
  agent restarts process (if restart: always)
        ↓
  agent reports recovery in next heartbeat

  ──────────────────────────────────────

  deploy stop myjob
        ↓
  control plane marks job stopped
        ↓
  agents kill local processes
```

---

## What's Explicitly Out of Scope

- Rolling updates / blue-green deploys
- Autoscaling
- Load balancing / traffic routing
- Resource limits (CPU, memory)
- Multi-region / rack awareness
- Service discovery
- Auth between components
- Persistent storage for jobs (in-memory is fine)

---

## How This Pairs With the Binary Distribution System

The `binary` field in `job.json` is just a URL. If you've built the binary distribution system, you point it at your registry. The agent downloads and runs whatever is at that URL. The two systems are independent but compose naturally.

---

## Directory Structure

```
deployd/
  control-plane/    ← scheduler + state + API server
  agent/            ← worker-side process manager
  cli/              ← deploy CLI
  README.md
```



# Follow up project 2
# Container System — Project Spec

## Overview

A personal learning project implementing a minimal Docker clone. You can build images from a Containerfile, store them in a local image store, push/pull them to/from a central registry, and run containers with real Linux isolation via namespaces, cgroups, and overlayfs.

---

## How It Interacts With the Binary Distribution System

The container image registry mirrors the architecture of the binary distribution registry — both use Postgres for metadata and Cloudflare R2 for blob storage. The patterns are identical:

| Binary Distribution System | Container System |
|---|---|
| Tarball (.tar.gz) | Layer blob |
| manifest.json | Image manifest |
| Postgres package metadata | Postgres image/layer metadata |
| R2 tarball storage | R2 layer blob storage |

You can reuse the same Postgres instance and R2 bucket across both systems (using key prefixes to separate them), since the storage pattern is the same.

The binary distribution system also plugs in as a source for `COPY` instructions in a Containerfile — letting you pull a published binary directly into an image layer during build without maintaining a separate copy:

```dockerfile
FROM alpine
COPY ./bin/myservice /bin/myservice
CMD /bin/myservice
```

Where `./bin/myservice` was downloaded from the binary distribution registry before the build.

---

## How It Interacts With the Deployment System

The container system is a drop-in upgrade for the deployment system's runtime layer. Once built, the deployment system's agent swaps its raw process-spawning step for a `container run` call:

```
Before: agent downloads binary → spawns process
After:  agent pulls image → runs container
```

The job definition gains an `image` field:

```json
{
  "name": "myservice",
  "image": "myregistry/myapp:1.0",
  "replicas": 2,
  "env": { "PORT": "8080" },
  "restart": "always"
}
```

Everything above the runtime — scheduling, heartbeats, health tracking, the CLI — stays identical. The deployment system becomes a true container orchestrator, which is exactly what Kubernetes is.

---

## Full Stack Picture

```
deploy submit myservice:1.0          ← deployment system CLI
        ↓
control plane schedules instances
        ↓
agent runs: container run myapp:1.0  ← container system runtime
        ↓
container pulls image from registry  ← container system registry
        ↓
image layers built from binary       ← binary distribution system
published via bindist registry
```

---

## Concepts

**Rootfs** — a directory containing a complete Linux filesystem (`/bin`, `/lib`, `/etc`, etc.). This is what a container sees as its `/`.

**Layer** — a filesystem diff (files added, modified, or deleted) relative to the layer below. Images are composed of stacked layers.

**Image** — an ordered stack of layers plus a manifest describing metadata (default command, env vars). Identified by name and tag (e.g. `myapp:1.0`).

**Container** — a running process with namespace, cgroup, and overlayfs isolation applied, rooted in an image's merged filesystem.

**Containerfile** — your Dockerfile equivalent. A text file describing how to build an image instruction by instruction.

---

## Infrastructure

- **Registry server** — one DigitalOcean droplet (can share with binary distribution registry)
- **Postgres** — same instance as binary distribution system, separate tables
- **Cloudflare R2** — same bucket, prefix `layers/` to separate from package tarballs
- **Runtime** — runs on any Linux machine (DigitalOcean droplet)

---

## Components

### 1. Builder

Reads a Containerfile and produces a local image by executing each instruction in a temporary container and capturing the filesystem diff as a layer.

**Supported Containerfile instructions:**
```
FROM <image>           # base image to start from
RUN <command>          # run a shell command, capture diff as new layer
COPY <src> <dst>       # copy files from host into image, capture as new layer
CMD <command>          # default command when container starts
ENV <key>=<value>      # set environment variable
```

**Build process per instruction:**
1. Mount current layer stack via overlayfs into a temp directory
2. Spin up a temporary container in that filesystem
3. Execute the instruction
4. Capture the filesystem diff (new/changed/deleted files) as a new layer
5. Store the layer, add to image manifest
6. Tear down the temp container

**Output:** a named, tagged image in the local image store.

**CLI:**
```
container build -t myapp:1.0 .    # build from Containerfile in current dir
```

**Base image:**
For `FROM`, use Alpine Linux's rootfs (~3MB tarball, downloadable from alpinelinux.org). You don't need to implement pulling from Docker Hub — just ship a local Alpine rootfs as the supported base.

---

### 2. Local Image Store

On-disk storage for images and layers on the local machine.

**Layout:**
```
~/.container/
  layers/
    {layer_id}/
      diff/           ← filesystem diff for this layer
      meta.json       ← layer id, size, created_at, sha256
  images/
    {name}/
      {tag}/
        manifest.json ← ordered layer ids + image metadata
```

**`manifest.json` schema:**
```json
{
  "name": "myapp",
  "tag": "1.0",
  "layers": ["layer-id-1", "layer-id-2", "layer-id-3"],
  "cmd": "/bin/myservice",
  "env": { "PORT": "8080" }
}
```

**CLI:**
```
container images            # list local images
container rmi myapp:1.0     # remove a local image
```

---

### 3. Registry

Central server for storing and distributing images across machines.

**Storage:**
- Layer blobs → Cloudflare R2 (key prefix: `layers/`)
- Image manifests + layer metadata → Postgres

**Postgres schema:**
```
images:  id, name, tag, manifest_json, created_at
layers:  id, layer_id, r2_key, size, sha256, created_at
```

**API:**
```
GET  /images                          → list all images
GET  /images/{name}/tags              → list tags for an image
GET  /images/{name}/{tag}/manifest    → download manifest
POST /images/{name}/{tag}/manifest    → upload manifest
GET  /layers/{layer_id}               → download layer blob
POST /layers/{layer_id}               → upload layer blob
HEAD /layers/{layer_id}               → check if layer exists (for dedup)
```

**Layer deduplication:**
Before uploading a layer, the client checks `HEAD /layers/{id}`. If it already exists on the registry, skip the upload. This means shared base layers (e.g. Alpine) are only stored once regardless of how many images use them.

---

### 4. Runtime

Actually runs a container from a local image. Applies Linux isolation primitives and spawns the process.

**Run flow:**
1. Resolve image from local store (auto-pull from registry if not present)
2. Mount all image layers in order via overlayfs into a merged read-only view
3. Create a writable upper layer on top (container writes go here; image layers stay untouched)
4. Fork a new process
5. Apply namespaces to the process:
   - `pid` — gets its own PID namespace (sees itself as PID 1)
   - `mnt` — gets its own mount namespace (sees overlayfs as `/`)
   - `net` — gets its own network namespace
   - `uts` — gets its own hostname
6. Apply cgroups — set CPU and memory limits
7. chroot into the merged overlayfs directory
8. Exec the container's command (from manifest CMD, or overridden by CLI)
9. On exit, tear down overlayfs and clean up cgroup

**State tracked per running container:**
```json
{
  "id": "abc123",
  "image": "myapp:1.0",
  "pid": 4821,
  "status": "running",
  "started_at": "2026-01-01T00:00:00Z",
  "overlay_dir": "/tmp/container-abc123"
}
```

---

### 5. CLI Client

Single entrypoint for all operations.

```
container build -t <name:tag> <path>   # build image from Containerfile
container images                        # list local images
container rmi <name:tag>               # remove local image
container push <name:tag>              # push image to registry
container pull <name:tag>              # pull image from registry
container run <name:tag> [cmd]         # run a container
container run -m 256m --cpus 0.5 ...  # run with resource limits
container ps                           # list running containers
container stop <id>                    # stop a container
container logs <id>                    # view container stdout/stderr
```

---

## Full Flow

```
[Containerfile in project root]
        ↓
container build -t myapp:1.0 .
        ↓
builder executes each instruction in temp containers
each instruction → filesystem diff → stored as a layer
        ↓
layers + manifest stored in local image store

────────────────────────────────────────────────

container push myapp:1.0
        ↓
CLI checks which layers registry already has (HEAD)
        ↓
uploads missing layer blobs to R2
        ↓
uploads manifest to registry (Postgres)

────────────────────────────────────────────────

container pull myapp:1.0   (on another machine)
        ↓
downloads manifest from registry
        ↓
downloads missing layers from R2
        ↓
stores in local image store

────────────────────────────────────────────────

container run myapp:1.0
        ↓
runtime mounts layers via overlayfs
        ↓
forks process, applies namespaces + cgroups
        ↓
chroots into merged filesystem
        ↓
execs container command
        ↓
stdout/stderr captured to log file
```

---

## What's Explicitly Out of Scope

- Container networking (bridge networks, port mapping between containers)
- Volumes (mounting host directories into containers)
- Multi-stage builds
- Image signing
- Full OCI image spec compatibility
- Windows/macOS support (Linux only)
- Pulling from Docker Hub

---

## Important Notes

**Linux only.** Namespaces, cgroups, and overlayfs are Linux kernel features. This project must run on a Linux machine — a DigitalOcean droplet works perfectly.

**Needs root.** Namespace and cgroup operations require root privileges. Run as root on your dev droplet.

**Base rootfs.** Download Alpine Linux's rootfs tarball as your `FROM alpine` base. It's ~3MB and gives you a real minimal Linux filesystem to build on.

---

## Directory Structure

```
containerd/
  builder/      ← Containerfile parser + layer builder
  runtime/      ← namespace + cgroup + overlayfs + process management
  store/        ← local image and layer storage
  registry/     ← registry server (FastAPI + Postgres + R2)
  cli/          ← container CLI
  README.md
```