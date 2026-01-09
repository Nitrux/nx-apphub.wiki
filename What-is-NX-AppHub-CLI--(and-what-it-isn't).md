# Overview

NX AppHub CLI is a lightweight command-line tool for managing and building applications in Nitrux. It fetches YAML-based app definitions from a curated Git repository, builds the requested application locally using `.deb` packages, and handles installation, updates, and removal—all without touching your system files or requiring APT or `dpkg`.

Each application is self-contained and built on demand, giving users full visibility and control over what's included. NX AppHub CLI also supports manual builds to define and install your applications, not just those curated in the official repository.

## 1. Key Features

* Build and manage AppBoxes (Nitrux-native application bundles based on the AppImage format) locally from curated or custom YAML definitions; no containers or compiling required.
* No root needed—installs apps in your user directory without touching the base system.
* Uses declarative YAML definitions from Git-based app repository ([NX AppHub Apps](https://github.com/Nitrux/nx-apphub-apps)).
* Optional integrity checks to detect missing shared libraries in AppBoxes.
* Supports updates, rollbacks, and manual builds for full control.
* Cleans up after itself to keep your system tidy.

NX AppHub CLI isn't a traditional package manager or an AppImage runtime; it's a purpose-built tool for fast, clean, and reliable building and managing AppBoxes: Nitrux-native application bundles based on the AppImage format.

***

## 2. What is NX AppHub CLI?

- **A lightweight application manager** for Nitrux that builds, installs, updates, downgrades, and removes AppBoxes using a Git-based system that fetches application definitions from a curated Git repository using YAML files, ensuring consistency and quality.

  * These definitions are YAML files, one per app, stored in `~/.local/share/nx-apphub-cli/apps/`.
  * No actual `.deb`, `.AppImage`, or `.AppBox` files are stored in Git.

- **A fully automated builder** that handles the entire process—from fetching Debian packages via metadata defined in YAML files to assembling complete files locally, without requiring manual intervention.

  * NX AppHub CLI builds AppBoxes: Nitrux-native application bundles based on the AppImage format. While they utilize this format, these files differ in key ways from conventional AppImages; see [1. Why are the files called AppBoxes?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#1-why-are-the-files-called-appboxes), [2. Are AppBoxes the same as AppImages?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#2-are-appboxes-the-same-as-appimages), and [3. Do AppBoxes follow the official AppImage specification?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#3-do-appboxes-follow-the-official-appimage-specification).

- **A simple, flexible tool that prioritizes ease of use over complexity**. It supports manual builds from user-provided YAML definitions, includes built-in backup handling for safe rollbacks, and maintains application integrity without complicated configuration.

## 3. What isn't NX AppHub CLI?

- **A traditional package manager**. Using a YAML definition, it parses and downloads `.deb` packages directly using APT-style metadata and mirrors, bypassing and not requiring APT or `dpkg` to function; it's best thought of as *"a builder and installer for self-contained applications—more like Homebrew meets AppImage—not APT for AppImages."*

  * Unlike traditional package managers, it doesn't interact with a system-wide package database, doesn't require root, and doesn't modify the root filesystem.
  * It does not perform runtime dependency management since we designed it for AppBoxes (AppImages). Any dependencies are resolved during the build process using the YAML definition and bundled into the final AppBox.

- **An AppImage runtime and integration environment**. Unlike Flatpak, which includes runtime management, sandboxing, and full desktop integration, NX AppHub CLI focuses solely on building and managing AppBoxes (Nitrux-native application bundles) with a lightweight, straightforward approach, without imposing a full runtime or environment.

  * For desktop integration, we use [NX AppHub Daemon](https://github.com/Nitrux/nx-apphubd).

- **A closed or proprietary ecosystem or a cross-distro utility**. While NX AppHub CLI is designed specifically for Nitrux and doesn't aim for compatibility with other distributions (even if AppImages themselves do), it remains fully open-source. Users can manually build applications from their own YAML definitions, and we have licensed both the utility and its curated app definitions under a 100% FOSS license. PRs are welcome.

- **Not a container, runtime, VM hypervisor, Live USB creator, Linux distro, desktop environment, emulator, abstraction layer, or—for the record—proprietary software.**
> [!NOTE]
> We don't know why anyone would think that, but one can never know, so let's clarify that.
