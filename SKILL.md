---
name: fnos
description: Access and manage 飞牛 fnOS NAS system via fnos-cli. Use when user asks about fnOS, 飞牛, NAS status, disk info, system resources, network, files, users, or wants to run fnos commands.
tools: Bash
---

# fnOS CLI Skill

Interact with 飞牛 fnOS NAS system using the `fnos-cli` npm package.

## Step 1: Ensure fnos-cli is installed

```bash
which fnos 2>/dev/null || npm install -g fnos-cli
```

If not installed, install it first, then confirm installation:
```bash
fnos --version
```

## Step 2: Check for saved credentials

fnos-cli supports saved credentials via `fnos login`. Check if already logged in by running a simple command. If it fails with auth error, proceed to credential collection.

## Step 3: Collect credentials if needed

If credentials are not saved, ask the user for:
1. **Endpoint** — server address and port, e.g. `nas.example.com:5666`
2. **Username** — fnOS login username
3. **Password** — fnOS login password

Then log in to save credentials:
```bash
fnos login -e <endpoint> -u <username> -p <password>
```

After successful login, credentials are saved locally. Subsequent commands can omit `-e/-u/-p`.

To log out and clear saved credentials:
```bash
fnos logout
```

---

## Command Reference

All commands support these global flags:
- `--raw` — Output raw JSON response
- `-v / --verbose` — Info-level logging
- `-vv / --debug` — Debug-level logging
- `-vvv / --silly` — Silly-level logging

All commands accept optional `-e <endpoint> -u <username> -p <password>` to override saved credentials.

---

### Authentication

| Action | Command |
|--------|---------|
| Login & save credentials | `fnos login -e <endpoint> -u <username> -p <password>` |
| Logout & clear credentials | `fnos logout` |

---

### Resource Monitoring (`resmon.*`)

| Action | Command | Notes |
|--------|---------|-------|
| CPU usage | `fnos resmon.cpu` | |
| GPU usage | `fnos resmon.gpu` | |
| Memory usage | `fnos resmon.mem` | |
| Disk I/O | `fnos resmon.disk` | |
| Network I/O | `fnos resmon.net` | |
| General resources | `fnos resmon.gen [--items <value>]` | `--items` filters specific metrics |

---

### Storage (`store.*`)

| Action | Command | Notes |
|--------|---------|-------|
| Storage overview | `fnos store.general` | Pool/volume summary |
| Calculate space | `fnos store.calcSpace` | |
| List disks | `fnos store.listDisk [--noHotSpare <value>]` | |
| Disk SMART info | `fnos store.diskSmart --disk <value>` | `--disk` is required |
| Storage state | `fnos store.state [--name <value>] [--uuid <value>]` | Filter by name or UUID |

---

### System Info (`sysinfo.*`)

| Action | Command |
|--------|---------|
| Hostname | `fnos sysinfo.getHostName` |
| Trim/OS version | `fnos sysinfo.getTrimVersion` |
| Machine ID | `fnos sysinfo.getMachineId` |
| Hardware info | `fnos sysinfo.getHardwareInfo` |
| System uptime | `fnos sysinfo.getUptime` |

---

### User Management (`user.*`)

| Action | Command |
|--------|---------|
| Current user info | `fnos user.info` |
| List users & groups | `fnos user.listUG` |
| User group membership | `fnos user.groupUsers` |
| Check admin status | `fnos user.isAdmin` |

---

### Network (`network.*`)

| Action | Command | Notes |
|--------|---------|-------|
| List interfaces | `fnos network.list [--type <value>]` | Filter by type |
| Detect interface | `fnos network.detect --ifName <value>` | `--ifName` is required |

---

### File Operations (`file.*`)

| Action | Command | Notes |
|--------|---------|-------|
| List files/dirs | `fnos file.ls --path <value>` | `--path` is required |
| Create directory | `fnos file.mkdir --path <value>` | `--path` is required |
| Remove files/dirs | `fnos file.rm --files <value> [--moveToTrashbin <value>] [--details <value>]` | `--files` is required |

---

### SAC / UPS (`sac.*`)

| Action | Command |
|--------|---------|
| UPS status | `fnos sac.upsStatus` |

---

## Usage Patterns

**Quick system overview:**
```bash
fnos sysinfo.getHostName && fnos sysinfo.getUptime && fnos resmon.gen
```

**Check all storage:**
```bash
fnos store.general && fnos store.listDisk
```

**Monitor resources (raw JSON for scripting):**
```bash
fnos resmon.cpu --raw
fnos resmon.mem --raw
fnos resmon.disk --raw
fnos resmon.net --raw
```

**Check specific disk SMART:**
```bash
fnos store.diskSmart --disk sda
```

**List files in a path:**
```bash
fnos file.ls --path /vol1/homes
```

**Create a directory:**
```bash
fnos file.mkdir --path /vol1/homes/newdir
```

**Remove files (to trash):**
```bash
fnos file.rm --files /vol1/homes/oldfile --moveToTrashbin true
```

---

## Workflow

1. Run `fnos --version` to verify installation; install `fnos-cli` globally if missing.
2. Try a simple command (e.g. `fnos sysinfo.getHostName`). If auth fails, collect credentials from the user and run `fnos login`.
3. Execute the requested command(s) and present results clearly.
4. For raw data / scripting use cases, add `--raw` to get JSON output.
