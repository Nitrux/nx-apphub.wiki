# Introduction

This page provides solutions and diagnostic steps for common issues encountered using NX AppHub CLI. 

Whether you're experiencing build failures, missing dependencies in your AppImages, or problems with PPA integration, this guide will help you identify and resolve the most frequent errors. 

For best results, always ensure you're using the latest version of the tool and that your YAML configuration follows the correct schema.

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

Use tools like `apt search` or explore package mirrors manually.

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

`appdir-lint.py` is a tool scans an extracted AppImage directory (like `squashfs-root/)` and:

* Detects missing shared libraries (i.e., those that would break the app at runtime).* 
* Suggests Debian package names that provide those libraries.* 
* Outputs ready-to-copy YAML lines for the `deps:` list in your app's YAML file.

It will:

* Normalize the path to detect `squashfs-root`
* Walk through all ELF binaries and `.so` files
* Find any libraries reported by `ldd as => not found`
* Try to find a matching `.deb` package using Ubuntu, Debian, or Devuan Contents indexes

### 3.1 Problem: AppImage launches with missing `.so` errors

* Symptom:

```
error while loading shared libraries: libXYZ.so: cannot open shared object file: No such file or directory
```

* Cause:
    * Missing runtime shared libraries inside the AppImage.

* Solution:
    * Run the AppImage through `appdir-lint.py` to detect missing .so files. Add the corresponding packages to your YAML file's `deps` list.
        * Extract an AppImage
        * Run the tool

```
python3 appdir-lint.py squashfs-root/ --distro debian --release testing --component main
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
```
