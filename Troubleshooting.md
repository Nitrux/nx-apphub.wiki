# Introduction

This page provides solutions and diagnostic steps for common issues encountered when using NX AppHub CLI. 

Whether you're experiencing build failures, missing dependencies in your AppImages, or problems with PPA integration, this guide will help you identify and resolve the most frequent errors. 

For best results, always ensure you're using the latest version of the tool and your YAML configuration follows the correct schema.

## 1. Build Errors

### 1.1 Error: Package <name> could not be found in any repository

* Cause: 
    * The package is either misspelled, not available in the listed `distrorepo`, or located in a component (like `universe`) that wasn’t specified.

* Fix:
    * Double-check the spelling of the package name in `deps`.
    * If using Ubuntu, add missing components:

```
components: [main, universe]
```

Use tools like `apt search` or explore package mirrors manually.

## 2. PPA Issues

### 2.1 Error: Invalid PPA format: <value>. Expected format: <user>/<ppa-name>

* Cause: 
    * The PPA string is incorrectly formatted.

* Fix: 
    * Use `ppa: user/ppa-name`, not a URL or shorthand.

### 2.2 Error: Unknown repo ID <id> for package <name>

* Cause:
    * A dependency references a PPA `id` that’s not defined.

* Fix:
    * Define the PPA in `distrorepo.ppas` with a matching `id`.

## 3. Runtime Missing Libraries

### 3.1 Problem: AppImage launches with missing .so errors

* Symptom:

```
error while loading shared libraries: libXYZ.so: cannot open shared object file: No such file or directory
```

* Cause:
    * Missing runtime shared libraries inside the AppImage.

* Solution:
    * Run the AppImage through `check_missing_libs.py` to detect missing .so files. Add the corresponding packages to the deps list in your YAML file.

```
python3 check_missing_libs.py --appdir squashfs-root/
```

## 4. YAML Validation & Schema Errors

### 4.1 Error: 'distrorepo' must be a list or object

* Symptom:
    * AppImage fails to build due to wrong YAML syntax.

* Solution:
    * Ensure your YAML has the correct structure. For example:

```
distrorepo:
  base:
    - distro: ubuntu
      release: oracular
      arch: amd64
```
