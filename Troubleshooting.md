# Introduction

This page provides solutions and diagnostic steps for common issues encountered when using NX AppHub CLI. 

Whether you're experiencing build failures, missing dependencies in your AppImages, or problems with PPA integration, this guide will help you identify and resolve the most frequent errors. 

For best results, please ensure you're using the latest version of the tool and that your YAML configuration follows the correct schema.

## 1. Build Errors

### 1.1 Error: Package `<name>` could not be found in any repository

* Cause: 
    * The package is either misspelled, unavailable in the listed `distrorepo`, or in a component (like `universe`) the user didn't specify.

* Fix:
    * Double-check the spelling of the package name in `deps`.
    * If using Ubuntu, add missing components:

```
components: [main, universe]
```

Use tools like `apt search` in a Distrobox container (see our tutorial on [how to use Distrobox](https://nxos.org/tutorial/how-to-use-distrobox-in-nitrux/)) or explore package mirrors manually.

- [Debian Packages](https://www.debian.org/distrib/packages)
- [Ubuntu Packages Search](https://packages.ubuntu.com/)
- [Devuan Package Information](https://pkginfo.devuan.org/)


## 2. PPA Issues

### 2.1 Error: Invalid PPA format: `<value>`. Expected format: `<user>/<ppa-name>`

* Cause: 
    * The PPA string is incorrectly formatted.

* Fix: 
    * Use `ppa: user/ppa-name`, not a URL or shorthand.

### 2.2 Error: Unknown repo ID `<id>` for package <name>

* Cause:
    * A dependency references a PPA `id` that's not defined.

* Fix:
    * Define the PPA in `distrorepo.ppas` with a matching `id`.

## 3. Runtime Missing Libraries

NX AppHub CLI includes a linter that scans an extracted AppImage directory (like `squashfs-root/)` and:

* Detects missing shared libraries (i.e., those that would break the app at runtime).

It will:

* Normalize the path to detect `squashfs-root`
* Walk through all ELF binaries and `.so` files
* Find any libraries reported by `ldd` as `=> not found`

### 3.1 Problem: AppImage launches with missing `.so` errors

* Symptom:

```
error while loading shared libraries: libXYZ.so: cannot open shared object file: No such file or directory
```

* Cause:
    * Missing runtime shared libraries inside the AppImage.

* Solution:
    * Run `nx-apphub-cli` using the `--appdir-lint` option in the `build` command to find the missing shared libraries.
        * Use tools like `apt search` in a Distrobox container (see our tutorial on [how to use Distrobox](https://nxos.org/tutorial/how-to-use-distrobox-in-nitrux/)) or explore package mirrors manually to find the package providing the missing library.
            - [Debian Packages](https://www.debian.org/distrib/packages)
            - [Ubuntu Packages Search](https://packages.ubuntu.com/)
            - [Devuan Package Information](https://pkginfo.devuan.org/)


```
nx-apphub-cli build app.yml --appdir-lint squashfs-root/
```

## 4. YAML Validation & Schema Errors

### 4.1 Error: `distrorepo` must be a list or object

* Symptom:
    * AppImage fails to build due to the wrong YAML syntax.

* Solution:
    * Ensure your YAML has the correct structure. For example:

```
  distrorepo:
    base:
      - distro: ubuntu
        release: oracular
        arch: amd64
        components: [main, universe]
    ppas:
      - id: inkscape-dev
        ppa: inkscape.dev/stable
        distro: ubuntu
        release: oracular
        arch: amd64
```

```
  distrorepo:
    - distro: debian
      release: testing
      arch: amd64
```

## 5. Testing Process

To include a YAML file in the curated central Git-based repository [NX AppHub Apps](https://github.com/Nitrux/nx-apphub-apps), it's a top priority that the resulting AppImage works in Nitrux so that once installed through `nx-apphub-cli`, we can consider it an AppBox. 

Nonetheless, we respect that some users rightfully expect these AppImages to also work in other distributions. Below is our recommended process to test their portability.

### 5.1 Ensuring AppImage Portability

Create a container of another distribution using Distrobox (see our tutorial on [how to use Distrobox](https://nxos.org/tutorial/how-to-use-distrobox-in-nitrux/)) and run the AppImage in that container.

For example, use Arch Linux and Fedora to test the AppImage:

1. Create both containers.

```
distrobox create -n arch-dbox -i quay.io/toolbx/arch-toolbox:latest
distrobox create -n fedora-dbox -i registry.fedoraproject.org/fedora-toolbox:latest
```

2. Create a work directory, i.e., `~/Build/nx-apphub` and switch to it.

```
mkdir -p ~/Build/nx-apphub && ~/Build/nx-apphub
```

3. On separate tabs, enter each container.

```
[Tab #1] distrobox enter arch-dbox
[Tab #2] distrobox enter fedora-dbox
```

4. Install the required dependencies to run AppImages.
    * _♦ Information: Refer to each distribution's package index or search tools to find the correct FUSE packages._

```
For Arch Linux: 
    - sudo pacman -S fuse2 fuse3

For Fedora:
    - sudo dnf install fuse fuse3 fuse-libs
```

4. Generate a YAML file, see [1.2 Generating a template YAML to build an AppImage](https://github.com/Nitrux/nx-apphub/wiki/YAML-Configuration-Syntax#12-generating-a-template-yaml-to-build-an-appimage) and build it, see [1.3 Building an AppImage to validate a YAML file](https://github.com/Nitrux/nx-apphub/wiki/YAML-Configuration-Syntax#13-building-an-appimage-to-validate-a-yaml-file).

5. Once NX AppHub CLI builds an AppImage, simply run the AppImage within the container.
    * For finding missing libraries, see [3.1 Problem: AppImage launches with missing .so errors](https://github.com/Nitrux/nx-apphub/wiki/Troubleshooting#31-problem-appimage-launches-with-missing-so-errors).

```
./my-application-1.0.1-x86_64.AppImage
```

6. Repeat steps 4 and 5 until the AppImage launches in the containers.