---
title: "Multi-Agent Security & Sandbox Setup Guide"
summary: "End-to-end guide for running multiple sandboxed agents with per-agent permissions, tool restrictions, and exec controls"
read_when: "You want to set up multiple agents in containers with isolated permissions and supervised execution"
status: active
---

# Multi-Agent Security & Sandbox Setup Guide

This guide walks you through setting up multiple OpenClaw agents on your local
machine, each running in its own Docker container sandbox with isolated
permissions, specific CLI tools, and supervised bash execution.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    OpenClaw Gateway (Host)                   │
│                                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐               │
│  │ Agent:   │   │ Agent:   │   │ Agent:   │   Routing &    │
│  │ "main"   │   │ "work"   │   │ "public" │   Orchestration│
│  └────┬─────┘   └────┬─────┘   └────┬─────┘               │
│       │              │              │                       │
└───────┼──────────────┼──────────────┼───────────────────────┘
        │              │              │
   Runs on Host   ┌────┴─────┐  ┌────┴─────┐
   (no sandbox)   │ Docker   │  │ Docker   │
                  │ Container│  │ Container│
                  │ (sandbox)│  │ (sandbox)│
                  └──────────┘  └──────────┘
```

**Key principle:** The Gateway always runs on the host. Tool execution
(bash/exec, file read/write, browser) can be redirected into isolated Docker
containers per agent or per session.

---

## 1. Prerequisites

```bash
# Docker must be installed and running
docker info

# OpenClaw installed
openclaw --version

# Run the sandbox setup script (builds sandbox images)
scripts/sandbox-setup.sh
```

This builds the base sandbox images:
- `openclaw-sandbox` (from `Dockerfile.sandbox`) -- minimal Debian with bash, git, python3, ripgrep
- `openclaw-sandbox-common` (from `Dockerfile.sandbox-common`) -- adds pnpm, Bun, Rust, Go, Node.js
- `openclaw-sandbox-browser` (from `Dockerfile.sandbox-browser`) -- adds Chromium + noVNC

---

## 2. Creating Multiple Agents

```bash
# Interactive wizard
openclaw agents add work --workspace ~/projects/work-agent

# Non-interactive
openclaw agents add public \
  --workspace ~/projects/public-agent \
  --non-interactive

# List agents
openclaw agents list --bindings
```

Each agent gets its own:
- **Workspace directory** (isolated filesystem root)
- **Agent state directory** (`~/.openclaw/agents/<agentId>/agent/`)
- **Session storage** (`~/.openclaw/agents/<agentId>/sessions/`)
- **Auth credentials** (per-agent `auth-profiles.json`)

---

## 3. The Security Model -- Three Layers

OpenClaw enforces security through three independent, composable layers:

```
┌─────────────────────────────────────────────────┐
│           Layer 1: TOOL POLICY                  │
│  "Which tools does the agent have access to?"   │
│                                                 │
│  Controls: read, write, exec, browser, etc.     │
│  Config:   tools.allow / tools.deny             │
│            agents.list[].tools.allow/deny        │
├─────────────────────────────────────────────────┤
│           Layer 2: SANDBOX                      │
│  "Where do tools execute?"                      │
│                                                 │
│  Controls: Host vs Docker container             │
│  Config:   agents.defaults.sandbox.*            │
│            agents.list[].sandbox.*              │
├─────────────────────────────────────────────────┤
│           Layer 3: EXEC CONTROLS                │
│  "Which bash commands are allowed?"             │
│                                                 │
│  Controls: Command allowlists, safe bins,       │
│            approval prompts                     │
│  Config:   tools.exec.*                         │
│            exec-approvals.json                  │
└─────────────────────────────────────────────────┘
```

Each layer is independent. A tool must pass **all three** to execute.

---

## 4. Layer 1: Tool Policy (What Tools Are Available)

### How It Works

Tools are filtered through a **pipeline** of policies. Each stage can only
further restrict -- never grant back a denied tool.

```
┌────────────────┐
│  Tool Profile   │  Base allowlist (minimal/coding/messaging/full)
└───────┬────────┘
        ▼
┌────────────────┐
│ Provider Profile│  Per-model-provider overrides
└───────┬────────┘
        ▼
┌────────────────┐
│  Global Policy  │  tools.allow / tools.deny
└───────┬────────┘
        ▼
┌────────────────┐
│ Global Provider │  tools.byProvider[provider].allow/deny
│    Policy       │
└───────┬────────┘
        ▼
