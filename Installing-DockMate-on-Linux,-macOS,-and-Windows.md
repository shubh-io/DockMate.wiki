# Installing DockMate

DockMate is a lightweight Docker & Podman TUI for Linux and macOS. 
Windows users can run it via WSL.

## Requirements
- Docker or Podman installed and running
- Linux, macOS, or Windows (via WSL)

---

## Linux & macOS

### Homebrew (Recommended)
The easiest way to install and keep DockMate updated.
```bash
brew install shubh-io/tap/dockmate
```

### Quick Install Script
One-liner for Linux and macOS:
```bash
curl -fsSL https://raw.githubusercontent.com/shubh-io/DockMate/main/install.sh | sh
```

### User-local Installation
If you lack `sudo` access or prefer local bins:
```bash
curl -fsSL https://raw.githubusercontent.com/shubh-io/DockMate/main/install.sh | INSTALL_DIR=$HOME/.local/bin sh
```

Make sure `$HOME/.local/bin` is in your PATH.

### Build from Source
Requires Go 1.24+:
```bash
git clone 'https://github.com/shubh-io/DockMate'
cd DockMate
go build -o dockmate
sudo mv dockmate /usr/local/bin/
```

### Verifying Downloads
All releases include SHA256 checksums:
```bash
curl -fsSL -o dockmate https://.../dockmate-linux-amd64
curl -fsSL -o dockmate.sha256 https://.../dockmate-linux-amd64.sha256
sha256sum -c dockmate.sha256
```

**After installation, run:**
```bash
dockmate
```

---

## Windows (via WSL)

DockMate does not have a native Windows binary.
The recommended way is to use WSL2 (Windows Subsystem for Linux).

**1. Install WSL2** if you haven't already:
```bash
wsl --install
wsl --set-default-version 2
```
This installs Ubuntu by default. Restart if prompted.

> Already have WSL1? Upgrade to WSL2 with:
> ```bash
> wsl --set-version Ubuntu 2
> ```

**2. Install Docker inside WSL2** or use Docker Desktop with the WSL2 backend enabled.

**3. Install DockMate inside WSL2** using the quick install script:
```bash
curl -fsSL https://raw.githubusercontent.com/shubh-io/DockMate/main/install.sh | sh
```

**4. Run it:**
```bash
dockmate
```

> WSL2 is strongly recommended over WSL1 for Docker compatibility.

---

## Updating DockMate

| Method | Command |
| :--- | :--- |
| **Homebrew** | `brew upgrade shubh-io/tap/dockmate` |
| **Built-in updater** | `dockmate update` |

### Update not sticking?
If `dockmate update` reports success but the version doesn't change, 
force-replace the binary by re-running the installer:
```bash
# curl
curl -fsSL https://raw.githubusercontent.com/shubh-io/DockMate/main/install.sh | sh

# wget
wget -qO- https://raw.githubusercontent.com/shubh-io/DockMate/main/install.sh | sh
```

Custom directory users must specify the path again:
```bash
curl -fsSL https://raw.githubusercontent.com/shubh-io/DockMate/main/install.sh | INSTALL_DIR="$HOME/.local/bin" sh
```

---
