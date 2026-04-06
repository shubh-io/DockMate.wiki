# Configuring DockMate

DockMate stores its configuration in a single YAML file.
The easiest way to change settings is through the built-in Settings menu (`F2`),
which writes to the file automatically. You can also edit it manually.

---

## Config File Location

Dockmate follows the XDG Base Directory specification for storing configuration.


| OS | Path |
| --- | --- |
| **Linux** | `~/.config/dockmate/config.yml` |
| **macOS** | `~/.config/dockmate/config.yml` |
| **WSL** | `~/.config/dockmate/config.yml` |

---

## Editing the Config

**Option 1 - In-app (recommended):**
Press `F2` to open Settings, make your changes, and save.
DockMate writes to `config.yml` automatically.

**Option 2 - Manual edit:**
```bash
nano ~/.config/dockmate/config.yml
```
Restart DockMate after saving for changes to take effect.

---

## Full Default Config
```yaml
layout:
  container_id_width: 8
  container_name_width: 14
  memory_width: 6
  cpu_width: 6
  net_io_width: 10
  disk_io_width: 12
  image_width: 18
  status_width: 13
  port_width: 13
  container_id_visible: true
  container_name_visible: true
  memory_visible: true
  cpu_visible: true
  net_io_visible: false
  disk_io_visible: false
  image_visible: true
  status_visible: true
  port_visible: true

performance:
  poll_rate: 2

runtime:
  type: docker
  socket: ""
  run_pre_checks: true

exec:
  shell: /bin/sh
```

---

## Options Reference

### `layout`
Controls which columns are visible and their widths in the container list.

| Option | Type | Description |
| --- | --- | --- |
| `*_visible` | bool | Show or hide a column |
| `*_width` | int | Width of the column (0 = auto) |

Available columns: `container_id`, `container_name`, `memory`, `cpu`,
`net_io`, `disk_io`, `image`, `status`, `port`

### `performance`

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `poll_rate` | int | `4` | How often DockMate refreshes stats (in seconds) |

Lower values = more real-time updates but higher CPU usage.
Higher values = less frequent updates, lighter on resources.

### `runtime`

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | string | `docker` | Runtime to use - `docker` or `podman` |
| `socket` | string | `""` | Custom socket path (leave empty for default) |
| `run_pre_checks` | bool | `false` | Run preflight checks on startup |

To switch to Podman, change `type: docker` to `type: podman`.
Or use the toggle in Settings (`F2`) for a one-click switch.

### `exec`

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `shell` | string | `/bin/bash` | Shell used when opening interactive container exec (`e`) |

All Configurable shells: `/bin/bash`, `/bin/sh`, `/bin/zsh`, `/bin/ash`

---