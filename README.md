# Docker Container Security — Hands-On Lab Walkthrough

A personal walkthrough of a five-scenario Docker security self-study guide, documenting what I built, what I observed, and what each security improvement actually changed in practice.

---

## About This Project

This repository documents my hands-on completion of a structured Docker security lab. The guide walks through five progressively more secure versions of the same minimal Node.js application. Each scenario isolates one real security problem, shows you the problem directly in the terminal, then fixes it.

I took screenshots at every meaningful step so the evidence is visible rather than theoretical.

---

## Repository Structure

```
docker-labs/
├── app.js
├── package.json
├── .env                    (simulated secrets file — never committed to real repos)
├── .dockerignore
├── Dockerfile              (Scenario 1 — insecure default)
├── Dockerfile.nonroot      (Scenario 2 — non-root user)
├── Dockerfile.multistage   (Scenario 4 — multi-stage build)
└── screenshots/
    ├── Senario 1-first build.png
    ├── Scenario 1 second build .png
    ├── Scenario 1-thrid build.png
    ├── Scenario 1-root.png
    ├── Scenario 1-Root Access-curl.png
    ├── Scenario 1-Secret Leak.png
    ├── Scenario 2-User verification.png
    ├── Scenario 2-Permission Boundaries.png
    ├── Scenario 3-file execcution.png
    ├── Scenario 3-absense confirmation.png
    ├── Scenario 3-checkpoint 2-test.pem.png
    ├── Scenario 4-docker images.png
    ├── Scenario 4-Reuced Attack surface.png
    ├── Scenario 5- Read only filesystem.png
    ├── Scenario5-docker inspect.png
    └── Scenario 5-dropped capabilities.png
```

---

## The Sample Application

The app is intentionally minimal — a Node.js HTTP server that reports the user ID of the process running inside the container. That single detail (`uid: 0` vs `uid: 999`) makes the security difference between root and non-root immediately visible without any abstraction.

```js
const uid = process.getuid();
const username = uid === 0 ? 'root -- DANGER' : `non-root (uid: ${uid})`;
```

---

## Scenario 1 — The Insecure Default

**What I learned:** What a basic Dockerfile looks like, why root access is dangerous, and how Docker layer caching works with measurable timing differences.

### First Build (Cold Cache)

The first build downloads the base image and executes every layer from scratch. On my machine this took noticeably longer — every `RUN`, `COPY`, and install step ran sequentially with no cache available.

![First build — no cache](screenshots/Senario%201-first%20build.png)

### Second Build (Full Cache Hit)

Without changing any file, rebuilding the same image is almost instant. Every layer shows `CACHED`. Docker reused everything. This confirmed that layer caching is real and measurable, not just theoretical.

![Second build — all layers cached](screenshots/Scenario%201%20second%20build%20.png)

### Third Build (Cache Invalidation After Code Change)

I added a single comment line to `app.js` and rebuilt. The `COPY . .` layer was invalidated, and every layer above it — including `RUN npm install` — re-executed even though no dependency had changed. This demonstrated exactly why the order of `COPY` instructions matters.

![Third build — cache busted by code change](screenshots/Scenario%201-thrid%20build.png)

### Running as Root

```bash
docker run -p 3000:3000 insecure-app
curl http://localhost:3000
```

The output showed `User ID : 0` and `Running as : root -- DANGER`. The process running my application had unrestricted access to everything inside that container.

![Container running as root](screenshots/Scenario%201-root.png)

![curl output confirming root access](screenshots/Scenario%201-Root%20Access-curl.png)

### Secret Leak Confirmed

```bash
docker exec -it $(docker ps -q) sh
cat /app/.env
```

`COPY . .` had copied the `.env` file — containing a database password, API key, and Stripe secret — directly into the image. Anyone who can pull that image from a registry can read those credentials without the container even needing to run.

![.env file readable inside the container](screenshots/Scenario%201-Secret%20Leak.png)

**Problems identified:**
- Application runs as root (uid 0)
- `.env` credentials baked into the image
- `COPY . .` before `npm install` breaks layer caching on every code change

---

## Scenario 2 — Running as a Non-Root User

**What I changed:** Added a dedicated system user (`appuser`) and switched to it before the application starts.

