# Overview

NX AppHub CLI is a lightweight command-line tool for managing and building applications in Nitrux. It fetches YAML-based app definitions from a curated Git repository, builds the required AppImages locally using `.deb` packages, and handles installation, updates, and removal—all without touching your system files or requiring APT or `dpkg`.

Each application is self-contained and built on demand, giving users full visibility and control over what's included. NX AppHub CLI also supports manual builds to define and install your applications, not just those curated in the official repo.

## 1. Key Features

* Build AppImages locally from curated or custom YAML definitions—no containers or compiling required.
* No root needed—installs apps in your user directory without touching the base system.
* Git-based app repository with simple sync/reset functionality.
* Optional integrity checks to detect missing shared libraries.
* Supports updates, rollbacks, and manual builds for full control.
* Cleans up after itself to keep your system tidy.

NX AppHub CLI isn't a traditional package manager or an AppImage runtime—it's a purpose-built tool for fast, clean, and reliable management of AppImages on Nitrux.

***

## 2. What is NX AppHub CLI?

- **A lightweight application manager** for Nitrux that builds, installs, updates, downgrades and removes AppImages using a Git-based system that fetches application definitions from a curated repository, ensuring consistency and quality.
  * These definitions are YAML files, one per app, stored in `~/.local/share/nx-apphub-cli/apps/`.
  * No actual `.deb` or `.AppImage` files are stored in Git. NX AppHub CLI builds the AppImages locally.
- **A fully automated AppImage builder** that takes care of the entire process—from fetching Debian packages via metadata defined in YAML files to assembling complete AppImages locally, without requiring manual intervention.
- **A simple, flexible tool that prioritizes ease of use over complexity**. It supports manual builds from user-provided YAML definitions, includes built-in backup handling for safe rollbacks, and maintains application integrity without complicated configuration.

## 3. What isn't NX AppHub CLI?

- **A traditional package manager**. Using a YAML definition, it parses and downloads `.deb` packages directly using APT-style metadata and mirrors, bypassing and not requiring APT or `dpkg` to function; it's best thought of as "a builder and installer for portable applications—more like Homebrew meets AppImage—not APT for AppImages."  For example, unlike traditional package managers, it doesn't interact with a system-wide package database, doesn't require root, and doesn't modify the root filesystem.
- **An AppImage integration environment**. Unlike Flatpak, which includes runtime management, sandboxing, and full desktop integration, NX AppHub CLI focuses solely on building and managing AppImages with a lightweight, straightforward approach—without imposing a full runtime or environment. For integration, we use [NX AppHub Daemon](https://github.com/Nitrux/nx-apphubd).
- **A closed or proprietary ecosystem or a cross-distro utility**. While NX AppHub CLI is designed specifically for Nitrux and doesn't aim for compatibility with other distributions (even if AppImages themselves do), it remains fully open-source. Users can manually build applications from their own YAML definitions, and we have licensed both the utility and its curated app definitions under a 100% FOSS license. PRs are welcome.
- **Not a container, runtime, VM hypervisor, Live USB creator, Linux distro, desktop environment, emulator, abstraction layer, or—for the record—proprietary software.**
> **Note**: We don't know why anyone would think that, but one can never know, so let's clarify that.