┌────────────────┐
│  Agent Policy   │  agents.list[].tools.allow/deny
└───────┬────────┘
        ▼
┌────────────────┐
│ Agent Provider  │  agents.list[].tools.byProvider[provider].allow/deny
│    Policy       │
└───────┬────────┘
        ▼
┌────────────────┐
│ Sandbox Policy  │  tools.sandbox.tools.allow/deny (only when sandboxed)
└───────┬────────┘
        ▼
┌────────────────┐
│ Subagent Policy │  tools.subagents.tools (for spawned child agents)
└───────┬────────┘
        ▼
┌────────────────┐
│ Owner-Only Gate │  Some tools require sender == owner
└───────┬────────┘
        ▼
   Tool Available
   or DENIED
```

### Tool Profiles

Profiles are preset allowlists that define the baseline:

| Profile       | Includes                                                       |
|---------------|----------------------------------------------------------------|
| `minimal`     | Basic tools only                                               |
| `coding`      | exec, read, write, edit, web tools                             |
| `messaging`   | Sessions and messaging tools                                   |
| `full`        | All tools                                                      |

### Tool Groups (Shorthands)

Use `group:*` entries in allow/deny lists:

| Group              | Expands to                                              |
|--------------------|---------------------------------------------------------|
| `group:runtime`    | `exec`, `bash`, `process`                               |
| `group:fs`         | `read`, `write`, `edit`, `apply_patch`                  |
| `group:sessions`   | `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `session_status` |
| `group:memory`     | `memory_search`, `memory_get`                           |
| `group:ui`         | `browser`, `canvas`                                     |
| `group:automation` | `cron`, `gateway`                                       |
| `group:messaging`  | `message`                                               |
| `group:nodes`      | `nodes`                                                 |
| `group:openclaw`   | All built-in tools (excludes plugin tools)              |

### Configuration Examples

**Read-only agent** (cannot modify anything):
```json
{
  "id": "reader",
  "tools": {
    "allow": ["read"],
    "deny": ["exec", "write", "edit", "apply_patch", "process", "browser"]
  }
}
```

**Coding agent** (can read, write, exec -- no browser/gateway):
```json
{
  "id": "coder",
  "tools": {
    "profile": "coding",
    "deny": ["browser", "gateway", "cron"]
  }
}
```

**Communication-only agent**:
```json
{
  "id": "support",
  "tools": {
    "profile": "messaging",
    "allow": ["sessions_list", "sessions_send", "sessions_history"],
    "deny": ["exec", "write", "edit", "apply_patch", "read", "browser"]
  }
}
```

### Key Rule: Deny Always Wins

If a tool appears in any `deny` list at any level, it is blocked. Period.
You cannot re-allow a denied tool at a lower level.

---

## 5. Layer 2: Sandbox (Where Tools Execute)

### Sandbox Modes

| Mode         | Behavior                                           |
|--------------|----------------------------------------------------|
| `"off"`      | All tools run on host (no container isolation)      |
| `"non-main"` | Only non-main sessions run in containers           |
| `"all"`      | Every session runs in a container                  |

### Sandbox Scope (Container Multiplicity)

| Scope       | Containers created                               |
|-------------|--------------------------------------------------|
| `"session"` | One container per session (maximum isolation)     |
| `"agent"`   | One container per agent (sessions share)          |
| `"shared"`  | One container for everything (minimum isolation)  |

### Workspace Access

| Access  | Behavior                                      |
|---------|-----------------------------------------------|
| `"none"`| No access to local workspace                  |
| `"ro"`  | Read-only mount of workspace into container    |
| `"rw"`  | Read-write mount (default for Docker)          |

### Container Security Hardening (Built-in)

Every sandbox container automatically gets:

```
┌─────────────────────────────────────────────┐
│        SANDBOX CONTAINER DEFAULTS           │
│                                             │
│  ✓ Non-root user (sandbox/node)             │
│  ✓ Read-only root filesystem                │
│  ✓ ALL Linux capabilities dropped           │
│  ✓ Network: "none" (no network by default)  │
│  ✓ Blocked host paths:                      │
│    /etc, /proc, /sys, /dev, /root,          │
│    /boot, /run, /var/run,                   │
│    /var/run/docker.sock                     │
│  ✓ Seccomp: default profile (not disabled)  │
│  ✓ AppArmor: default profile (not disabled) │
│  ✓ Temp filesystems at /tmp, /var/tmp, /run │
│  ✓ Symlink escape prevention                │
└─────────────────────────────────────────────┘
```

### Dangerous Overrides (Require Explicit Opt-in)

