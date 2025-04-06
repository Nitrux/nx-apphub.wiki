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
│   └── deps
└── apprunconf
    ├── exec
    ├── setpath
    ├── setlibpath
    ├── envvars
    └── prebuild_commands
```

## 1.1 Core Package Information

🔹`buildinfo`

The `buildinfo` section defines metadata and configuration for building the AppImage. This includes the application name, version, executable path, repositories, dependencies, and other relevant settings.

### 1.1.1 Supported keys for `buildinfo`

| Key       | Type    | Description                                                      |
|-------------|---------|------------------------------------------------------------------|
| `name`        | string  | Name of the application                                          |
| `version`     | string  | Version of the package (latest for newest)                       |
| `binarypath`  | string  | Path to the app binary inside the .deb package                   |
| `desktoppath` | string  | Path to the .desktop file inside the .deb package                |
| `distrorepo`  | list or object | Either a flat list of repositories or an object with `base` and optional `ppas` fields |
| `deps`        | list    | List of .deb dependencies (as strings or objects with name and repo)                |

### 1.1.2 Repository Information

🔹`distrorepo` 

The `distrorepo` key defines the list of package repositories used to retrieve dependencies for building the AppImage.

It supports a flat list of repository entries or a structured format with separate base and ppas keys.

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

> Note: PPAs are only supported when `distro: ubuntu` is specified.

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

### 1.2 Generating a template YAML to build an AppImage

The generate command creates a YAML template for building an AppImage for a package. This saves time by automatically filling in the package name, version, dependencies, and repository information.

| Key      | Type   | Description                                                                    |
|------------|--------|--------------------------------------------------------------------------------|
| `--package`    | string | The name of the package (e.g., `mc`, `inkscape`)                              |
| `--distro` | string | The base distribution (e.g., `debian`, `ubuntu`, `devuan`, `kde-neon`)          |
| `--release`       | string | The release codename (e.g., `testing`, `oracular`, `sid`)           |
| `--arch`    | string | The CPU architecture (e.g., `amd64`, `arm64`) |
| `--components`    | list | Space-separated list of APT components (e.g., `main`, `non-free`,  `universe`, etc.) |
| `--output`    | string | Output filename for the YAML file (default: `app.yml`)  |

#### 1.2.1 Example #1 - Basic syntax to generate template YAML

```
nx-apphub-cli generate \
  --package <package-name> \
  --distro <distro> \
  --release <codename> \
  --arch <arch> \
  --components <component1> <component2> ... \
  --output <file>
```

1. Open the generated file (e.g., `app.yml`) in a text editor.
2. Replace the `binarypath` and `exec` values with the actual path to the app's executable (e.g., `/usr/bin/mc`).
3. Optionally fill in environment variables or pre-build commands.

### 1.3 Building an AppImage to validate a YAML file

Save the YAML file (e.g., example-app.yaml).

1. Run `nx-apphub-cli` with the build command and input the path to the YAML file:
```
nx-apphub-cli build example-app.yaml
```
2. Wait for `nx-apphub-cli` to build the AppImage.
3. Find the output AppImage in the specified location.