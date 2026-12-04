# Lzdockel

Native Emacs interface for Docker management, inspired by [lazydocker](https://github.com/jesseduffield/lazydocker).

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
  - [Keybindings](#keybindings)
- [Development](#development)
- [License](#license)

<img width="1620" height="1045" alt="image" src="https://github.com/user-attachments/assets/1649fd30-da9e-4919-999c-a9f66b69d0a6" />

<img width="1623" height="1054" alt="image" src="https://github.com/user-attachments/assets/e07ddeea-e772-4688-b7c0-5f02428523c4" />


## Features

- **Unified Dashboard**: Single `*lzdockel-dashboard*` buffer displaying **Containers**, **Images**, **Volumes**, and **Networks** in navigable sections
- **Container Management**: List containers (running sorted first), restart, stop, delete (with confirmation), view logs, inspect, and attach via `eshell` (`docker exec -it <id> /bin/sh`)
- **Image, Volume & Network Management**: List, pull (from Docker Hub, a configurable default registry, or a prompted custom registry), inspect, and delete (with confirmation) Docker images, volumes, and networks
- **Container Logs Viewer**: Dedicated `lzdockel-logs-mode` buffer with ANSI color rendering and automatic live streaming (`-f`) for running containers
- **Inspect Viewer**: Dedicated `lzdockel-inspect-mode` buffer displaying pretty-printed JSON from `docker <kind> inspect` for containers, images, volumes, and networks
- **Async Operations**: Non-blocking Docker CLI execution
- **Light & Dark Theme Support**: Adaptive faces for active sections, running/exited statuses, dimmed exited containers, and port mappings
- **Modal Editor Compatibility**: Override keymap via `emulation-mode-map-alists` so dashboard bindings take priority over modal editors such as Evil or Meow

> [!NOTE]
> The `lzdockel` dashboard does not auto-refresh or live-update; press `g` to refresh the state to the latest.

## Requirements

- Emacs >= 28.1
- Docker CLI installed and accessible in `$PATH`

## Installation

### Using `use-package` (Emacs 30+)

```elisp
(use-package lzdockel
  :vc (:url "https://github.com/tortoise10h/lzdockel"
       :rev :newest)
  :bind ("C-c d" . lzdockel))
```

### Using `straight.el`

With `straight-use-package`:

```elisp
(straight-use-package
 '(lzdockel :type git :host github :repo "tortoise10h/lzdockel"))
(require 'lzdockel)
```

Or with `use-package`:

```elisp
(use-package lzdockel
  :straight (:type git :host github :repo "tortoise10h/lzdockel")
  :bind ("C-c d" . lzdockel))
```

### Manual

Clone the repository and add it to your Emacs `load-path`:

```sh
git clone https://github.com/tortoise10h/lzdockel.git /path/to/lzdockel
```

```elisp
(add-to-list 'load-path "/path/to/lzdockel")
(require 'lzdockel)
```

## Usage

| Command | Description |
|---------|-------------|
| `M-x lzdockel` | Open the Docker management dashboard |
| `M-x lzdockel-dashboard` | Open the unified dashboard buffer (`*lzdockel-dashboard*`) |

### Configuration

By default, `p` pulls images from Docker Hub. You can configure a default registry via `lzdockel-image-default-registry`:

```elisp
;; Pull from GitHub Container Registry by default (set to nil for Docker Hub)
(setq lzdockel-image-default-registry "ghcr.io")
```

Pressing `F` prompts for a registry via `completing-read` using the human-readable aliases in `lzdockel-image-registries` (pre-configured with Docker Hub, GitHub Container Registry (GHCR), Quay.io, Amazon ECR Public, Microsoft Artifact Registry (MCR), GitLab Container Registry, Google Container Registry (GCR), and Kubernetes Registry), while still allowing you to type any custom registry URL. If `lzdockel-image-default-registry` is set and matches an entry, its alias is used as the default selection.

```elisp
;; Customize the preset registry (ALIAS . URL) alist offered by `F'
(setq lzdockel-image-registries
      '(("Docker Hub" . "docker.io")
        ("GitHub Container Registry (GHCR)" . "ghcr.io")
        ("Quay.io" . "quay.io")
        ("Company Registry" . "registry.example.com:5000")))
```

### Keybindings

Move up and down using standard Emacs navigation bindings (such as `C-n` / `C-p` or arrow keys). Navigation and dashboard keybindings also work smoothly with modal editing packages such as Evil or Meow.

#### Dashboard (`lzdockel-dashboard-mode`)

| Key | Action | Scope |
|-----|--------|-------|
| `TAB` | Move to next section | All sections |
| `S-<tab>` / `<backtab>` | Move to previous section | All sections |
| `g` | Refresh all sections | All sections |
| `p` | Pull image (uses `lzdockel-image-default-registry`, or Docker Hub when unset) | All sections |
| `F` | Select or enter a registry URL and image name, then pull | All sections |
| `P` | View live image pull log (`*lzdockel-pull-log*`) | All sections |
| `RET` / `<return>` | View container logs | Containers |
| `a` | Attach to container in `eshell` (with confirmation) | Containers |
| `r` | Restart container at point (with confirmation) | Containers |
| `s` | Stop container at point (with confirmation) | Containers |
| `i` | Inspect item at point (pretty-printed JSON) | All sections |
| `d` | Delete item at point (with confirmation) | All sections |
| `c i` | Copy item ID to kill ring | Containers, Images, Networks |
| `c n` | Copy item name to kill ring | All sections |
| `c p` | Copy open host port to kill ring | Containers |
| `q` | Quit buffer | All sections |
| `?` | Show help listing all dashboard keybindings | All sections |

#### Logs & Inspect Buffers (`lzdockel-logs-mode`, `lzdockel-inspect-mode`)

| Key | Action |
|-----|--------|
| `g` | Refresh output |
| `q` | Quit buffer |

## Development

### Quick Start

1. Edit a `lzdockel-*.el` file
2. Evaluate: `M-x eval-buffer`
3. Test: `M-x lzdockel`
4. Press `g` in the lzdockel buffer to refresh

### Byte-Compiling

```bash
emacs --batch -L . -f batch-byte-compile-if-not-done *.el
```

## License

This project is not part of GNU Emacs.