```dockerfile
RUN groupadd -r appuser && useradd -r -g appuser appuser
COPY . .
RUN npm install
RUN chown -R appuser:appuser /app
USER appuser
```

### User Verification

```bash
curl http://localhost:3000
```

The output now showed `User ID : 999` and `Running as : non-root (uid: 999)`. Same application, meaningfully different security posture.

![Non-root user confirmed via curl](screenshots/Scenario%202-User%20verification.png)

### Permission Boundaries in Practice

I opened a shell inside the running container and tried three things as `appuser`:

- `echo "test" > /etc/passwd` → **Permission denied**
- `apt-get install curl` → **Permission denied (lock file)**
- `touch /bin/backdoor` → **Permission denied**

An attacker exploiting the application now inherits `appuser`'s restrictions — not root's unlimited access. This is blast radius reduction in practice.

![appuser denied write access to protected paths](screenshots/Scenario%202-Permission%20Boundaries.png)

> **Note:** Switching users does not remove the `.env` file. `appuser` can still read files it has permission to access. The secrets problem needed a separate fix.

---

## Scenario 3 — Protecting Secrets with .dockerignore

**What I changed:** Created a `.dockerignore` file that excludes secrets, git history, and unnecessary files from the build context before `COPY` ever runs.

```
.env
.env.*
*.pem
*.key
*.cert
.git
node_modules
Dockerfile*
```

### File Inspection After Build

```bash
docker run --rm secure-copy-app find /app -type f
```

Only the files the application needs were present:

```
/app/app.js
/app/package.json
/app/package-lock.json
```

![Only required files present — .env absent](screenshots/Scenario%203-file%20execcution.png)

### Confirming the Secret Cannot Be Read

```bash
docker run --rm secure-copy-app cat /app/.env
# cat: /app/.env: No such file or directory
```

![.env confirmed absent from image](screenshots/Scenario%203-absense%20confirmation.png)

### Testing .dockerignore Pattern Matching

I created a `test.pem` file in the project directory and rebuilt. The `.pem` pattern in `.dockerignore` excluded it automatically — it never appeared in the image.

![test.pem excluded from image](screenshots/Scenario%203-checkpoint%202-test.pem.png)

> **Key insight:** `.dockerignore` runs before any `COPY` instruction. Files excluded this way are never sent to the Docker daemon and cannot appear in any layer — not even temporarily.

---

## Scenario 4 — Multi-Stage Builds

**What I changed:** Split the Dockerfile into two stages. A `builder` stage installs dependencies using the full Node.js image. A `runtime` stage starts clean from `node:20-slim` and only receives the files the application needs to run.

```dockerfile
FROM node:20 AS builder
WORKDIR /build
COPY package.json ./
RUN npm install
COPY app.js .

FROM node:20-slim
WORKDIR /app
RUN groupadd -r appuser && useradd -r -g appuser appuser
COPY --from=builder /build/app.js ./app.js
COPY --from=builder /build/node_modules ./node_modules
RUN chown -R appuser:appuser /app
USER appuser
EXPOSE 3000
CMD ["node", "app.js"]
```

### Image Size Comparison

```bash
docker images insecure-app nonroot-app multistage-app
```

| Image | Size |
|---|---|
| insecure-app | ~1.10 GB |
| nonroot-app | ~1.10 GB |
| multistage-app | ~240 MB |

Adding a non-root user changes *who* runs the application — not *what is inside it*. The multi-stage build cut the image by roughly 78% by permanently discarding the builder stage.

![Image size comparison across all three builds](screenshots/Scenario%204-docker%20images.png)

### Reduced Attack Surface

Inside the multi-stage container, none of the following existed:

```bash
curl --version   # not found
git --version    # not found
apt-get install  # not found
```

An attacker with code execution inside this container cannot download tools, compile anything, or interact with external systems using these standard utilities.

![Build tools absent from runtime image](screenshots/Scenario%204-Reuced%20Attack%20surface.png)

> The reduction from 1.1 GB to 240 MB is not just a storage saving. It represents hundreds of removed programs and libraries that could have been used as attack tools.

---

## Scenario 5 — Runtime Hardening

