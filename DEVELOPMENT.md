# Development Guide for build_ISO

This repository builds the Slint install ISO. It pulls packages from Slint and Slackware repositories, assembles a bootable ISO tree, customizes the installer initrd, generates metadata and checksums, and writes the final ISO with GRUB.

This guide is written for developers new to Slint and new to this repository. It explains what the repository does, how the build works, where the important files live, and how to make common changes safely.

## What Is Slint

Slint is a Linux distribution derived from Slackware with a strong focus on accessibility and internationalization. This repo produces the installer ISO used to install Slint.

## Repository Overview

Primary goal:

- Build a Slint install ISO for Slint 15.0.

Repository layout:

| Path | Purpose |
| --- | --- |
| `build_Slint_ISO.sh` | Main entry point. Orchestrates the full build. |
| `README.md` | User-facing build instructions. |
| `build/` | Build pipeline scripts. |
| `sets/` | Package lists for the ISO and installer. |
| `misc/` | Installer scripts and configuration copied into the initrd and ISO root. |
| `grub/` | GRUB menu configs for each distribution. |
| `fonts/` | Console fonts copied into the initrd for localized installs. |
| `currently_unused/` | Support for Salix and Slackware. Not used for Slint builds. |

Current Git remotes:

- `origin` is `git@github.com:slint-ng/build_ISO.git`.
- `upstream` is `https://github.com/DidierSpaier/build_ISO.git`. (for historical purposes)

## Build Prerequisites

Host requirements:

- Slint host. The current scripts assume a Slint environment.
- 64-bit system.
- At least 10 GB of free disk space in the working directory.
- A stable Internet connection for downloading packages and scripts.
- `slapt-get` installed.
- `spkg` installed.
- `xorriso` package that provides `/usr/bin/grub-mkrescue-sed.sh`.
- `gpg` if you want to sign `CHECKSUMS.md5.gz`.

Run the main driver as a regular user with `sudo` configured. The driver uses one `sudo` invocation to stage the packages, check their count, and build the initramfs. If the invocation fails, the driver exits before generating metadata or writing the ISO.

## Working Directory and Permissions

Key points about where and how to run the build:

- Run `build_Slint_ISO.sh` from a directory owned by a regular user. The script checks ownership and exits if the directory is owned by `root`.
- Expect new build artifacts to appear in the repo root, including `isodir/`, `initrd-tree/`, `initrd.img`, and `LOG_build_ISO`.
- The build switches to root only for steps that require it. If you run individual scripts manually, respect their user checks.

Root versus regular user requirements:

| Script | Required user | Reason |
| --- | --- | --- |
| `build/get_scripts` | Regular user | Writes into the repo workspace. |
| `build/iso_dir` | Root | Uses `slapt-get`, writes into `/var/slapt-get`, and stages packages into `isodir/`. |
| `build/initrd` | Root | Unpacks initrd and installs packages into `initrd-tree/`. |
| `build/metadata` | Regular user | Generates metadata files in `isodir/`. |
| `build/write_iso` | Regular user | Calls `grub-mkrescue` to write the ISO. |

## External Inputs

The build depends on external sources. These are the main ones you may need to update when versions change:

- `build/get_scripts` downloads `slint-translations` and refreshes `misc/rc.S`, `misc/functions`, and `misc/SeTkeymap`.
- `build/initrd` downloads Slackware's `initrd.img` from `https://slackware.uk/`.
- `build/slapt-getrc.isoslint` and `misc/slapt-getrc.installationslint` define the Slint and Slackware package sources used during the build and during installation.

## The Build Pipeline

The full build is orchestrated by `build_Slint_ISO.sh`. The high-level flow and the files that implement each step are below.

1. Load configuration. `build_Slint_ISO.sh` sources `build/set_variables_slint`, which exports build paths, versions, repository URLs, and the package set list.
2. Sync installer scripts and translations. `build/get_scripts` downloads the `slint-translations` repository and refreshes files in `misc/`, including `misc/rc.S`, `misc/functions`, and `misc/SeTkeymap`.
3. Normalize package lists. `build/clean_sets.sh` strips empty lines and whitespace from `sets/*`.
4. Populate the ISO directory tree. `build/iso_dir` downloads packages from the sets defined in `build/set_variables_slint` using `build/slapt-getrc.isoslint`. It writes packages into `isodir/slint/`, creates the ISO root layout, writes `CONTENT.TXT`, `README.TXT`, `DateBuilt`, and `ISOLABEL`, copies `grub/grubslint.cfg` into `isodir/boot/grub/grub.cfg`, and extracts the kernel to `isodir/linux`.
5. Build the customized installer initrd. `build/initrd` downloads Slackware's `initrd.img`, unpacks it into `initrd-tree/`, installs a curated set of packages into the initrd using `spkg`, copies files listed in `misc/files_in_the_initrd.list`, copies fonts from `fonts/`, selects locales using `misc/SeTlocales` and `misc/locales_list_sorted_by_name`, and writes the final compressed initrd to `isodir/initrd`.
6. Generate metadata and checksums. `build/metadata` runs `build/metagen.sh` to generate package metadata and outputs `PACKAGES.TXT`, `PACKAGES.TXT.gz`, and `CHECKSUMS.md5.gz` in the ISO root.
7. Optionally sign checksums. `build_Slint_ISO.sh` prints commands to sign `CHECKSUMS.md5.gz` and export a public key as `GPG-KEY`.
8. Write the ISO. `build/write_iso` calls `grub-mkrescue` with `grub-mkrescue-sed.sh` to produce the ISO at `slint64-${ISOVERSION}.iso`.

## Build Scripts Reference

