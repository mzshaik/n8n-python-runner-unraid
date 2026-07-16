# How to Set Up Python in n8n (Unraid) – Code Node Python Runner Guide

> **Published:** July 2026  
> **Author:** [Mohammed Shaik](https://github.com/mzshaik)  
> **Difficulty:** Intermediate  
> **Products:** n8n · Unraid · Docker

---

## Why This Guide?

n8n's **Code node** can run both **JavaScript** and **Python**. But out of the box on Unraid, Python code won't run — n8n runs in a container that only has Node.js. To use Python, you need a separate **task runner** container.

This guide walks through exactly how to set that up on Unraid, step by step.

---

## What You'll Learn

- ✅ How to install the n8n Python runner on Unraid
- ✅ How to configure both n8n and the runner container
- ✅ How to add extra Python packages (numpy, pandas, etc.)
- ✅ How to test if it's working

---

## How It Works

Instead of running Python code inside the main n8n container, n8n uses a **sidecar container** called `n8n-runner` that handles all Python execution. They talk to each other over a secure WebSocket connection.

```
n8n Container (main)
  ┌──────────────────────┐
  │  Task Broker         │ ──WebSocket──┐
  │  (port 5679)         │              │
  └──────────────────────┘              │
                                         ▼
                               ┌──────────────────────┐
                               │  n8n-runner (sidecar) │
                               │  ┌──────────────────┐│
                               │  │  Python Runner   ││
                               │  │  (Python 3.13)   ││
                               │  └──────────────────┘│
                               └──────────────────────┘
```

When you write Python code in a Code node, it gets sent to the runner, executed there, and results come back — all without touching your main n8n instance directly.

---

## Prerequisites

Before starting, make sure you have:

| Requirement | Details |
|---|---|
| Unraid server | Version 6.12 or newer |
| n8n installed | Via Community Apps (CA) or Docker |
| n8n version | **1.111.0 or newer** (Python runner requires this) |
| Basic Terminal access | To unRAID web terminal or SSH |

---

## Step 1: Set Up the n8n Container

First, add these environment variables to your existing n8n container.

### Via Unraid Dashboard

1. Go to **Docker** → Click the n8n container → **Edit**
2. Scroll to **Show more settings** → **Add another variable**
3. Add these variables one by one:

| Variable | Value | Why |
|---|---|---|
| `N8N_RUNNERS_MODE` | `external` | Run code in a separate container |
| `N8N_RUNNERS_AUTH_TOKEN` | `your-secret-token` | Password shared with the runner |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | `0.0.0.0` | Listen for runner connections |
| `N8N_NATIVE_PYTHON_RUNNER` | `true` | Activate Python support |

> 🔐 **Generate a secure token:** Run `openssl rand -hex 32` in terminal and use the output as your `N8N_RUNNERS_AUTH_TOKEN`.

4. Click **Apply**

---

## Step 2: Create the n8n-runner Container

### Via Unraid Terminal (SSH or Web Terminal)

Run this command — it creates the runner container that shares the n8n network:

```bash
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=*** \
  -e N8N_RUNNERS_LAUNCHER_LOG_LEVEL=info \
  -e TZ=America/New_York \
  --restart=unless-stopped \
  n8nio/runners:latest
```

> ⚠️ Replace `***` with the **same token** you set on the n8n container.

### For Unraid Management (Add Labels)

If you want the container to appear in the Unraid Docker UI:

```bash
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=*** \
  -e N8N_RUNNERS_LAUNCHER_LOG_LEVEL=info \
  -e TZ=America/New_York \
  --restart=unless-stopped \
  -l net.unraid.docker.managed=dockerman \
  -l net.unraid.docker.icon="https://cdn.jsdelivr.net/gh/n8n-io/n8n@master/assets/n8n-logo.png" \
  n8nio/runners:latest
```

### Via Community Apps (Alternative)

If your Unraid has a template for it:

1. Go to **Apps** → Search **"n8n-runner"**
2. Install with:
   - **Repository:** `n8nio/runners`
   - **Network type:** None (we'll use `--network=container:n8n`)
   - Add **Extra Parameters:** `--network=container:n8n`
   - Add environment variables as shown above

---

## Step 3: Restart Both Containers

1. Go to **Docker** → Stop `n8n-runner` → Start `n8n-runner`
2. Stop `n8n` → Start `n8n`

---

## Step 4: Verify It's Working

### Check the Runner Logs

```bash
docker logs n8n-runner
```

You should see:
```
INFO  Starting launcher's health check server at port 5680
INFO  [launcher:py] Starting launcher goroutine...
INFO  [launcher:py] Waiting for task broker to be ready...
INFO  [launcher:py] Waiting for launcher's task offer to be accepted...
```

### Test with a Simple Workflow

Create a new workflow in n8n:

1. Add a **Code** node
2. Switch mode to **Python**
3. Paste this test code:

```python
return [{"hello": "world", "status": "python runner works!"}]
```

4. Execute the node

If you see `"python runner works!"` in the output — you're done.

---

## Adding Python Packages (numpy, pandas, requests, etc.)

The default runner only includes Python's standard library. To use popular packages, you need to build a custom image.

### Step 1: Create a Dockerfile

On your Unraid server, create a file called `Dockerfile`:

```dockerfile
FROM n8nio/runners:latest

USER root

# Install Python packages
RUN cd /opt/runners/task-runner-python && \
    uv pip install \
      numpy \
      pandas \
      requests \
      boto3 \
      python-dateutil

USER runner
```

### Step 2: Create the Config File

Create a file called `n8n-task-runners.json`:

```json
{
  "task-runners": [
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
        "N8N_RUNNERS_STDLIB_ALLOW": "json,os,math,re,collections,datetime,itertools,functools,typing,pathlib,random,string",
        "N8N_RUNNERS_EXTERNAL_ALLOW": "numpy,pandas,requests,boto3,dateutil"
      }
    }
  ]
}
```

### Step 3: Build and Deploy

```bash
# Build the custom image
docker build -t n8n-runners-custom .

# Stop and remove the old runner
docker rm -f n8n-runner

# Start the new one
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=*** \
  -e N8N_RUNNERS_LAUNCHER_LOG_LEVEL=info \
  -e TZ=America/New_York \
  n8n-runners-custom
```

---

## Common Issues

### "Task broker is down, launcher will try to reconnect..."

The runner can't reach n8n's broker. Check:

- Is n8n running? → `docker ps | grep n8n`
- Is the token the same on both containers?
- Is `N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0` set on n8n?

### "No module named 'numpy'"

The package isn't installed in the runner. Either:

- Build a custom image (see [Adding Python Packages](#adding-python-packages))
- Or check if it's allowlisted in `N8N_RUNNERS_EXTERNAL_ALLOW`

### Python code returns an error but no details

Set debug logging on the runner:

```bash
docker rm -f n8n-runner
docker run -d \
  --name n8n-runner \
  --network=container:n8n \
  -e N8N_RUNNERS_TASK_BROKER_URI=http://127.0.0.1:5679 \
  -e N8N_RUNNERS_AUTH_TOKEN=*** \
  -e N8N_RUNNERS_LAUNCHER_LOG_LEVEL=debug \
  -e TZ=America/New_York \
  n8nio/runners:latest
```

Then check logs: `docker logs n8n-runner`

---

## Quick Reference

### Environment Variables for n8n Container

| Variable | Required | Value |
|---|---|---|
| `N8N_RUNNERS_MODE` | ✅ | `external` |
| `N8N_RUNNERS_AUTH_TOKEN` | ✅ | Any secure string (must match runner) |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | ✅ | `0.0.0.0` |
| `N8N_NATIVE_PYTHON_RUNNER` | ✅ | `true` |
| `N8N_RUNNERS_ENABLED` | Optional | `true` (v1.x only) |

### Environment Variables for n8n-runner Container

| Variable | Required | Value |
|---|---|---|
| `N8N_RUNNERS_TASK_BROKER_URI` | ✅ | `http://127.0.0.1:5679` |
| `N8N_RUNNERS_AUTH_TOKEN` | ✅ | Same token as n8n container |
| `N8N_RUNNERS_LAUNCHER_LOG_LEVEL` | Optional | `info` or `debug` |
| `TZ` | Optional | Your timezone (e.g. `America/New_York`) |

---

## Links & Resources

- [n8n Docs: Set up task runners](https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-task-runners)
- [n8n Docs: Task runner environment variables](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/task-runners)
- [n8n Runner on Docker Hub](https://hub.docker.com/r/n8nio/runners)
- [n8n GitHub: Runner Dockerfile](https://github.com/n8n-io/n8n/blob/master/docker/images/runners/Dockerfile)
- [n8n Community Forum](https://community.n8n.io/)
- [Unraid Community Apps](https://unraid.net/community/apps)

---

*Found this helpful? [Star this repo](https://github.com/mzshaik/n8n-python-runner-unraid) to help others find it.*