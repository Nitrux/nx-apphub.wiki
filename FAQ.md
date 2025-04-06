# 1. FAQ Overview

This FAQ digs into naming, usage quirks, and common confusion points. 

## 2. Why are the files called AppBoxes?

We use the "AppBox" term to differentiate AppImages built using `nx-apphub-cli` and the curated YAML specifications from AppImages built locally or downloaded from other sources.

In contrast, any AppImage manually built or downloaded from elsewhere isn't considered an AppBox and won't be managed the same way by the CLI.

## 3. Are AppBoxes the same as AppImages?

Technically, yes — AppBoxes are AppImages under the hood. However, there are key differences:

* AppBoxes are built using `nx-apphub-cli` using curated YAML specs — not manually assembled or downloaded from third-party sources.
* AppBoxes are built using prebuilt packages (e.g., Debian packages), not from source code — AppBoxes are assembled by extracting and staging `.deb` files into an AppDir.
* AppBoxes do not embed AppImage update metadata — they don't support AppImageUpdate since we do not embed update URLs in the files. Instead, updates are handled explicitly by the CLI.
* AppBoxes are integrated with Nitrux's app lifecycle management — they're tracked and managed consistently via the `nx-apphub-cli` commands.

## 4. Do AppBoxes work on other distributions?

Technically, they should. However, the YAML files in the curated apps repository are guaranteed to generate an AppImage that's functional in Nitrux, specifically.

## 5. Can I rename an AppBox?

Yes, but it may break auto-detection. AppBoxes follow a standard naming format so the CLI can manage, update, and remove them correctly.

## 6. Where are AppBoxes stored?

We install AppBoxes to:

```
~/.local/bin/nx-apphub/
```

This location keeps them isolated from system packages and other AppImage tools.
