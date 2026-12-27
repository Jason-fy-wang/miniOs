# MiniOS

A 32-bit x86 operating system built from scratch in Assembly and C, organized progressively from bootloader basics (`chapter-2`) to a multitasking kernel with user processes, an IDE/filesystem stack, and an interactive shell (`chapter-15`).

---

## Features (Chapter 15)

- **Boot & Loader (`boot/`, `loader/`)**: 16-bit MBR -> 32-bit protected mode, BIOS memory detection (`int 0x15` E820/E801/88), GDT setup, 2-level paging (3 GB user / 1 GB kernel split), and ELF kernel loading.
- **Interrupts & Drivers (`kernel/`, `device/`)**: 8259A PIC, IDT (`0x81` entries), PIT timer (`0x20`), PS/2 keyboard (`0x21`), VGA text console, and ATA/IDE PIO disk driver (`0x2e`/`0x2f`).
- **Memory Management (`kernel/memory.c`)**: Physical (`kernel_pool`, `user_pool`) and virtual (`kernel_vaddr`, per-process `userprog_vaddr`) bitmap allocators, plus arena-based `sys_malloc` / `sys_free`.
- **Multitasking & User Mode (`thread/`, `user/`)**: Preemptive round-robin scheduling, locks & semaphores, TSS (`esp0`), Ring-3 user processes, `fork()`, and `int 0x80` system calls.
- **Filesystem (`fs/`)**: Partition scanning (`sdb1`), superblock (`0x19590318`), block & inode bitmaps, 12 direct + 1 single-indirect block inodes, directories, and file descriptors.
- **Built-in Shell (`shell/`)**: `my_shell` supporting `ls`, `cd`, `pwd`, `ps`, `clear`, `mkdir`, `rmdir`, and `rm`.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `assembly/` | Standalone assembly examples (`01_simple.s`, `02_hello.s`, `03_mul.s`, `compile.sh`) |
| `chapter-2` – `chapter-5` | MBR, real-mode disk reading, protected mode, memory detection, paging, ELF loader |
| `chapter-6` – `chapter-8` | Kernel print, IDT/interrupts, PIT timer, assertions, memory pool & bitmap allocator |
| `chapter-9` – `chapter-11` | Kernel threads, scheduler, locks/semaphores, keyboard driver, TSS & user processes |
| `chapter-12` – `chapter-13` | `int 0x80` syscalls, `printf`, `sys_malloc`/`sys_free`, ATA/IDE driver & partition scan |
| `chapter-14` | Custom filesystem (format, mount, files, directories, `stat`/`getcwd`/`chdir`) |
| `chapter-15` | `fork()`, interactive shell (`my_shell`), built-in commands, and [ARCHITECTURE.md](chapter-15/ARCHITECTURE.md) |
| `bochrc.disk` | Bochs emulator configuration (`ata0-master` + `ata0-slave`) |

---

## Prerequisites

Build and run on **Linux** (or **WSL**) with 32-bit x86 toolchain support:

- `nasm` (assembler)
- `gcc` with 32-bit multilib (`-m32`, e.g. `gcc-multilib` on Debian/Ubuntu)
- `ld` supporting `elf_i386`
- `make`, `dd`
- `bochs` and `bximage`

---

## Quick Start (Chapter 15)

### 1. Prepare Disk Images

The kernel boots from `hd60M.img` (`ata0-master`) and mounts the filesystem on `sdb1` from `hd80M.img` (`ata0-slave`):

1. Create `hd60M.img` (60 MB flat image) and `hd80M.img` (80 MB flat image) in the repository root using `bximage`.
2. Partition `hd80M.img` (e.g. with `fdisk`) to create a primary partition (`sdb1`). On first boot, `filesys_init()` automatically formats `sdb1` if no filesystem magic is found.
3. Update `ata0-master` and `ata0-slave` paths in [bochrc.disk](bochrc.disk) to match your local `hd60M.img` and `hd80M.img` locations.

### 2. Build & Write Kernel to Disk

```bash
cd chapter-15
make clean && make all && make disk
```

> **Note:** Always run `make clean` before `make all` after editing `.c`/`.S` files other than `main.c`, because the top-level `makefile` delegates subdirectory builds without full header/source dependency tracking.

### 3. Run in Bochs

```bash
make boot
```

This runs `bochs -f ../bochrc.disk`. Once booted, you will enter the shell prompt:

```text
[jason@localhost /]$
```

Available built-in commands:
- `ls [-l | -h] [path]` — list directory contents or file info
- `cd [path]` — change working directory
- `pwd` — print current working directory
- `mkdir <dir>` / `rmdir <dir>` — create or remove an empty directory
- `rm <file>` — delete a regular file
- `ps` — list active threads/processes
- `clear` — clear the screen

---

## Architecture

For a detailed breakdown of `chapter-15` boot flow, disk layout, physical/virtual memory maps, GDT/TSS selectors, and syscall dispatch, see [chapter-15/ARCHITECTURE.md](chapter-15/ARCHITECTURE.md).