**What I changed:** Applied kernel-level constraints to the running container using Docker runtime flags. The Dockerfile was unchanged.

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  --memory="128m" \
  --cpus="0.5" \
  --cap-drop=ALL \
  --security-opt no-new-privileges:true \
  -p 3000:3000 \
  multistage-app
```

### Read-Only Filesystem

With `--read-only`, any attempt to write a file inside the container is rejected at the kernel level:

```bash
docker exec -it $(docker ps -q) sh -c "echo test > /app/hacked.txt"
# sh: /app/hacked.txt: Read-only file system
```

An attacker cannot persist any file, install any tool, or modify any binary.

![Read-only filesystem rejecting write attempt](screenshots/Scenario%205-%20Read%20only%20filesystem.png)

### Memory and CPU Limits Verified

```bash
docker inspect $(docker ps -q) | grep -E '"Memory"|"NanoCpus"'
```

```
"Memory": 134217728,   # exactly 128 MB
"NanoCpus": 500000000  # exactly 0.5 CPU cores
```

These limits are enforced by the Linux kernel's cgroup subsystem — not by the application. A compromised container cannot exhaust host memory or CPU.

![docker inspect confirming resource limits](screenshots/Scenario5-docker%20inspect.png)

### Capabilities Dropped

With `--cap-drop=ALL`, operations requiring elevated kernel privileges fail immediately. The application itself needed none of the default capabilities to serve HTTP traffic.

![All capabilities dropped — application still responds](screenshots/Scenario%205-dropped%20capabilities.png)

---

## The Full Progression

| Scenario | Change Made | Image Size | Runs as Root | Secrets in Image | Build Tools Present | Runtime Constraints |
|---|---|---|---|---|---|---|
| 1 — Insecure Default | None | ~1.10 GB | ✅ Yes | ✅ Yes | ✅ Yes | None |
| 2 — Non-Root User | `USER appuser` | ~1.10 GB | ❌ No | ✅ Yes | ✅ Yes | None |
| 3 — .dockerignore | Exclude secrets at build time | ~1.10 GB | ❌ No | ❌ No | ✅ Yes | None |
| 4 — Multi-Stage Build | Separate build/runtime stages | ~240 MB | ❌ No | ❌ No | ❌ No | None |
| 5 — Runtime Hardening | Kernel-level flags at run time | ~240 MB | ❌ No | ❌ No | ❌ No | Read-only FS, capped resources, no capabilities |

---

## Security Checklist

Before pushing any image to a registry:

- [ ] `docker run --rm your-image whoami` does not return `root`
- [ ] `docker run --rm your-image find /app -type f` does not list `.env` or key files
- [ ] `docker history your-image` shows no sensitive `ENV` values in layer history
- [ ] Multi-stage build in use — confirmed by meaningful size reduction in `docker images`
- [ ] Base image uses a `-slim`, `-alpine`, or distroless variant
- [ ] `--read-only` flag is present in the run command or Compose definition
- [ ] `--memory` and `--cpus` flags are configured
- [ ] `--cap-drop=ALL` present; `--cap-add` used only for explicitly justified needs
- [ ] `--security-opt no-new-privileges:true` is present

---

## Key Takeaways

**The Dockerfile controls what is inside the image. Runtime flags control what the container is permitted to do.** These are two separate and complementary layers of defence — neither is sufficient alone.

The most surprising thing I observed was how `COPY . .` silently bundled credentials into the image with no warning. Without `.dockerignore`, secrets enter images constantly in real projects and the developer often has no idea. The fix is a single text file added to the project root.

The second most surprising observation was the image size difference. Switching from a single-stage to a multi-stage build reduced the image from 1.1 GB to 240 MB with no change to what the application does. Every megabyte removed is attack surface that no longer exists.

---

## Further Reading

- [Docker Security Best Practices](https://docs.docker.com/develop/security-best-practices/)
- [Distroless Images by Google](https://github.com/GoogleContainerTools/distroless) — images with no shell at all
- [Trivy — Open Source Vulnerability Scanner](https://github.com/aquasecurity/trivy)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [Linux Capabilities Manual Page](https://man7.org/linux/man-pages/man7/capabilities.7.html)