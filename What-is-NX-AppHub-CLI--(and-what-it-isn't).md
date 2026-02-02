# Overview

NX AppHub CLI is a lightweight command-line tool for managing and building applications in Nitrux. It fetches YAML-based app definitions from a curated Git repository, builds the requested application locally using `.deb` packages, and handles installation, updates, and removal—all without touching your system files or requiring APT or `dpkg`.

Each application is self-contained and built on demand, giving users full visibility and control over what's inside. NX AppHub CLI also supports manual builds to define and install your applications, not just those curated in the official repository.

## 1. Key Features

* Build and manage AppBoxes (Nitrux-native application bundles) locally from curated or custom YAML definitions; no containers or compiling required.
* No root needed—installs apps in your user directory without touching the base system.
* Uses declarative YAML definitions from Git-based app repository ([NX AppHub Apps](https://github.com/Nitrux/nx-apphub-apps)).
* Optional integrity checks to detect missing shared libraries in AppBoxes.
* Supports updates, rollbacks, and manual builds for full control.
* Cleans up after itself to keep your system tidy.

NX AppHub CLI isn't a traditional package manager or an AppImage runtime; it's a purpose-built tool for fast, clean, and reliable building and managing AppBoxes.

***

## 2. What is NX AppHub CLI?

- **A lightweight application manager** for Nitrux that builds, installs, updates, downgrades, and removes AppBoxes using a Git-based system that fetches application definitions from a curated Git repository using YAML files, ensuring consistency and quality.

  * These definitions are YAML files, one per app, stored in `~/.local/share/nx-apphub-cli/apps/`.
  * No actual `.deb`, `.AppImage`, or `.AppBox` files are stored in Git.

- **A fully automated builder** that handles the entire process—from fetching Debian packages via metadata defined in YAML files to assembling complete files locally, without requiring manual intervention.

  * NX AppHub CLI builds **AppBoxes**. These files differ in key ways from conventional AppImages; see [1. Why are the files called AppBoxes?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#1-why-are-the-files-called-appboxes), [2. Are AppBoxes the same as AppImages?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#2-are-appboxes-the-same-as-appimages), and [3. Do AppBoxes follow the official AppImage specification?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#3-do-appboxes-follow-the-official-appimage-specification).

- **A simple, flexible tool that prioritizes ease of use over complexity**. It supports manual builds from user-provided YAML definitions, includes built-in backup handling for safe rollbacks, and maintains application integrity without complicated configuration.

## 3. What isn't NX AppHub CLI?

- **A traditional package manager**. While it consumes standard Debian packages, it completely bypasses APT and `dpkg`. It does not interact with a system-wide database, requires no root privileges, and never touches the root filesystem.

  * NX AppHub resolves dependencies declaratively at build time using a YAML definition, bundling them into the final self-contained AppBox using a YAML definition, similar to how container builders work, but optimized for desktop applications.

- **An AppImage runtime and integration environment**. Unlike Flatpak, which includes runtime management, sandboxing, and full desktop integration, NX AppHub CLI focuses solely on building and managing AppBoxes with a lightweight, straightforward approach, without imposing a full runtime or environment.

  * For desktop integration, we use [NX AppHub Daemon](https://github.com/Nitrux/nx-apphubd).

- **A closed or proprietary ecosystem or a cross-distro utility**. While NX AppHub CLI is designed specifically for Nitrux and doesn't aim for compatibility with other distributions, it remains fully open-source.

  * Users can manually build an application bundle from their own YAML definitions, and we have licensed both the utility and its curated app definitions under a 100% FOSS license.
  * We define [Contribution Workflow Guidelines](https://github.com/Nitrux/nx-apphub-apps/wiki/Contribution-Workflow-Guidelines) for those interested in adding a YAML to the NX AppHub Apps repository. PRs are welcome.

- **Not a container, runtime, VM hypervisor, Live USB creator, Linux distro, desktop environment, emulator, abstraction layer, or—for the record—proprietary software.**

> [!NOTE]
We don't know why anyone would think that, but you can never know, so let's clarify.
