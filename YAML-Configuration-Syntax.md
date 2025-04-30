# Introduction

NX AppHub CLI builds the AppImages using YAML files. 

The syntax used by NX AppHub is below; we detail each section and key for easier understanding.

## 1. Syntax description

```
YAML structure (high-level)

.
├── buildinfo
│   ├── name
│   ├── version
│   ├── binarypath
│   ├── distrorepo
│   │   ├── base
│   │   └── ppas
│   ├── deps
│   └── runtime
├── apprunconf
│   ├── exec
│   ├── setpath
│   ├── setlibpath
│   ├── envvars
│   └── prebuild_commands
├── sandbox
│   ├── type
│   ├── name
│   ├── aa_profile
│   ├── binds
│   ├── ro_binds
│   └── ...
└── integration
    ├── gui_app
    └── cli_app
```

## 1.1 Core Package Information

🔹`buildinfo`

The `buildinfo` section defines metadata and configuration for building the AppImage. This includes the application name, version, executable path, repositories, dependencies, and other relevant settings.

### 1.1.1 Supported keys for `buildinfo`

| Key          | Type           | Description                                                                                   |
|--------------|----------------|-----------------------------------------------------------------------------------------------|
| `name`       | string          | Name of the application                                                                      |
| `version`    | string          | Version of the package                                                                        |
| `binarypath` | string          | Path to the application binary inside the Debian package (e.g., `/usr/bin/nano`)              |
| `desktoppath`| string          | Path to the `.desktop` file inside the Debian package (optional, used if needed)              |
| `distrorepo` | list or object  | Either a flat list of repositories or an object with `base` and optional `ppas` sections      |
| `deps`       | list            | List of Debian package dependencies (as strings or as objects with `name` and `repo` fields) |
| `runtime`    | string          | AppImage runtime to use when packaging: `classic` (FUSE 2/SquashFS), `go` (FUSE 3/SquashFS), or `uruntime` (FUSE 3/DwarFS) |

### 1.1.2 Repository Information

🔹`distrorepo` 

The `distrorepo` key defines the list of package repositories used to retrieve dependencies for building the AppImage.

It supports a flat list of repository entries or a structured format with separate `base` and `ppas` keys.

Each entry specifies the target Linux distribution, its release codename, architecture, and (optionally) component(s) such as main or universe.

#### 1.1.2.1 Supported keys for `distrorepo` in YAML list format

| Key       | Type   | Description                                            |
|------------|--------|--------------------------------------------------------|
| `distro`  | string | Name of the distribution (`debian`, `ubuntu`, `devuan`, `kde-neon`)   |
| `release` | string | Distribution codename (`oracular`, `sid`, `stable`, etc.)   |
| `arch`    | string | Target architecture (`amd64` or `arm64`)                   |
| `components` | list  | Optional list of APT components like `main`, `universe`, `non-free`, etc. |

NX AppHub CLI supports specifying a single or multiple repositories in this section.

#### 1.1.2.2 Example #1 - Single repository

```
  distrorepo:
    - distro: debian
      release: testing
      arch: amd64
      components:
      - main
  deps:
    - libexample1
    - libexample2
```

#### 1.1.2.3 Example #2 - Multiple repositories

```
  distrorepo:
    - distro: debian
      release: stable
      arch: amd64
    - distro: ubuntu
      release: oracular
      arch: amd64
      components: [main, universe]
  deps:
    - libexample1
    - libexample2
```

#### 1.1.2.4 Supported keys for `distrorepo` in YAML object format

| Key    | Type   | Description                                                                 |
|--------|--------|-----------------------------------------------------------------------------|
| `id`   | string | A unique identifier for the PPA, referenced in `deps.repo`                 |
| `ppa`  | string | The Launchpad PPA identifier in the format `user/ppa-name`                 |
| `distro` | string | Must be `ubuntu` when using a Launchpad PPA                                |
| `release` | string | Ubuntu codename (e.g., `oracular`, `jammy`)                              |
| `arch` | string | Architecture of the PPA binaries (e.g., `amd64`)                            |

