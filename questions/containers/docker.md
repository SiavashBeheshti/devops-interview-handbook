# Docker

## DevOps Engineer

#### Q: What’s in a Docker image vs a Docker container?

**Answer:**
- Image: immutable template (layers + metadata) used to create containers.
- Container: a running (or stopped) instance of an image with a writable layer.
- Images are built; containers run processes.

**Follow-ups:**
- Why do layers matter for caching and security scanning?

#### Q: What’s the difference between `COPY` and `ADD` in a Dockerfile?

**Answer:**
- `COPY` copies files from build context.
- `ADD` can also extract local tar archives and fetch URLs (often discouraged for clarity and supply-chain reasons).

**Follow-ups:**
- Why is downloading in `RUN curl ...` often preferred over `ADD <url>` (with verification)?

#### Q: Explain common Dockerfile best practices.

**Answer:**
- Use multi-stage builds; keep runtime image small.
- Pin base images (and update regularly); avoid `latest`.
- Run as non-root when possible; set `USER`.
- Combine and order layers for cache efficiency; clean package caches.
- Use `.dockerignore` to keep build context minimal.

**Follow-ups:**
- How do you handle secrets during builds?

#### Q: How do you debug a container that exits immediately?

**Answer:**
- Inspect logs: `docker logs <container>`.
- Check exit code and config: `docker inspect <container>`.
- Run an interactive shell or override entrypoint: `docker run --entrypoint sh -it <image>`.
- Ensure the main process stays in foreground and handles signals properly.

**Follow-ups:**
- Why does PID 1 signal handling matter?

#### Q: What’s the difference between bind mounts and volumes?

**Answer:**
- Bind mount: maps a host path into the container (good for dev, tighter coupling).
- Volume: Docker-managed storage (portable, safer defaults, better for prod).

**Follow-ups:**
- How do file permissions behave with bind mounts?

#### Q: How do container networking modes work (bridge/host)?

**Answer:**
- Bridge (default): container gets its own network namespace; port publishing via NAT.
- Host: container shares host network namespace (no port mapping, less isolation).
- User-defined bridges provide better DNS/service discovery than default bridge.

**Follow-ups:**
- Why can host networking be risky in multi-tenant hosts?

## Senior DevOps Engineer

#### Q: How do you secure container images and runtimes?

**Answer:**
- Build: minimal base, pinned versions, SBOM, sign images, scan for CVEs, enforce policy (no root, no privileged).
- Runtime: drop capabilities, read-only FS, seccomp/apparmor, resource limits, network policy.
- Supply chain: verify provenance (SLSA-ish), protect registries, restrict who can push.

**Follow-ups:**
- What controls do you put in CI to prevent risky Dockerfiles?

#### Q: Explain overlay filesystems and their operational impact.

**Answer:**
- Images are layered; overlayfs merges read-only layers with a writable layer.
- Heavy write workloads on the container writable layer can be slow and hard to manage.
- Best practice: write to volumes for persistent/high-write paths.

**Follow-ups:**
- Why can “log to stdout” be better than “log to files in container FS”?

#### Q: What’s your approach to image versioning and rollbacks?

**Answer:**
- Use immutable tags (content-addressed digests) or semver tags mapped to digests.
- Promote images across environments instead of rebuilding per env.
- Keep rollback path fast (previous digest), and retain old images per retention policy.

**Follow-ups:**
- How do you prevent “tag mutation” incidents in production?


