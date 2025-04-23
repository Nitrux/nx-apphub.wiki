# Overview

NX AppHub CLI is a lightweight, user-focused application manager built for Nitrux. It fetches YAML-based app definitions from a curated Git repository, builds the required AppImages locally using `.deb` packages, and handles installation, updates, and removal—all without touching your system files or requiring APT or `dpkg`.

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
  * No actual `.deb` or `.AppImage` files are stored in Git—it builds them locally.
- **A fully automated AppImage builder** that takes care of the entire process—from fetching Debian packages via metadata defined in YAML files to assembling complete AppImages locally, without requiring manual intervention.
- **A simple, flexible tool that prioritizes ease of use over complexity**. It supports manual builds from user-provided YAML definitions, includes built-in backup handling for safe rollbacks, and maintains application integrity without complicated configuration.

## 3. What isn't NX AppHub CLI?

- **A traditional package manager**. Using a YAML definition, it parses and downloads `.deb` packages directly using APT-style metadata and mirrors, bypassing and not requiring APT or `dpkg` to function; it's best thought of as "a builder and installer for portable applications—more like Homebrew meets AppImage—not APT for AppImages."  For example, unlike traditional package managers, it doesn't interact with a system-wide package database, doesn't require root, and doesn't modify the root filesystem.
- **An AppImage integration environment**. Unlike Flatpak, which includes runtime management, sandboxing, and full desktop integration, NX AppHub CLI focuses solely on building and managing AppImages with a lightweight, straightforward approach—without imposing a full runtime or environment. For integration, we use [NX AppHub Daemon](https://github.com/Nitrux/nx-apphubd).
- **A closed or proprietary ecosystem or a cross-distro utility**. While NX AppHub CLI is designed specifically for Nitrux and doesn't aim for compatibility with other distributions (even if AppImages themselves do), it remains fully open-source. Users can manually build applications from their own YAML definitions, and we have licensed both the utility and its curated app definitions under a 100% FOSS license. PRs are welcome.
- **Not a container, runtime, VM hypervisor, Live USB creator, Linux distro, desktop environment, emulator, abstraction layer, or—for the record—proprietary software.**
> **Note**: We don't know why anyone would think that, but one can never know, so let's clarify that.

***

## 4. How does NX AppHub CLI compare to other AppImage management tools?

NX AppHub CLI is not "just" an "AppImage manager." Unlike tools that aim to aggregate or launch existing upstream AppImages, it focuses on building structured, reproducible application bundles tailored to prioritizing Nitrux. 

It treats AppImages as a format for distributing declaratively built applications.

For example, to clarify how this differs from other general-purpose tools such as the independent community-developed ["AM" Application Manager by ivan-hc](https://github.com/ivan-hc/AM), here's a side-by-side comparison:

| Feature | **NX AppHub CLI** | **AM / AppMan** |
|--------|-------------------|-----------------|
| **Primary Goal** | Build and manage AppBoxes (Nitrux-first AppImages) | Manage existing AppImages and extracted binaries and portable programs (e.g., tarballs, static or bundled binaries) |
| **Source of Applications** | Curated YAML files defining `.deb`-based builds fetched from central Git-based repository | Centralized shell script database for downloading prebuilt binaries |
| **AppImage Origin** | Built locally from prebuilt `.deb` packages | Downloaded directly from upstream or external repositories |
| **Format Philosophy** | Uses AppImage as a delivery mechanism for Nitrux integration | Treats AppImage as a general-purpose package format |
| **Package Manager Analogy** | More like Homebrew for Nitrux using AppImages | More like APT for AppImages |
| **System Modifications** | No root required, doesn't alter system files | Can operate system-wide or locally, may use root via `sudo` |
| **Build Reproducibility** | Declarative, fully rebuildable from YAML | Depends on external binary availability and scripts |
| **Focus Distribution** | **Only** Nitrux | Generic, cross-distro compatibility |
| **Integration Scope** | Integration is handled by [NX AppHub Daemon](https://github.com/Nitrux/nx-apphubd) | Any AppImage or script-managed binary, with `.desktop` and icons |
| **Update Handling** | No AppImageUpdate metadata; CLI handles updates | Uses `zsync`, version files, or script-defined updaters |
| **File Structure Consistency** | Consistent AppDir layout from `.deb` staging | Varies based on upstream sources or script behavior |
| **Database Structure** | Git-based YAML definitions | AUR inspired shell scripts in a large app list |
| **User Customization** | Users can define new YAMLs for Nitrux | Users can define new install scripts or extend the DB |
| **Design Philosophy** | Focused integration, minimal surface, no feature creep | Broad-scope utility for managing all types of extracted binaries and portable programs (e.g., tarballs, static or bundled binaries) |
| **Portability Emphasis** | Nitrux-first, portability optional | Upstream-first, portability central |

***

NX AppHub CLI is part of a broader, modular system **vertically integrated with the Nitrux workflow**. Its role is specific: to build and manage AppBoxes—self-contained applications tailored for Nitrux—from curated YAML definitions fetched from a central Git repository.

By contrast, utilities such as AM/AppMan are general-purpose tools that aggregate and manage various third-party AppImages and portable programs (e.g., tarballs, static or bundled binaries) from upstream sources, focusing on broad compatibility and decentralized contribution.

**TL;DR**

The difference isn't just technical—it's architectural. NX AppHub CLI aims to redefine the management of portable apps in a Nitrux-first context. The two tools are diametrically different in both purpose and philosophy.