These flags exist but are **not enabled by default**. Use only when you
understand the risk:

- `dangerouslyAllowReservedContainerTargets` -- mount to `/workspace`, `/agent`
- `dangerouslyAllowExternalBindSources` -- mount paths outside allowed roots
- `dangerouslyAllowContainerNamespaceJoin` -- use `container:*` network mode

### Per-Agent Sandbox Configuration

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",
        "scope": "session",
        "backend": "docker"
      }
    },
    "list": [
      {
        "id": "main",
        "sandbox": { "mode": "off" }
      },
      {
        "id": "work",
        "sandbox": {
          "mode": "all",
          "scope": "agent",
          "workspaceAccess": "rw"
        }
      },
      {
        "id": "public",
        "sandbox": {
          "mode": "all",
          "scope": "agent",
          "workspaceAccess": "ro"
        }
      }
    ]
  }
}
```

### Precedence

Agent-specific sandbox settings **override** global defaults:

```
agents.list[].sandbox.mode  >  agents.defaults.sandbox.mode
agents.list[].sandbox.scope >  agents.defaults.sandbox.scope
agents.list[].sandbox.docker.* > agents.defaults.sandbox.docker.*
```

---

## 6. Layer 3: Exec Controls (Which Bash Commands Are Allowed)

This is the most granular layer. Even if an agent has the `exec` tool
available and is running in a sandbox, you can still control **exactly which
commands** it can run.

### Exec Security Flow

```
Agent requests: exec("npm install express")
        │
        ▼
┌──────────────────┐
│ Where does it    │
│ execute?         │
│                  │
│ host: "sandbox"  │──→ Docker container
│ host: "gateway"  │──→ Host machine (with allowlist)
└───────┬──────────┘
        ▼
┌──────────────────┐
│ Security mode?   │
│                  │
│ "deny"     ──→ Block unless in allowlist
│ "allowlist"──→ Allow only if pattern matches
│ "full"     ──→ Allow all (minimal filtering)
└───────┬──────────┘
        ▼
┌──────────────────┐
│ Approval mode?   │
│                  │
│ "off"      ──→ No prompt, execute directly
│ "on-miss"  ──→ Prompt user if not in allowlist
│ "always"   ──→ Always prompt user first
└───────┬──────────┘
        ▼
┌──────────────────┐
│ Safe bins check  │
│                  │
│ Is the binary in │
│ tools.exec       │
│ .safeBins?       │
│                  │
│ Yes ──→ Execute with stdin-only mode
│ No  ──→ Apply full allowlist check
└───────┬──────────┘
        ▼
   EXECUTE or DENY
```

### Exec Configuration Options

```json
{
  "tools": {
    "exec": {
      "host": "sandbox",
      "security": "allowlist",
      "ask": "on-miss",
      "askFallback": "deny",
      "safeBins": ["python", "node", "git", "npm"],
      "pathPrepend": ["/usr/local/bin"],
      "strictInlineEval": true
    }
  }
}
```

| Key                  | Purpose                                                  |
|----------------------|----------------------------------------------------------|
| `host`               | Where to run: `"sandbox"`, `"gateway"` (host)            |
| `security`           | Strictness: `"deny"`, `"allowlist"`, `"full"`            |
| `ask`                | When to prompt: `"off"`, `"on-miss"`, `"always"`         |
| `askFallback`        | What to do if no user responds: `"deny"` or `"allow"`    |
| `safeBins`           | Trusted binaries that bypass full allowlist               |
| `pathPrepend`        | Extra PATH directories                                   |
| `strictInlineEval`   | Require approval for `python -c`, `node -e`, etc.        |

### The Exec Approvals System

Persistent allowlists are stored in `~/.openclaw/exec-approvals.json`:

```json
{
  "version": 1,
  "defaults": {
    "security": "deny",
    "ask": "on-miss",
    "askFallback": "deny"
  },
  "agents": {
    "work": {
      "allowlist": [
        { "pattern": "git fetch origin", "lastUsedAt": 1711234567890 },
        { "pattern": "npm install *", "lastUsedAt": 1711234567890 },
        { "pattern": "npm run build", "lastUsedAt": 1711234567890 }
      ]
    },
    "public": {
      "allowlist": [
        { "pattern": "echo *", "lastUsedAt": 1711234567890 }
      ]
    }
  }
}
```

**Per-agent allowlists** mean that agent `"work"` can run `npm install` but
agent `"public"` cannot -- even if both have the `exec` tool.

### Approval Flow

```
Agent "work" requests: exec("npm install express")
        │
        ▼
