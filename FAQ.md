# Overview

This FAQ digs into naming, usage quirks, and common confusion points. 

## 1. Why are the files called AppBoxes?

We use the "AppBox" term to differentiate AppImages built using NX AppHub CLI and the curated YAML specifications from AppImages built locally or downloaded from other sources.

In contrast, any AppImage manually built or downloaded from elsewhere isn't considered an AppBox and won't be managed the same way by the CLI.

## 2. Are AppBoxes the same as AppImages?

Technically, yes — AppBoxes are AppImages under the hood. However, there are key differences:

* AppBoxes are built using NX AppHub CLI using curated YAML specs — not manually assembled.
* AppBoxes are built using prebuilt packages (e.g., Debian packages), not from source code — AppBoxes are assembled by extracting and staging `.deb` files into an AppDir.
* AppBoxes do not embed AppImage update metadata — they don't support AppImageUpdate since we do not embed update URLs in the files. Instead, updates are handled explicitly by the CLI.
* AppBoxes are integrated with Nitrux's app lifecycle management — they're tracked and managed consistently via the `nx-apphub-cli` commands.

## 3. Do AppBoxes work on other distributions?

Technically, they should. However, the YAML files in the curated apps repository are guaranteed to generate an AppImage specifically functional in Nitrux, ergo, an AppBox.

However, nothing stops an AppImage built using NX AppHub CLI from working elsewhere, though it requires performing additional testing steps; see [5.1 Ensuring AppImage Portability](https://github.com/Nitrux/nx-apphub/wiki/Troubleshooting#51-ensuring-appimage-portability).

## 4. Can I rename an AppBox?

Yes, but it may break auto-detection. AppBoxes follow a standard naming format so the CLI can manage, update, and remove them correctly.

You may want to do this if you intend to run the generated AppImage(s) in other distributions; however, see [3. Do AppBoxes work on other distributions?](https://github.com/Nitrux/nx-apphub/wiki/FAQ#3-do-appboxes-work-on-other-distributions).

## 5. Where are AppBoxes stored?

We install AppBoxes to:

```
~/.local/bin/nx-apphub/
```

This location keeps them isolated from system packages and other AppImage tools.

## 6. Why does NX AppHub CLI specifically target Nitrux?

NX AppHub CLI is designed for and tightly integrated with the Nitrux ecosystem. It builds files using metadata tailored to the structure, environment, and tools available in Nitrux.

This includes:

* Nitrux-specific filesystem layout (e.g., paths, immutable root, philosophy, etc.)
* Assumptions about runtime compatibility, packaging tools, and sandboxing behavior.

## 7. Can I use NX AppHub CLI on other Linux distributions?

You can try — but it's not guaranteed to work elsewhere, support and compatibility are only guaranteed on Nitrux.
