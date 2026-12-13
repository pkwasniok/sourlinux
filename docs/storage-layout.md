# Storage layout

This document describes the system’s partition and subvolume layout.

## Partition layout

The following table shows the recommended partition layout for the system disk.

| Partition              | Size  | Filesystem | Mountpoint |
| ---------------------- | ----- | ---------- | ---------- |
| EFI system partition   | 1 GiB | FAT32      | `/efi`     |
| Linux system partition | -     | Btrfs      | -          |

Each other disk should contain a single Btrfs partition.

## Subvolume layout

| Subvolume | Mountpoint   |
| --------- | ------------ |
| `@root`   | `/`          |
| `@swap`   | `/swap`      |
| `@home`   | `/home`      |
| `@opt`    | `/opt`       |
| `@log`    | `/var/log`   |
| `@cache`  | `/var/cache` |

