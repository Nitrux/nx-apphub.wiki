# Introduction

NX AppHub CLI builds the AppImages using YAML files. The syntax used by NX AppHub is below; each section and field is detailed for easier understanding.

## Syntax description

```
buildinfo:
  name: example-app
  version: latest
  binarypath: /usr/bin/example
  desktoppath: /usr/share/applications/example.desktop
  iconpath: /usr/share/icons/hicolor/256x256/apps/example.png
  distrorepo:
    - distro: debian
      release: stable
      arch: amd64
    - distro: ubuntu
      release: oracular
      arch: amd64
  deps:
    - libexample1
    - libexample2
  usewrapper: true

apprunconf:
  setpath: "/usr/bin"
  setlibpath: "/usr/lib"
  exec: "/usr/bin/example"
  envvars:
    ENV_VAR: "VALUE"
```

🔹`buildinfo` (Core Package Information)

| Field       | Type    | Description                                                      |
|-------------|---------|------------------------------------------------------------------|
| name        | string  | Name of the application                                          |
| version     | string  | Version of the package (latest for newest)                       |
| binarypath  | string  | Path to the app binary inside the .deb package                   |
| desktoppath | string  | Path to the .desktop file inside the .deb package                |
| iconpath    | string  | Path to the application icon inside the .deb package             |
| distrorepo  | list    | Defines which Debian/Ubuntu repositories to pull .deb files from |
| deps        | list    | List of additional .deb dependencies to install                  |
| usewrapper  | boolean | Whether to use an AppImage wrapper for extra integration         |

🔹`distrorepo` (Debian/Ubuntu Repository Information)

| Field   | Type   | Description                               |
|---------|--------|-------------------------------------------|
| distro  | string | Debian or Ubuntu                          |
| release | string | The version release (e.g., stable, focal) |
| arch    | string | Architecture (amd64, arm64, i386)         |

🔹 `apprunconf` (AppRun Configuration)

| Field      | Type   | Description                                                                    |
|------------|--------|--------------------------------------------------------------------------------|
| setpath    | string | Set PATH environment variable inside the AppImage                              |
| setlibpath | string | Set LD_LIBRARY_PATH for shared libraries                                       |
| exec       | string | Path to the executable inside the AppImage                                     |
| envvars    | object | Key-value pairs of additional environment variables to set inside the AppImage |

### How to use this YAML file

Save the YAML file (e.g., example-app.yaml).

1. Run nx-apphub-cli with it:

```
nx-apphub-cli build example-app.yaml
```

2. Wait for the AppImage to be built.

3. Find the output AppImage in the specified location.

### Customizing for different applications

- Change `name, binarypath, deps, and distrorepo` according to the package you want to build.
- If the .deb package has missing dependencies, add them under deps:.
- If the binary is not launching, check apprunconf.exec and ensure it points to the right path.