| Script | Role |
| --- | --- |
| `build/set_variables_slint` | Main configuration and exported environment variables. |
| `build/get_scripts` | Syncs installer scripts and translation sources into `misc/`. |
| `build/clean_sets.sh` | Normalizes package set files. |
| `build/iso_dir` | Downloads packages and builds `isodir/`. |
| `build/initrd` | Downloads and customizes the installer initrd. |
| `build/metadata` | Generates metadata and checksum files. |
| `build/metagen.sh` | Writes `.meta`, `PACKAGES.TXT`, and `CHECKSUMS` content. |
| `build/write_iso` | Writes the final ISO with GRUB. |

## Key Configuration Files

`build/set_variables_slint` is the main build configuration. Important values:

- `ISOVERSION` and `SLINTVERSION` control ISO and distribution versioning.
- `SLINTREMOTE` and `SLACKWAREREMOTE` define the source repositories.
- `ISOLABEL` defines the ISO volume label.
- `SETS` and `MINSETS` define the package set list to include in the ISO.
- `ISODIR`, `ROOTDIR`, and `DEST` define build paths.

`build/slapt-getrc.isoslint` controls where `slapt-get` downloads packages used to build the ISO.

`misc/slapt-getrc.installationslint` controls where the installer downloads packages during installation. It includes:

- Remote Slint and Slackware repositories.
- `file:///ISO/` to use packages already included on the ISO.

## Package Sets

Package sets live in `sets/`. Each file is a plain list of package names, one per line. The build uses these lists for two phases:

- ISO package inclusion via `build/iso_dir`.
- Installer runtime package selection in the initrd.

`build/set_variables_slint` sets the list of sets currently used for Slint builds. Key sets include:

- `bootstrapslint` for the minimal bootstrap.
- `installer` for installer utilities.
- `fullslint` for the main system.
- Optional desktops and extras such as `i3`, `lxqt`, `mate`, and language or voice packages.

`sets/addonsinstaller` is used by the installer early in the boot process to add packages into the initramfs.

## Installer Internals

The installer logic is defined by scripts in `misc/` and injected into the initrd by `build/initrd`.

Important files:

- `misc/rc.S` is an init script used inside the installer environment.
- `misc/functions` contains most of the installer functions and flow.
- `misc/startslint` is copied to `/sbin/start` in the initrd and drives the high-level installer sequence.
- `misc/SeTlocales` and `misc/locales_list_sorted_by_name` control which locales are included in the initrd.
- `misc/files_in_the_initrd.list` specifies which files from `misc/` are copied into the initrd and where they should land.

The initrd build also installs accessibility tools such as `brltty-installer`, `espeakup-installer`, and `espeak-ng-installer`.

## Boot Menu

Boot menu entries are defined in `grub/grubslint.cfg`. Each menu entry sets `LANG=...` and boots `/linux` with `/initrd`. To add or remove languages:

- Update `grub/grubslint.cfg`.
- Ensure the corresponding locale is included by `misc/locales_list_sorted_by_name`.
- Ensure relevant fonts exist in `fonts/` if a new encoding is needed.

## Common Development Tasks

Update versions and repositories:

- Edit `build/set_variables_slint` for `ISOVERSION`, `SLINTVERSION`, and repository URLs.
- Update `build/slapt-getrc.isoslint` and `misc/slapt-getrc.installationslint` if repository paths change.

Add or remove packages from the ISO:

- Edit the relevant files in `sets/`.
- Run `build/clean_sets.sh` or rebuild the ISO to normalize whitespace.

Add files to the initrd:

- Add the file to `misc/`.
- Add its target path to `misc/files_in_the_initrd.list`.
- Rebuild the initrd by running the full ISO build.

Update installer behavior:

- Prefer updating `slint-translations` and running `build/get_scripts` if changes need to be translated.
- For local testing, edit `misc/functions` or `misc/rc.S` directly and rebuild the initrd.

Modify the boot menu:

- Edit `grub/grubslint.cfg`.
- Rebuild the ISO to regenerate `isodir/boot/grub/grub.cfg`.

## Build Outputs

A successful build produces these key artifacts in the repo root:

- `isodir/` as the staging tree for the ISO.
- `initrd-tree/` as the unpacked initrd used during the build.
- `slint64-${ISOVERSION}.iso` as the final ISO.
- `LOG_build_ISO` as the build log for metadata generation and ISO writing.

## Caches and Temporary Files

The build uses system and temporary locations you may want to be aware of:

- `slapt-get` downloads into `/var/slapt-get`.
- `build/iso_dir` writes errors to `/tmp/errors_from_populate_iso.sh`.
- `build/metagen.sh` creates `~/.metagen.lock` to prevent concurrent runs. If a run is interrupted, remove that lock file before retrying.

## Validation and Testing

Basic validation steps:

- Confirm `isodir/` contains `linux`, `initrd`, `PACKAGES.TXT.gz`, and `CHECKSUMS.md5.gz`.
- Confirm `isodir/slint/` contains the expected package count, which is checked automatically in `build_Slint_ISO.sh`.
- Boot the ISO in a VM and verify the GRUB menu renders, the installer starts with speech and braille accessibility, and locale selection works for at least one non-English language.

## Troubleshooting

Common issues and where to look:

- Package download failures are logged in `/tmp/errors_from_populate_iso.sh` by `build/iso_dir`.
- Metadata generation errors are logged in `LOG_build_ISO`.
- If the package count check fails, verify the `SETS` list in `build/set_variables_slint` and ensure the set files contain only valid package names.
- If the initrd build fails, confirm the required packages were downloaded into `isodir/slint/` and that the files listed in `misc/files_in_the_initrd.list` exist.
