# Overview

While AppBoxes and NX AppHub CLI offer a flexible, user-centric application management system, there are inherent conceptual limitations based on our design goals.

## 1. AppBox trade-offs due to their rootless model, and "Why not just 'fix it' with root?" 

While it is technically possible to package window managers (like Openbox) or even desktop shells (like Plasma) into an AppBox, proper session integration presents major limitations.

1) NX AppHub CLI's and, by extension, AppBox's philosophy explicitly avoids requiring root privileges or modifying the immutable base system.

This decision reinforces Nitrux's system philosophy of:

- **Immutability**: No modification of system files.
- **Simplicity**: Clear boundaries between system and user space.
- **User autonomy**: AppBoxes are always installable, removable, and portable per user.

_Why not just "fix it" with root?_

2) Desktop shells and window managers typically require session definition files (e.g., `/usr/share/xsessions/` or `/usr/share/wayland-sessions/`) to integrate into the system login manager (such as SDDM or GDM). These session files must reside in privileged, root-owned system directories without a standardized user-space equivalent.

Since NX AppHub CLI and AppBoxes strictly operate without requiring root access or modifying the immutable root filesystem, session file installation is impossible within this model.

> _The issue isn't technical feasibility; it's philosophical and design coherence._

## 2. An AppBox is for applications, not for system services

AppBoxes are designed strictly for user applications, not for system components.

They are not intended for—and cannot cleanly replace—essential system software such as:

- Init systems (e.g., OpenRC, systemd)
- Login managers (e.g., SDDM, GDM)
- Core daemons (e.g., NetworkManager, dbus-daemon)
- Critical services (e.g., cron, udev, elogind)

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
| Installing databases, LAMP stacks, etc.      | ✖ → Better suited to containers |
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
