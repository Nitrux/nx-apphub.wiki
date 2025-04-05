# Overview

NX AppHub CLI simplifies application management in Nitrux using AppImages as the primary application format. 

Instead of relying on traditional package managers, it fetches application definitions from a Git repository and builds AppImages locally.

With built-in backup and restore functionality, NX AppHub CLI ensures that applications remain portable, self-contained, and easy to manage.

The tool follows a minimal and repository-driven approach, meaning that curated applications are available, ensuring quality control and consistency.

**Key Features**:

- Manage applications with ease and without root permissions.
- Git-based repository to fetch curated application definitions.
- Backup and restore mechanisms to maintain application integrity.

NX AppHub CLI provides a flexible, efficient, and reproducible way to manage applications, making it an essential tool for Nitrux users who prefer self-contained AppImage-based application management.

***

## 1. What is NX AppHub CLI?

- **A lightweight application manager** for Nitrux that builds, installs, updates, and removes AppImages using a Git-based system that fetches application definitions from a curated repository, ensuring consistency and quality.
  * These definitions are YAML files, one per app.
  * The CLI fetches these to `~/.local/share/nx-apphub-cli/apps/`.
  * No actual `.deb` or `.AppImage` files are stored in Git — it builds them locally.
- **A fully automated AppImage builder** that handles the entire process of fetching Debian packages from the specified repositories in the YAML definition to construct AppImages.
- **A flexible tool that prioritizes simplicity**, enabling users to manage applications without complex configurations. It includes a backup-aware system that maintains application integrity, safe rollbacks, and manual builds from user-provided YAML definitions.

## 2. What isn't NX AppHub CLI?

- **A traditional package manager**. It parses and downloads `.deb` packages directly using APT-style metadata and mirrors, bypassing traditional tools and not requiring APT or `dpkg` to function.
- **An AppImage integration daemon**. Unlike Flatpak, which provides an entire environment with runtime management, sandboxing, and desktop integration, NX AppHub CLI is a simpler approach to building AppImages and adding package management-like functionality.
- **A closed or proprietary ecosystem**. While NX AppHub CLI primarily relies on curated applications, it also allows users to build applications manually. 
  * We have licensed this utility and its YAML files under a 100% FOSS license.
- **A utility for multiple distributions**. NX AppHub CLI is designed specifically for Nitrux and does not aim for cross-distro compatibility, even if that's the stated goal of AppImages. PRs are welcome, though.
- **A container, container runtime, container engine, virtual machine hypervisor, Live USB creator, Linux distribution, desktop environment, or "proprietary software."**
> **Note**: We don't know why anyone would think that, but one can never know, so let's clarify that.