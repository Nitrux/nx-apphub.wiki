# Overview

While AppBoxes and NX AppHub CLI offer a flexible, user-centric application management system, there are inherent conceptual limitations based on our design goals.

## 1. Trade-offs and design limitations under a rootless model: Desktops in an AppBox?

While it's technically possible to package standalone window managers (like Blackbox (X11), Openbox (X11), Sway (Wayland), or Hyprland (Wayland), etcetera) or even full desktop environments (like Plasma with KWin or GNOME with Mutter) into AppBoxes, session-based integration presents clear limitations for both.

Still, they are now better defined rather than categorically excluded.

AppBoxes as defined in [FAQ → 2. Are AppBoxes the same as AppImages?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#2-are-appboxes-the-same-as-appimages) are built around these principles:

- **Rootless operation**: AppBoxes are built and managed entirely in user space without requiring elevated privileges at any stage—installation, update, or removal.
- **Immutable system integrity**: AppBoxes never write to or depend on modifying the base system. They respect the read-only nature of Nitrux's root filesystem and avoid tampering with system directories like `/usr `or `/etc`.
- **Predictable lifecycle**: Every AppBox is registered, tracked, and updated via the NX AppHub CLI. This ensures consistent management and avoids the fragmented behavior of ad-hoc AppImage deployment.
- **Built from curated packages**: AppBoxes are constructed from trusted prebuilt `.deb` packages using a formal YAML specification, not improvised staging or source builds.
- **Isolated execution**: AppBoxes are default sandboxed using Bubblewrap or Firejail to limit their access to system resources.

While AppBoxes' design philosophy supports a wide range of user-level software, one specific category presents a unique challenge: **window managers** and **desktop environments**.

Most applications integrate cleanly into user space and can be safely sandboxed. However, standalone window managers and desktop environments (e.g., desktop shell+window manager) operate differently; they interact deeply with display servers, control input/output, and often must run outside of sandbox environments to function correctly.

Additionally, session-based integration (e.g., for login managers like SDDM) requires placing `.desktop` files in privileged system directories such as `/usr/share/xsessions` or `/usr/share/wayland-sessions`; NX AppHub CLI and its integration daemon do not and will never write to these directories during the integration process of an AppBox.

> _Why not just "fix it" with root?_
>
> _Because doing so would break the foundation NX AppHub CLI is built on: rootless, user-controlled, immutable application management_.

To accommodate this edge case without compromising the system design, NX AppHub CLI introduces a special integration mode, see [YAML Configuration Syntax → 1.2 Integration Configuration](https://github.com/Nitrux/nx-apphub/wiki/YAML-Configuration-Syntax#12-integration-configuration).

However, **users must manually install the session launcher** into the appropriate system directory if they want their login manager to detect the standalone window manager or desktop environment session, for example, using these templates and placing them in either `/usr/share/xsessions` or `/usr/share/wayland-sessions`:

### 1.1 Example #1 - Template session launcher for Wayland

```
[Desktop Entry]
Name=<Display name>
Comment=<Small description>
Exec=<Path to Appbox>
Type=Application
```

### 1.2 Example #2 - Template session launcher for X11

```
[Desktop Entry]
Name=<Display name>
Comment=<Small description>
Exec=<Path to Appbox>
TryExec=<Path to Appbox>
Type=Application
```

This is the only exception to AppBoxes being sandboxed by default, and it exists solely to support the niche case of packaging this software.

> _The issue isn't technical feasibility; it's philosophical and design coherence; it's a deliberate safeguard to preserve a clean separation of system and user space._

## 2. An AppBox is for applications, not for system services

AppBoxes are designed strictly for user applications, not for system components.

They are not intended for—and cannot cleanly replace—essential system software such as:

- Init systems (e.g., OpenRC, systemd)
- Login managers (e.g., SDDM, GDM)
- Core daemons (e.g., NetworkManager, dbus-daemon)
- Critical services (e.g., cron, udev, elogind)
- Kernel-integrated hypervisors (e.g., VirtualBox, VMware)

| Scope                                        | Purpose        |
|----------------------------------------------|----------------|
| GUI applications (e.g., Inkscape, Firefox)   | ✓              |
| Full desktop environments (e.g., Plasma)     | ✓              |
| CLI tools and utilities                      | ✓              |
| Immutable, portable packaging                | ✓              |
| Reproducible builds with versioning          | ✓              |
| Rootless app execution                       | ✓              |
| Sandboxed app launches (Firejail, bwrap)     | ✓              |
| Offline-compatible app deployment            | ✓              |
| Apps needing host integration (themes, icons)| ✓              |
| QEMU-based virtualization tools (non-root)   | ✓              |
| Installing databases, LAMP stacks, etc.      | ✖ → Better suited to containers |
| Kernel-dependent hypervisors (VirtualBox, VMware) | ✖         |
| System daemons or socket-activated services  | ✖              |
| Multi-user or shared environment deployments | ✖              |
| Dev toolchains or mutable environments       | ✖ → Better suited to containers |
| Apps requiring persistent background state   | ✖ → AppBox does not manage long-running or stateful services internally |
| System-level package management              | ✖              |


Why this matters:

- **Security**: No root permissions required to install, run, or manage AppBoxes.
- **Simplicity**: No entanglement with system-wide package managers or services.
- **Reliability**: Avoid breaking system-critical functionality by keeping it separate.

**TL;DR:**

AppBoxes are for apps you launch as a user, not services that boot your system.