Check agent "work" allowlist
        │
  ┌─────┴──────┐
  │ Pattern     │
  │ matches?    │
  │             │
  │ Yes ────────┼──→ Execute immediately
  │ No          │
  └─────┬──────┘
        │
        ▼
  ┌─────────────┐
  │ ask mode?   │
  │             │
  │ "off" ──────┼──→ Apply askFallback (deny/allow)
  │ "on-miss" ──┼──→ Prompt user
  │ "always" ───┼──→ Prompt user
  └─────┬───────┘
        │
        ▼
  User decides:
  ┌──────────────────────┐
  │ "Allow once"         │──→ Execute this time only
  │ "Allow & remember"   │──→ Add to allowlist + execute
  │ "Deny"               │──→ Block execution
  └──────────────────────┘
```

### Environment Variable Filtering

The exec system automatically strips dangerous environment variables before
running commands:

**Blocked patterns:** `AWS_*`, `GITHUB_TOKEN`, `ANTHROPIC_API_KEY`,
`SECRET_*`, `TOKEN_*`, `PASSWORD_*`, and more.

**Shell environment passthrough:** Only safe variables are forwarded:
`TERM`, `LANG`, `LC_*`, `COLORTERM`, `NO_COLOR`.

---

## 7. Subagent Security

Agents can spawn child agents (subagents). These have additional restrictions:

### Subagent Permission Inheritance

```
┌────────────────────────────┐
│      Parent Agent          │
│  (depth 0 - orchestrator)  │
│                            │
│  Can: spawn children,      │
│  manage sessions           │
│                            │
│  ┌─────────────────────┐   │
│  │  Child Agent         │   │
│  │  (depth 1 - leaf)    │   │
│  │                      │   │
│  │  Cannot:             │   │
│  │  - Spawn children    │   │
│  │  - List sessions     │   │
│  │  - Send to sessions  │   │
│  └─────────────────────┘   │
└────────────────────────────┘
```

### Always Denied to Subagents

These tools are **never** available to spawned subagents:

- `gateway` -- system admin
- `agents_list` -- list all agents
- `whatsapp_login` -- interactive setup
- `session_status`, `cron` -- scheduling
- `memory_search`, `memory_get` -- session-isolated memory
- `sessions_send` -- direct session communication

### Configuration

```json
{
  "agents": {
    "defaults": {
      "subagents": {
        "maxSpawnDepth": 1,
        "maxChildrenPerAgent": 3,
        "model": "claude-3-5-sonnet-20241022"
      }
    }
  },
  "tools": {
    "subagents": {
      "tools": {
        "allow": ["read", "exec"],
        "deny": ["write", "browser"]
      }
    }
  }
}
```

---

## 8. Complete Multi-Agent Setup Example

Here is a full configuration for three agents with different security
profiles:

```json
{
  "tools": {
    "profile": "coding",
    "exec": {
      "host": "sandbox",
      "security": "allowlist",
      "ask": "on-miss",
      "safeBins": ["git", "node", "npm"]
    },
    "fs": {
      "workspaceOnly": true
    },
    "sandbox": {
      "tools": {
        "allow": ["group:runtime", "group:fs", "group:memory"]
      }
    }
  },

  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "all",
        "scope": "agent",
        "backend": "docker",
        "workspaceAccess": "rw",
        "docker": {
          "image": "openclaw-sandbox-common:latest"
        }
      },
      "subagents": {
        "maxSpawnDepth": 1,
        "maxChildrenPerAgent": 2
      }
    },
    "list": [
      {
        "id": "main",
        "default": true,
        "name": "Personal Assistant",
        "workspace": "~/.openclaw/workspace",
        "sandbox": { "mode": "off" },
        "tools": {
          "profile": "full"
        }
      },
      {
        "id": "developer",
        "name": "Dev Agent",
        "workspace": "~/projects/dev-workspace",
        "sandbox": {
          "mode": "all",
          "scope": "agent",
          "workspaceAccess": "rw"
        },
        "tools": {
          "profile": "coding",
          "allow": ["read", "write", "edit", "apply_patch", "exec", "process", "web_search"],
          "deny": ["browser", "gateway", "cron", "nodes"]
        }
      },
      {
        "id": "researcher",
        "name": "Research Agent",
        "workspace": "~/projects/research-workspace",
        "sandbox": {
          "mode": "all",
          "scope": "agent",
          "workspaceAccess": "ro"
        },
        "tools": {
          "allow": ["read", "web_search", "web_fetch"],
          "deny": ["exec", "write", "edit", "apply_patch", "process", "browser", "gateway", "cron"]
        }
      }
    ]
  },

  "bindings": [
    {
      "agentId": "developer",
      "match": { "channel": "discord", "accountId": "dev-bot" }
    },
    {
      "agentId": "researcher",
      "match": { "channel": "telegram", "accountId": "default" }
    }
  ]
}
```

### What This Achieves

| Agent        | Sandbox | Tools                       | Exec            | Workspace |
|--------------|---------|-----------------------------|-----------------|-----------|
| `main`       | Off     | Full (all tools)            | On host         | Read-write|
| `developer`  | Docker  | Coding (no browser/gateway) | In container    | Read-write|
| `researcher` | Docker  | Read + web only             | **None** (denied)| Read-only |

---

## 9. Inspecting and Debugging

### Check Effective Configuration

```bash
# See what sandbox settings are active for each agent/session
openclaw sandbox explain
openclaw sandbox explain --agent developer
openclaw sandbox explain --session agent:researcher:main