NX AppHub CLI supports using Launchpad PPAs as additional package sources.

To use a PPA, define it in the `ppas` section of `distrorepo`, and assign it an `id`. Then reference that `id` in the `repo` field for any dependency on the `deps` list.

> _Note: PPAs are only supported when `distro: ubuntu` is specified._

#### 1.1.2.5 Example #3 - Base repository and PPA repository

```
  distrorepo:
    base:
      - distro: ubuntu
        release: oracular
        arch: amd64
        components: [main, universe]
    ppas:
      - id: ppa-id
        ppa: inkscape.dev/stable
        distro: ubuntu
        release: oracular
        arch: amd64
  deps:
    - name: package-from-ppa
      repo: ppa-id
    - libexample1
    - libexample2
```

### 1.1.3 AppRun Configuration

🔹 `apprunconf`

The `apprunconf` section defines how the AppImage runtime environment is configured when the application is launched.

It controls the execution path, environment variables, binary and library paths, and optional pre-execution commands to set up the environment correctly.

| Key      | Type   | Description                                                                    |
|------------|--------|--------------------------------------------------------------------------------|
| `setpath`    | string | Set PATH environment variable inside the AppImage                              |
| `setlibpath` | string | Set LD_LIBRARY_PATH for shared libraries                                       |
| `exec`       | string | Path to the executable inside the AppImage                                     |
| `envvars`    | object | Key-value pairs of additional environment variables to set inside the AppImage |
| `prebuild_commands`    | list | Shell commands to execute during the AppImage build process after dependencies are extracted but before packaging. Useful for symlinks, cleanup, or pre-configuration. |

#### 1.1.3.1 Example #1 - AppRun configuration

```
apprunconf:
  setpath: "/usr/bin"
  setlibpath: "/usr/lib"
  exec: "/usr/bin/inkscape"
  envvars:
    ENV_VAR: "VALUE"
  prebuild_commands:
    - echo "hello world"
```

### 1.1.4 Sandbox Configuration

The `sandbox` section in the application specification YAML defines how the system isolates an AppBox at runtime. This section supports multiple sandboxing methods, including `bwrap` (Bubblewrap), `firejail` (Firejail), or `none` (no sandboxing). 


| Key              | Type            | Description                                                                 |
|------------------|-----------------|-----------------------------------------------------------------------------|
| `type`           | string          | Required. Must be `none`, `bwrap`, or `firejail` |


