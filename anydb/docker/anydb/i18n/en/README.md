# AnyDB Container Image Build and Public Release

Provides multi-architecture container image definitions, base service configurations, and automated build-and-push tooling for AnyDB.

The image is built on a minimal dynamic runtime base, shrinking its footprint while retaining the ability to dynamically load external extension modules. It integrates with distributed key-value storage clusters out of the box and serves compatible protocol endpoints.

## Directory Layout

- `.dockerignore`: Build context whitelist; only cross-compiled artifacts and the default configuration directory are permitted in.
- `Dockerfile`: Lightweight runtime image definition for cross-architecture artifact packaging
- `Dockerfile.source`: Standalone multi-stage source build definition for environments without a cross-compiler
- `dist.js`: A Bun-based script for cross-architecture compilation, public registry push, and description-page sync.
- `conf/anydb.nt`: Default server-side configuration template baked into the image.

## Quick-Start Container Cluster

The day-to-day experience, demo orchestration, and one-click local development environment with an admin console have been split into a separate sub-repository. Clone that deployment repository directly to get started:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Start the lightweight demo cluster (auto-mounts ./data/pd and ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Or use the one-click dev/debug script to launch the full local environment with the built-in console
cd dev && ./up.js
```

If GitHub is inaccessible, clone from AtomGit instead: `https://atomgit.com/anydb/docker.git`. For further directory and option details, see [Container Deployment Repository](https://github.com/anydb-run/docker).

## Image Selection and Build Strategy

- The runtime base uses the unprivileged variant of [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), retaining only the minimal runtime shared libraries and certificates. Shells and package managers are stripped out, while the ability to dynamically load external extensions is preserved.
- At compile time, full LTO, single compilation unit, direct abort unwind strategy, and symbol stripping are enabled; dual-architecture executables are produced via cross-compilation on the host and packaged directly into the base image
- On the processor instruction baseline, desktop and server platforms require AVX2 and AES instruction set support, while embedded and high-density server platforms require extended cryptography and vector instruction set support

## Building and Publishing to Public

### Environment Requirements

- The Bun runtime required to run the release script
- Toolchain configured with a specified nightly Rust compiler version and std source components
- Zig and wrapper builder for cross-architecture compilation
- Container engine environment with pre-authenticated login to the target public image registry

### One-Click Release Pipeline

After entering the image packaging directory, you can run a preview, a formal public push, a description-page-only update, or a local single-architecture verification as needed:

```bash
cd anydb/docker/anydb

# Preview the detected context, registry name, version, and pending command sequence
./dist.js --dry-run

# Cross-compile dual-architecture artifacts, build a multi-arch manifest image, push to the public registry, and sync the English description page
./dist.js

# Sync the repository's English description page to Docker Hub only; no image build or push is triggered
./dist.js --readme-only

# Build a current-architecture image locally for verification only, without pushing to public
./dist.js --no-push --platforms linux/arm64
```

Common script options:

- `--image`: Override the target image registry name; when omitted, reads the environment variable or the default registry of the logged-in account
- `--tag`: Append a specified release image tag; by default publishes the version tag, version-plus-commit-sha tag, and the default latest tag simultaneously
- `--platforms`: Override the target build platform list; defaults to covering common PC and cloud VM processor architectures
- `--glibc`: Override the target C runtime minimum compatibility version suffix
- `--context`: Explicitly specify the container engine context name; when omitted, probes surviving nodes automatically in sequence
- `--builder`: Override the multi-architecture builder instance name
- `--skip-build`: Skip the compiler build step and directly repack existing release artifacts from the local target directory
- `--no-push`: Disable public push; for single-platform builds, loads the image into the local registry directly
- `--readme`: Explicitly specify the document path used to update the Docker Hub repository's description page (defaults to the deployment repository's root document; falls back to the built-in English-only source document when the size limit is exceeded)
- `--readme-only`: Sync and update the Docker Hub repository's description page only; skip compilation and image push
- `--no-readme`: Skip syncing the Docker Hub repository's description page after pushing the image
- `--dry-run`: Print only the parsed results and command plan without triggering actual compilation or image push

### Standalone Multi-Stage Source Build

In CI environments without pre-installed cross-compilers, run the standard multi-stage descriptor file from the main code workspace root to complete packaging and push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