# List active sandbox containers
openclaw sandbox list
docker ps --filter "name=openclaw-sbx-"
```

### Run Security Audit

```bash
# Quick audit
openclaw security audit

# Deep audit with JSON output
openclaw security audit --deep --json

# Auto-fix common issues
openclaw security audit --fix
```

### Monitor Tool Filtering

```bash
# Watch gateway logs for tool/sandbox decisions
tail -f ~/.openclaw/logs/gateway.log | grep -E "routing|sandbox|tools"
```

### Test Tool Restrictions

Send a message to a restricted agent requiring a denied tool. The agent will
receive an error and cannot use it. Verify with:

```bash
openclaw agents list --bindings
```

---

## 10. Elevated Mode (Escape Hatch)

Elevated mode lets a sandboxed agent temporarily run `exec` on the host.
This is **exec-only** and does **not** grant extra tools.

```json
{
  "tools": {
    "elevated": {
      "enabled": true,
      "allowFrom": {
        "anthropic": true,
        "openai": false
      }
    }
  }
}
```

- `/elevated on` -- run exec on host (approvals still apply)
- `/elevated full` -- run exec on host, skip approval prompts
- Elevated is gated by `tools.elevated.enabled` and `allowFrom`
- Per-agent overrides via `agents.list[].tools.elevated`

**Warning:** Elevated exec bypasses sandboxing for shell commands. Only
enable for trusted agents/providers.

---

## 11. Security Checklist

Before going live with multi-agent setup:

- [ ] Each agent has its own workspace directory
- [ ] Each agent has its own `agentDir` (never share)
- [ ] Untrusted agents have `sandbox.mode: "all"`
- [ ] Untrusted agents have `workspaceAccess: "ro"` or `"none"`
- [ ] Tool `deny` lists block dangerous tools for restricted agents
- [ ] Exec `security` is `"allowlist"` or `"deny"` (never `"full"` for untrusted)
- [ ] Exec `ask` is `"on-miss"` or `"always"` for sensitive agents
- [ ] `tools.fs.workspaceOnly: true` prevents filesystem escape
- [ ] `tools.elevated.enabled: false` for restricted agents
- [ ] Run `openclaw security audit --deep` and fix all findings
- [ ] Subagent depth is limited (`maxSpawnDepth: 1`)
- [ ] Docker socket is NOT mounted into sandbox containers
- [ ] Environment variables are not leaking secrets (automatic filtering active)

---

## 12. Container Lifecycle Management

```bash
# List sandbox containers
openclaw sandbox list

# Recreate a specific session's container (e.g., after config change)
openclaw sandbox recreate --session agent:developer:main

# Recreate all containers for an agent
openclaw sandbox recreate --agent developer

# Prune idle containers
openclaw sandbox prune
```

### Automatic Pruning

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "prune": {
          "idleHours": 24,
          "maxAgeDays": 7
        }
      }
    }
  }
}
```

---

## See Also

- [Sandboxing](/gateway/sandboxing) -- full sandbox reference
- [Sandbox vs Tool Policy vs Elevated](/gateway/sandbox-vs-tool-policy-vs-elevated) -- debugging blocked tools
- [Multi-Agent Sandbox and Tools](/tools/multi-agent-sandbox-tools) -- per-agent overrides
- [Elevated Mode](/tools/elevated)
- [Multi-Agent Routing](/concepts/multi-agent)
- [Security Audit](/cli/security)