When generating a YAML template, as noted in [1.2 Generating a template YAML to build an AppImage](https://github.com/Nitrux/nx-apphub/wiki/YAML-Configuration-Syntax#12-generating-a-template-yaml-to-build-an-appimage), the default value for this section is `none`.

```
sandbox:
  type: none
```

#### 1.1.4.1 Bubblewrap

When using `bwrap`, you can declaratively enable fine-grained namespace isolation, filesystem restrictions, capability drops, environment control, and bind mounts. 

These are expressed as boolean flags or structured lists, allowing precise configuration of the sandbox environment.

> _⚠️ Important: Mounting host directories like /usr or /lib64 inside the sandbox may override the AppBox's bundled libraries, leading to conflicts._

> _⚠️ Important: Only mount these paths if: The AppBox requires shared libraries from the host, or you're intentionally relying on the host's dynamic linker or ABI._

| Key               | Type                  | Description                                                                |
|-------------------|-----------------------|----------------------------------------------------------------------------|
| `ro-root`         | boolean               | Mount `/` as read-only.                                                    |
| `dev`             | boolean               | Mount a new `/dev`.                                                        |
| `proc`            | boolean               | Mount a new `/proc`.                                                       |
| `tmpfs`           | boolean               | Mount a tmpfs to `/tmp`.                                                   |
| `mqueue`          | boolean               | Mount a new `/dev/mqueue`.                                                 |
| `ro-home`         | boolean               | Mount `$HOME` as read-only.                                                |
| `no-net`          | boolean               | Unshare the network namespace (no internet access).                        |
| `no-ipc`          | boolean               | Unshare the IPC namespace.                                                 |
| `no-pid`          | boolean               | Unshare the PID namespace.                                                 |
| `unshare-user`    | boolean               | Unshare the user namespace.                                                |
| `unshare-uts`     | boolean               | Unshare the UTS namespace (hostname/domain).                               |
| `unshare-cgroup`  | boolean               | Unshare the cgroup namespace.                                              |
| `new-session`     | boolean               | Start in a new login session.                                              |
| `cap-drop-all`    | boolean               | Drop all Linux capabilities.                                               |
| `die-with-parent` | boolean               | Terminate the app if its parent dies.                                      |
| `clearenv`        | boolean               | Clear all environment variables before applying `bwrap_env`.               |
| `hostname`        | string                | Set hostname inside the sandbox.                                           |
| `chdir`           | string                | Change to this directory before launching the binary.                      |
| `file-label`      | string                | SELinux file label (advanced).                                             |
| `exec-label`      | string                | SELinux execution label (advanced).                                        |
| `seccomp`         | integer               | FD for loading a seccomp profile (advanced, uncommon).                     |
| `bwrap_env`       | list of key-value dicts | Environment variables, e.g., `- HOME: "$HOME"`.                          |
| `bwrap_unset-env` | list of strings       | List of environment variables to unset.                                    |
| `cap-drop`        | list of strings       | Drop specific Linux capabilities (e.g., `CAP_SYS_ADMIN`).                  |
| `bind`            | list of strings       | Bind-mount (e.g., `/src:/dst`).                                            |
| `ro-bind`         | list of strings       | Read-only bind-mount (e.g., `/src:/dst`).                                  |
| `bind-try`        | list of strings       | Optional bind-mount (ignored if path missing).                             |
| `ro-bind-try`     | list of strings       | Optional read-only bind-mount.                                             |
| `remount-ro`      | list of strings       | Remount existing mounts as read-only (e.g., `/etc`, `/usr`).               |

#### 1.1.4.1.1 Example #1 - Sandbox configuration using Bubblewrap

```
sandbox:
  type: bwrap
  ro-root: true
  ro-home: true
  no-net: true
  tmpfs: true
  new-session: true
  hostname: sandbox
  chdir: /app
  env:
    - QT_QPA_PLATFORM: "xcb"
  unset-env:
    - WAYLAND_DISPLAY
  bind:
    - /etc/resolv.conf:/etc/resolv.conf
  ro-bind:
    - /usr/share/fonts:/usr/share/fonts
```

#### 1.1.4.2 Firejail

When set to `firejail`, the application is launched using Firejail with a default sandboxing profile. However,  **Firejail sandboxing is only supported for CLI apps**. 

> _⚠️ Important: Firejail is a SUID binary, while it enables powerful sandboxing features, it can lead to privilege escalation if exploited. Firejail is **not** inherently bad, but it's a powerful, sharp tool, and it cuts both ways, but anything using SUID root is inherently dangerous._
>
> _♦ Information: Nitrux 4.0.0 and newer, apply an AppArmor profile to Firejail itself to limit what Firejail is allowed to do, even when it runs as a SUID root binary. This does mitigate the risk of privilege escalation from a Firejail vulnerability._

To enhance security when using Firejail to sandbox the executable inside the bundle, you can optionally specify an AppArmor profile using the `aa_profile` key. This profile must match the executable name inside the AppImage or be set to `none` to turn off AppArmor integration with Firejail.

If `aa_profile` is omitted, it defaults to `none`.

> _♦ Information: Firejail's integration with AppArmor is separate from the AppArmor profile applied by Nitrux to Firejail. In other words: AppArmor profile on Firejail itself → Firejail launches the actual executable inside the AppImage/AppBox → Optional AppArmor profile applied to the executable inside the sandbox._

| Key          | Type   | Description                                                                                   |
|--------------|--------|-----------------------------------------------------------------------------------------------|
| `name` | string | **Required for Firejail**: Assign a name to the per app Firejail profile. |
| `aa_profile` | string |**Optional for Firejail**: AppArmor profile to use with Firejail. Set to `none` for no AppArmor integration with Firejail, or use the name of a valid AppArmor profile matching the internal executable. |

#### 1.1.4.2.1 Example #2 - Sandbox configuration using Firejail

```
sandbox:
  type: firejail
  name: inkscape
  aa_profile: inkscape
```

### 1.2 Integration Configuration

The integration section in the YAML specification defines how applications should be handled during desktop integration. This setting is especially relevant for distinguishing GUI applications (which should appear in the application launcher) from CLI tools (which should not but are expected to be available from the shell).

Only one key should be present under `integration`, and the value must be `true`.

| Key     | Type    | Description                                                                                                                                   |
|---------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `gui_app` | boolean | Marks the application as a graphical program. Will appear in app launchers.                                                                   |
| `cli_app` | boolean | Marks the application as a command-line tool. Will not be shown in launchers. Instead, it will be registered as an alias in the user’s shell. |

#### 1.2.1 Example #1 - Integrating a command-line app

```
integration:
  cli_app: true
```

### 1.3 Generating a template YAML to build an AppImage

The `generate` command creates a YAML template for building an AppBox (AppImage). This saves time by automatically filling in the package name, version, dependencies, and repository information.

You can also specify whether the application is a CLI tool or a GUI application, which affects how it will be integrated.

| Key                   | Type   | Description                                                                 |
|------------------------|--------|-----------------------------------------------------------------------------|
| `--package`            | string | The name of the package (e.g., `mc`, `inkscape`)                            |
| `--distro`             | string | The base distribution (e.g., `debian`, `ubuntu`, `devuan`, `kde-neon`)     |
| `--release`            | string | The release codename (e.g., `testing`, `oracular`, `sid`)                   |
| `--arch`               | string | The CPU architecture (e.g., `amd64`, `arm64`)                               |
| `--components`         | list   | Space-separated list of APT components (e.g., `main`, `non-free`, `universe`)|
| `--output`             | string | Output filename for the YAML file (default: `app.yml`)                      |
| `--gui-app`            | flag   | Marks the application as a GUI app (default behavior)                       |
| `--cli-app`            | flag   | Marks the application as a CLI tool (excludes from menu, adds shell alias)  |
| `--description-output` | string | Output filename for generated app description in Markdown (optional)        |

#### 1.3.1 Example #1 - Basic syntax to generate template YAML

```
nx-apphub-cli generate \
  --package <package-name> \
  --distro <distro> \
  --release <codename> \
  --arch <arch> \
  --components <component1> <component2> ... \
  --output <file> \
  [--cli-app | --gui-app]
```

> _Use `--cli-app` to mark the application as a command-line tool._
> _- This hides it from graphical launchers and enables alias creation via the integration daemon._
>
> _Use `--gui-app` (default) to integrate it as a desktop application._

1. Open the generated file (e.g., `app.yml`) in a text editor.
2. Replace the `binarypath` and `exec` values with the actual path to the app's executable (e.g., `/usr/bin/mc`).
3. Optional fill-in environment variables or pre-build commands.

### 1.4 Building an AppImage to validate a YAML file

Use a valid YAML file (e.g., example-app.yaml) and pass it to NX AppHub CLI as an argument.

1. Run `nx-apphub-cli` with the `build` command and input the path to the YAML file:
```
nx-apphub-cli build example-app.yaml
```
2. Wait for `nx-apphub-cli` to build the AppImage.
3. Find the output AppImage in the specified location.
