# Termux (Android) Setup

Prime Agent runs on Android via [Termux](https://termux.dev/), a terminal emulator and Linux environment for Android.

## Quick Start

### 1. Install Apps
Install from **GitHub** or **F-Droid** (not Google Play):
- [Termux](https://github.com/termux/termux-app)
- [Termux:API](https://github.com/termux/termux-api)

### 2. Automatic Setup (Copy & Paste)

```bash
pkg update && pkg upgrade && pkg install -y nodejs termux-api git && git clone https://github.com/PrimeIntellect-ai/prime-agent.git && cd prime-agent && npm ci && ./prime-agent.sh
```

That's it. Everything else runs automatically.

## First Time Only

If clipboard or storage doesn't work, run once:

```bash
termux-setup-storage
```

Then restart Prime Agent.

## Common Commands

| Feature | Command |
|---------|---------|
| **Clipboard (copy)** | `termux-clipboard-set "text"` |
| **Clipboard (paste)** | `termux-clipboard-get` |
| **Open URL** | `termux-open-url "https://example.com"` |
| **Open file** | `termux-open file.pdf` |
| **Notifications** | `termux-notification -t "Title" -c "Message"` |
| **Device info** | `termux-battery-status` |

## Limitations

- ❌ Image clipboard (`ctrl+v` paste) — text only
- ❌ Native binaries — skipped on ARM64 (optional dependencies)
- ⚠️ Storage access — requires `termux-setup-storage` once

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Clipboard not working | Both Termux + Termux:API must be installed from GitHub/F-Droid |
| Storage permission denied | Run `termux-setup-storage` |
| npm fails | Run `npm cache clean --force` |
| Termux:API commands fail | Install: `pkg install termux-api` |

## Project Instructions (Optional)

Create `~/.prime/agent/AGENTS.md` to customize behavior:

```markdown
# Agent Environment: Termux on Android

- Home: `/data/data/com.termux/files/home`
- Shared storage: `/storage/emulated/0`
- Text clipboard only (no images)
```

That's all. Sessions auto-save to `~/.prime/agent/sessions/`.
