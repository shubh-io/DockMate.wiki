## DockMate vs Lazydocker

Both tools manage Docker containers from the terminal, but they target 
different workflows and philosophies. This page helps you pick the right one.

| Feature | DockMate | LazyDocker |
| :--- | :--- | :--- |
| **Philosophy** | ⚡ **Speed & Simplicity** | 🧰 Feature-rich Power User |
| **Engine Support** | ✅ **Docker + Podman (Native)** | ⚠️ Docker (Podman via workaround) |
| **Performance** | 🚀 **Instant (<2s) / Minimal Deps** | 🐢 Variable / Heavy Deps |
| **Tech Stack** | 🆕 **Bubble Tea (Active)** | 👴 gocui (maintenance mode) |
| **Maintenance** | 🔄 **Built-in (`dockmate update`)** | ❌ Manual updates |
| **Input & UI** | ⌨️ **Keyboard-only / Text-based** | 🖱️ Mouse + Key / ASCII Graphs |
| **Scope** | 🎯 **Containers & Compose** | 📦 Containers + Images + Layers |

### Choose DockMate if you:
- Want a fast, "install and go" tool with a modern TUI
- Need native Podman support out of the box
- Prefer `htop`-style simplicity over complex dashboards
- Work heavily with Docker Compose projects

### Choose Lazydocker if you:
- Want a comprehensive dashboard covering images, volumes, and networks
- Don't need Podman support
- Prefer mouse-driven navigation with ASCII metric graphs
- Need deep container inspection and layer browsing

---

Either way, both are open source and free - give DockMate a shot in 30 seconds with the [Installation Guide](link).

## Other Alternatives
DockMate isn't for everyone. Here are other terminal-based Docker tools worth checking out:
- **[lazydocker](https://github.com/jesseduffield/lazydocker)** - feature-rich, most popular
- **[dry](https://github.com/moncho/dry)** - Docker Swarm support
- **[ctop](https://github.com/bcicen/ctop)** - minimal, metrics-focused