# Docker vs Podman - Switching Runtimes in DockMate

DockMate supports both Docker and Podman natively - no workarounds needed.
On first launch, DockMate will ask you to choose a runtime interactively.
You can switch anytime after that.

---

## First Launch

When you run `dockmate` for the first time, it will prompt you to select a runtime:
```
Which runtime would you like to use?
  > Docker
    Podman
```

Your choice is saved to `~/.config/dockmate/config.yml` automatically.

---

## Switching Runtimes

There are three ways to switch after the initial setup:

**Option 1 - In-app (easiest):**
Press `F2` to open Settings, toggle the Runtime option, and save.
DockMate restarts with the new runtime immediately.

**Option 2 - CLI flag:**
```bash
dockmate --runtime
```
Launches the interactive runtime selector from your terminal.

**Option 3 - Edit config manually:**
```bash
nano ~/.config/dockmate/config.yml
```
Change the runtime type:
```yaml
runtime:
  type: docker   # change to "podman" to switch
```
Restart DockMate after saving.

---

## Docker vs Podman - What's the Difference?

| | Docker | Podman |
| --- | --- | --- |
| **Daemon** | Requires Docker daemon | Daemonless |
| **Root** | Runs as root by default | Rootless by default |
| **Compose** | Docker Compose | Podman Compose |
| **Socket** | `/var/run/docker.sock` | `/run/user/1000/podman/podman.sock` |
| **DockMate support** | ✅ Native | ✅ Native |

---

## Custom Socket Path

If your runtime uses a non-default socket path, you can set it manually:
```yaml
runtime:
  type: podman
  socket: "/run/user/1000/podman/podman.sock"
```

Leave `socket` empty to use the default for your runtime.

---