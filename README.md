# Setting Up n8n Task Runners (with Python) on Unraid

> **Author:** [Mohammed Shaik](https://github.com/mzshaik)  
> **Updated:** July 2026  
> **n8n Version:** 1.111.0+ (external mode with Python runner)  
> **Unraid Version:** 6.12+

---

## Overview

n8n's [Code node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.code/) supports running **JavaScript** and **Python** code. By default, code runs inside the n8n process (internal mode), which is not recommended for production. **External mode** runs code in a separate sidecar container (`n8nio/runners`) for proper isolation.

This guide covers:

- [How n8n task runners work](#how-it-works)
- [Setting up the Python runner on Unraid (Community Apps)](#setup-via-community-apps)
- [Setting up the Python runner manually (Docker CLI)](#setup-manual-docker-cli)
- [Customizing the runner image (adding Python packages)](#adding-python-packages)
- [Troubleshooting](#troubleshooting)

---

## How It Works

```
┌─────────────────────────────────────────────────┐
│              n8n Container (main)                │
│  ┌───────────────────────────────────────────┐   │
│  │           Task Broker (port 5679)         │   │
│  │  ┌──────────┐  ┌──────────┐              │   │
│  │  │  Code    │  │  Code    │              │   │
│  │  │  Node #1 │  │  Node #2 │              │   │
│  │  └────┬─────┘  └────┬─────┘              │   │
│  └───────┼──────────────┼────────────────────┘   │
└──────────┼──────────────┼─────────────────────────┘
           │              │
    ┌──────┴──────────────┴──────┐
    │     WebSocket (auth)       │
    │  N8N_RUNNERS_AUTH_TOKEN    │
    └──────┬──────────────┬──────┘
           │              │
┌──────────┴──────────────┴────────────────────────┐
│            n8n-runner Container (sidecar)          │
│  ┌────────────────────────────────────────────┐   │
│  │       Task Runner Launcher                 │   │
│  │  ┌──────────────────┐  ┌────────────────┐  │   │
│  │  │  JS Runner       │  │  Python Runner │  │   │
│  │  │  (Node.js)       │  │  (Python 3.13) │  │   │
│  │  │  port 5681       │  │  port 5682     │  │   │
│  │  └──────────────────┘  └────────────────┘  │   │
│  └────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────┘
```

**Key Components:**

| Component | Description |
|-----------|-------------|
| **n8n (main container)** | Runs the task broker on port 5679, which coordinates work between the Code node and runners |
| **n8n-runner (sidecar)** | Contains the launcher + JS runner + Python runner. Connects to the broker via WebSocket |
| **Task Broker** | Built into n8n. Routes task requests from Code nodes to available runners |
| **Launcher** | Manages runner process lifecycle (auto-shutdown idle runners, restart on demand) |

---

## Prerequisites

- Unraid 6.12+ with Community Apps installed
- n8n already running (installed via CA)
- `n8nio/n8n` version **1.111.0 or newer** (Python runner requires this)
- Basic familiarity with Docker and Unraid terminal

---

## Setup via Community Apps

### Step 1: Install the n8n-runner Container

1. Go to **Apps** tab → search **"n8n-runner"** (or **"n8n task runner"**)
2. If no template exists, use the **Manual (Docker CLI)** method below
3. Configure the following parameters:

#### Container Settings

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Repository** | `n8nio/runners` | Use same tag as your n8n version |
| **Tag** | `latest` or match your n8n version | e.g. `1.124.0` |
| **Network** | `Bridge` | Must be able to reach n8n container |
| **Extra Parameters** | `--network=container:n8n` | **Critical**: Share n8n's network stack (see below) |

#### Environment Variables

| Variable | Value | Notes |
|----------|-------|-------|
| `N8N_RUNNERS_TASK_BROKER_URI` | `http://127.0.0.1:5679` | Uses `127.0.0.1` because runner shares n8n's network |
| `N8N_RUNNERS_AUTH_TOKEN` | `your-secret-token` | **Must match** the token set on the n8n container |
| `N8N_RUNNERS_LAUNCHER_LOG_LEVEL` | `info` | Set to `debug` for troubleshooting |
| `TZ` | `America/New_York` | Your timezone |

### Step 2: Configure n8n Container

Add these **Additional Environment Variables** to your existing n8n container:

| Variable | Value | Purpose |
|----------|-------|---------|
| `N8N_RUNNERS_ENABLED` | `true` | Enable task runners (deprecated in v2.0+, but harmless) |
| `N8N_RUNNERS_MODE` | `external` | Use external runner sidecar |
| `N8N_RUNNERS_AUTH_TOKEN` | `your-secret-token` | Shared secret — **must match** runner token |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | `0.0.0.0` | Accept connections from outside localhost |
| `N8N_NATIVE_PYTHON_RUNNER` | `true` | Enable the Python code runner |
| `N8N_PYTHON_ENABLED` | `true` | Alternative flag for Python support |

> ⚠️ **Security:** Use a strong random token for `N8N_RUNNERS_AUTH_TOKEN`. Generate one with `openssl rand -hex 32`.

### Step 3: Restart Both Containers

Apply changes by restarting both containers:

- Go to **Docker** → stop n8n → start n8n
- Go to **Docker** → stop n8n-runner → start n8n-runner

---

## Setup (Manual Docker CLI)

If you prefer to set up via terminal or there's no CA template:

### 1. Create the Runner Container

```bash
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=your-secret-token \
  -e N8N_RUNNERS_LAUNCHER_LOG_LEVEL=info \
  -e TZ=America/New_York \
  --restart=unless-stopped \
  n8nio/runners:latest
```

### 2. Add Labels for Unraid Management

```bash
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=your-secret-token \
  -e N8N_RUNNERS_LAUNCHER_LOG_LEVEL=info \
  -e TZ=America/New_York \
  --restart=unless-stopped \
  -l net.unraid.docker.managed=dockerman \
  -l net.unraid.docker.icon="https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-logo.png" \
  n8nio/runners:latest
```

---

## Network Topology: The Critical Detail

The runner container must reach the task broker (n8n) on port 5679. There are **two approaches**:

### ✅ Approach 1: Share n8n's network stack (Recommended)

```
--network=container:n8n
```

- Runner uses n8n's network namespace (same IP, same localhost)
- `N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679` just works
- No port mapping needed
- **Simplest for Unraid**

### ✅ Approach 2: Custom bridge network (Multi-host setups)

```bash
docker network create n8n-net
docker network connect n8n-net n8n
docker run -d --name n8n-runner --network=n8n-net \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://n8n:5679 \
  ...
```

- Works when n8n and runner are on different hosts
- Requires `N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0` on n8n
- Use container name (`n8n`) as hostname in the URI

---

## Adding Python Packages

By default, the `n8nio/runners` image includes only the Python standard library. External packages like `numpy`, `pandas`, `requests`, `boto3` etc. are **not** included.

### Option 1: Extend the Image (Recommended)

Create a `Dockerfile`:

```dockerfile
FROM n8nio/runners:1.124.0

USER root

# Install Python packages with uv (included in the image)
RUN cd /opt/runners/task-runner-python && \
    uv pip install \
      numpy \
      pandas \
      requests \
      boto3 \
      pydantic

# Copy custom config to allowlist the packages
COPY n8n-task-runners.json /etc/n8n-task-runners.json

USER runner
```

Create `n8n-task-runners.json`:

```json
{
  "task-runners": [
    {
      "runner-type": "javascript",
      "workdir": "/home/runner",
      "command": "/usr/local/bin/node",
      "args": [
        "--disallow-code-generation-from-strings",
        "--disable-proto=delete",
        "/opt/runners/task-runner-javascript/dist/start.js"
      ],
      "health-check-server-port": "5681",
      "allowed-env": [
        "PATH",
        "GENERIC_TIMEZONE",
        "NODE_OPTIONS",
        "NODE_PATH",
        "N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT",
        "N8N_RUNNERS_TASK_TIMEOUT",
        "N8N_RUNNERS_MAX_CONCURRENCY",
        "N8N_SENTRY_DSN",
        "N8N_VERSION",
        "ENVIRONMENT",
        "DEPLOYMENT_NAME",
        "HOME"
      ],
      "env-overrides": {
        "NODE_FUNCTION_ALLOW_BUILTIN": "crypto",
        "NODE_FUNCTION_ALLOW_EXTERNAL": "moment",
        "N8N_RUNNERS_HEALTH_CHECK_SERVER_HOST": "0.0.0.0"
      }
    },
    {
      "runner-type": "python",
      "workdir": "/home/runner",
      "command": "/opt/runners/task-runner-python/.venv/bin/python",
      "args": ["-I", "-B", "-X", "disable_remote_debug", "-m", "src.main"],
      "health-check-server-port": "5682",
      "allowed-env": [
        "PATH",
        "N8N_RUNNERS_LAUNCHER_LOG_LEVEL",
        "N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT",
        "N8N_RUNNERS_TASK_TIMEOUT",
        "N8N_RUNNERS_MAX_CONCURRENCY",
        "N8N_SENTRY_DSN",
        "N8N_VERSION",
        "ENVIRONMENT",
        "DEPLOYMENT_NAME"
      ],
      "env-overrides": {
        "N8N_RUNNERS_STDLIB_ALLOW": "json,os,math,re,collections,datetime,itertools,functools,typing,pathlib",
        "N8N_RUNNERS_EXTERNAL_ALLOW": "numpy,pandas,requests,boto3,pydantic"
      }
    }
  ]
}
```

Build and run:

```bash
docker build -t n8n-runners-custom .
docker rm -f n8n-runner
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=your-secret-token \
  -e N8N_RUNNERS_LAUNCHER_LOG_LEVEL=info \
  -e TZ=America/New_York \
  n8n-runners-custom
```

### Option 2: Mount Custom Config (No Rebuild)

If you just need to allowlist packages already in the image:

```bash
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=your-secret-token \
  -v /mnt/user/appdata/n8n-runner/n8n-task-runners.json:/etc/n8n-task-runners.json \
  n8nio/runners:latest
```

---

## Python Import Allowlist Reference

When configuring `n8n-task-runners.json`, use these environment overrides:

| Variable | Purpose | Example |
|----------|---------|---------|
| `N8N_RUNNERS_STDLIB_ALLOW` | Allowlist stdlib modules | `json,os,math,re,collections,datetime,itertools,functools,typing,pathlib` |
| `N8N_RUNNERS_EXTERNAL_ALLOW` | Allowlist third-party packages | `numpy,pandas,requests,boto3,pydantic` |
| `N8N_RUNNERS_ALLOW_TRANSITIVE_IMPORTS` | Allow transitive deps (e.g., pandas→pytz) | `true` |
| `N8N_RUNNERS_BUILTINS_DENY` | Block dangerous Python builtins | `eval,exec,compile,open,input` |

> ℹ️ Set `N8N_RUNNERS_STDLIB_ALLOW=*` and `N8N_RUNNERS_EXTERNAL_ALLOW=*` to allow **all** imports (not recommended for production).

---

## Verifying It Works

### 1. Check Runner Logs

```bash
docker logs n8n-runner
```

Expected output:
```
INFO  Starting launcher's health check server at port 5680
INFO  [launcher:py] Starting launcher goroutine...
INFO  [launcher:py] Waiting for task broker to be ready...
INFO  [launcher:py] Waiting for launcher's task offer to be accepted...
```

### 2. Test with a Python Code Node

Create a workflow with a **Code** node set to **Python** mode:

```python
import json

# Simple test
items = [{"hello": "world", "runner": "python"}]
return items
```

If it returns `[{"hello": "world", "runner": "python"}]`, the Python runner is working.

### 3. Check Runner Health

```bash
# If using network=container:n8n, health check is via n8n's IP
curl http://127.0.0.1:5680/health
# Or if runner has its own IP:
curl http://<runner-ip>:5680/health
```

---

## Troubleshooting

### ❌ "Task broker is down, launcher will try to reconnect..."

**Cause:** Runner can't reach the task broker on port 5679.

**Fix:**
- Verify n8n is running: `docker ps | grep n8n`
- Check `N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0` is set on n8n
- If using `--network=container:n8n`, the URI should be `http://127.0.0.1:5679`
- If using separate bridge network, use `http://n8n:5679` (container name as hostname)

### ❌ "No module named 'numpy'" (or any package)

**Cause:** The package isn't installed in the runner image or isn't allowlisted.

**Fix:**
1. Install the package in a custom image (see [Adding Python Packages](#adding-python-packages))
2. Add it to `N8N_RUNNERS_EXTERNAL_ALLOW` in `n8n-task-runners.json`

### ❌ Python Code node shows "Internal runner error"

**Cause:** The runner is misconfigured or the Python runner isn't starting.

**Fix:**
1. Set `N8N_RUNNERS_LAUNCHER_LOG_LEVEL=debug` on the runner container
2. Check logs: `docker logs n8n-runner`
3. Ensure `N8N_NATIVE_PYTHON_RUNNER=true` is set on n8n
4. Restart both containers

### ❌ "N8N_RUNNERS_ALLOW_PROTOTYPE_MUTATION flag not working"

**Known issue:** [n8n#24465](https://github.com/n8n-io/n8n/issues/24465) — this affects Puppeteer/Playwright in external runners. Not Python-specific.

### ❌ Runner container won't start

**Fix:**
```bash
# Check if image matches n8n version
docker inspect n8n --format '{{.Config.Image}}'
docker inspect n8n-runner --format '{{.Config.Image}}'

# The runner image version should match n8n's version
```

---

## Full Compose Reference

For those using Docker Compose (not native Unraid):

```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    environment:
      - N8N_RUNNERS_ENABLED=true
      - N8N_RUNNERS_MODE=external
      - N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0
      - N8N_RUNNERS_AUTH_TOKEN=${N8N_RUNNERS_AUTH_TOKEN}
      - N8N_NATIVE_PYTHON_RUNNER=true
      - N8N_PYTHON_ENABLED=true
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped

  task-runners:
    image: n8nio/runners:latest
    container_name: n8n-runner
    network_mode: "service:n8n"  # Share n8n's network stack
    environment:
      - N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679
      - N8N_RUNNERS_AUTH_TOKEN=${N8N_RUNNERS_AUTH_TOKEN}
      - N8N_RUNNERS_LAUNCHER_LOG_LEVEL=info
      - TZ=America/New_York
    depends_on:
      - n8n
    restart: unless-stopped

volumes:
  n8n_data:
```

---

## Environment Variable Reference

### n8n Container (Main)

| Variable | Default | Description |
|----------|---------|-------------|
| `N8N_RUNNERS_ENABLED` | `false` | Enable task runners (deprecated v2.0+) |
| `N8N_RUNNERS_MODE` | `internal` | `external` for sidecar runners |
| `N8N_RUNNERS_AUTH_TOKEN` | random | Shared secret with runner |
| `N8N_RUNNERS_BROKER_PORT` | `5679` | Broker port |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | `127.0.0.1` | Set to `0.0.0.0` for external runners |
| `N8N_NATIVE_PYTHON_RUNNER` | `false` | Enable Python runner |
| `N8N_RUNNERS_MAX_CONCURRENCY` | `5` | Concurrent tasks per runner |
| `N8N_RUNNERS_TASK_TIMEOUT` | `300` | Max seconds per task (0=no limit) |
| `N8N_RUNNERS_HEARTBEAT_INTERVAL` | `30` | Heartbeat interval in seconds |

### Runner Container (Sidecar)

| Variable | Default | Description |
|----------|---------|-------------|
| `N8N_RUNNERS_TASK_BROKER_URI` | `http://127.0.0.1:5679` | Broker address |
| `N8N_RUNNERS_AUTH_TOKEN` | - | Shared secret (must match n8n) |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | `15` | Idle seconds before shutdown |
| `N8N_RUNNERS_LAUNCHER_LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |
| `N8N_RUNNERS_LAUNCHER_HEALTH_CHECK_PORT` | `5680` | Health endpoint port |

---

## References

- [Official: Set up task runners](https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-task-runners)
- [Official: Task runner environment variables](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/task-runners)
- [Official: Harden task runners](https://docs.n8n.io/deploy/host-n8n/configure-n8n/security/harden-task-runners)
- [n8n Runner Dockerfile](https://github.com/n8n-io/n8n/blob/master/docker/images/runners/Dockerfile)
- [n8n Runner config](https://github.com/n8n-io/n8n/blob/master/docker/images/runners/n8n-task-runners.json)
- [Task Runner Launcher](https://github.com/n8n-io/task-runner-launcher)
- [n8n Docs: Code node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.code/)