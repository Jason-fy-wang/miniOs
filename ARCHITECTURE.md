# MiniOS Chapter-15 Architecture

This document describes the architecture, boot flow, memory layout, and key virtual/physical addresses of **chapter-15** based on the source code in this directory.

---

## 1. High-Level System Architecture

```mermaid
flowchart TB
    subgraph Boot["Boot & Loader (Real Mode -> Protected Mode -> Paging)"]
        MBR["boot/mbr.S\nLBA 0 -> 0x7c00"]
        LDR["loader/loader.S\nLBA 2..5 -> 0x900 (entry 0xc00)"]
    end

    subgraph Kernel["Kernel Space (Ring 0, 0xc0000000 - 0xffffffff)"]
        INIT["kernel/init.c (init_all)\nIDT, PIT, Mem, Thread, Console, Kbd, TSS, Syscall, IDE, FS"]
        INTR["kernel/interrupt.c & kernel.S\nIDT (0x81 entries), IRQ0/1/14/15, int 0x80"]
        MEM["kernel/memory.c\nkernel_pool, user_pool, kernel_vaddr, arena/sys_malloc"]
        SCHED["thread/thread.c & switch.S\nPCB, ready_list, all_list, switch_to"]
        PROC["user/process.c, fork.c, tss.c\nRing-3 page_dir, TSS esp0, sys_fork"]
        DEV["device/timer.c, keyboard.c, console.c, ide.c"]
        FS["fs/fs.c, dir.c, file.c, inode.c\nsdb1 super_block, bitmaps, inode_table, root_dir"]
    end

    subgraph User["User Space (Ring 3, 0x00000000 - 0xbfffffff)"]
        INITP["init process (fork -> parent idle, child shell)"]
        SHELL["shell/shell.c & buildin_cmd.c\nmy_shell (ls, cd, pwd, ps, clear, mkdir, rmdir, rm)"]
        ULIB["lib/user/syscall.c & lib/stdio.c\n_syscall0..3 via int 0x80"]
    end

    MBR --> LDR --> INIT
    INIT --> INTR & MEM & SCHED & PROC & DEV & FS
    INIT -->|process_execute| INITP
    INITP -->|fork| SHELL
    SHELL --> ULIB -->|int 0x80| INTR
```

---

## 2. Disk Layout

| Disk / Image | LBA / Offset | Sectors | Size | Contents | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `hd60M.img` (`sda`) | `0` | `1` | 512 B | `mbr.bin` | [makefile](file:///d:/project/project-os/miniOs/chapter-15/makefile#L74), [mbr.S](file:///d:/project/project-os/miniOs/chapter-15/boot/mbr.S) |
| `hd60M.img` (`sda`) | `2` | `4` | 2 KB | `loader.bin` (`LOADER_START_SECTOR = 0x2`) | [boot.inc](file:///d:/project/project-os/miniOs/chapter-15/include/boot.inc#L3), [makefile](file:///d:/project/project-os/miniOs/chapter-15/makefile#L75) |
| `hd60M.img` (`sda`) | `9` | `200` | 100 KB | `kernel.bin` (`KERNEL_START_SECTOR = 0x09`) | [boot.inc](file:///d:/project/project-os/miniOs/chapter-15/include/boot.inc#L54), [makefile](file:///d:/project/project-os/miniOs/chapter-15/makefile#L76) |
| `hd80M.img` (`sdb1`) | `start_lba + 0` | `1` | 512 B | Partition boot sector | [fs.c](file:///d:/project/project-os/miniOs/chapter-15/fs/fs.c#L82) |
| `hd80M.img` (`sdb1`) | `start_lba + 1` | `1` | 512 B | `super_block` (`magic = 0x19590318`) | [fs.c](file:///d:/project/project-os/miniOs/chapter-15/fs/fs.c#L101-L126) |
| `hd80M.img` (`sdb1`) | `start_lba + 2` | `block_bitmap_sects` | variable | Block bitmap (`sb.block_bitmap_lba`) | [fs.c](file:///d:/project/project-os/miniOs/chapter-15/fs/fs.c#L107-L108) |
| `hd80M.img` (`sdb1`) | `inode_bitmap_lba` | `1` | 512 B | Inode bitmap (`MAX_FILES_PER_PART = 4096`) | [fs.c](file:///d:/project/project-os/miniOs/chapter-15/fs/fs.c#L85-L110) |
| `hd80M.img` (`sdb1`) | `inode_table_lba` | `inode_table_sects` | variable | Inode table (`4096 * sizeof(struct inode)`) | [fs.c](file:///d:/project/project-os/miniOs/chapter-15/fs/fs.c#L87-L113) |
| `hd80M.img` (`sdb1`) | `data_start_lba` | remaining | variable | Data blocks; block 0 reserved for `/` (`root_dir`) | [fs.c](file:///d:/project/project-os/miniOs/chapter-15/fs/fs.c#L115-L195) |

---

## 3. Physical Memory Map

```
0x00000000 +--------------------------------------------------+
           | Real-mode IVT & BIOS Data Area                   |
           | - 0x00000475: hd_cnt (IDE disk count)            |
0x00000900 +--------------------------------------------------+ <-- LOADER_BASE_ADDR / LOADER_STACK_TOP (grows down)
           | GDT (GDT_BASE = 0x900, 64 slots * 8B = 0x200)    |
0x00000b00 +--------------------------------------------------+
           | total_mem_bytes (4B)                             |
           | gdt_ptr (6B), ards_buf (244B), ards_nr (2B)      |
0x00000c00 +--------------------------------------------------+
           | loader_start (LOADER_BASE_ADDR + 0x300)          |
0x00001500 +--------------------------------------------------+
           | Kernel ELF loaded segments                       |
           | Entry: KERNEL_ENTRY_POINT = 0xc0001500           |
0x00007c00 +--------------------------------------------------+ <-- BIOSENTRY (MBR loaded here)
           | MBR (512B)                                       |
0x00070000 +--------------------------------------------------+ <-- KERNEL_BIN_BASE_ADDR
           | Temporary buffer for kernel.bin (200 sectors)    |
0x0009a000 +--------------------------------------------------+ <-- MEM_BITMAP_BASE (virtual 0xc009a000)
           | kernel_pool bitmap + user_pool bitmap            |
           | + kernel_vaddr bitmap                            |
0x0009e000 +--------------------------------------------------+
           | Main thread PCB (4KB, virtual 0xc009e000)        |
0x0009f000 +--------------------------------------------------+ <-- Initial kernel esp = 0xc009f000
           | BIOS / EBDA                                      |
0x000b8000 +--------------------------------------------------+
           | VGA Text Mode Video RAM (0xb8000 - 0xbffff)      |
0x00100000 +--------------------------------------------------+ <-- PAGE_DIR_TABLE_POS (1 MB)
           | Kernel Page Directory (4 KB, 1024 PDEs)          |
0x00101000 +--------------------------------------------------+
           | Page Table 0 (4 KB, maps 0x00000000-0x000fffff)  |
0x00102000 +--------------------------------------------------+
           | Kernel Page Tables for PDE 769..1022 (254 * 4KB) |
0x00200000 +--------------------------------------------------+ <-- used_mem (2 MB) = kernel_pool.phy_addr_start
           | Kernel Physical Memory Pool (kernel_pool)        |
           | (50% of free physical memory above 2 MB)         |
           +--------------------------------------------------+ <-- user_pool.phy_addr_start
           | User Physical Memory Pool (user_pool)            |
           | (remaining 50% of free physical memory)          |
           +--------------------------------------------------+ <-- total_mem_bytes (0x0b00)
```

---

## 4. Virtual Address Space (4 GB)

```mermaid
flowchart TB
    subgraph KernelSpace["Kernel Virtual Space (0xc0000000 - 0xffffffff, 1 GB, shared across all page_dirs)"]
        K_REC["0xfffff000 - 0xffffffff\nPage Directory Self-Map (PDE[1023] -> page_dir)"]
        K_PTE["0xffc00000 - 0xffffefff\nAll Page Tables Recursive Map (pte_ptr)"]
        K_HEAP["0xc0100000 - ...\nK_HEAP_START (kernel_vaddr, sys_malloc PF_KERNEL, PCBs, pgdirs)"]
        K_LOW["0xc0000000 - 0xc00fffff\nLow 1 MB + 0xc0000000:\n• 0xc0000900 GDT & TSS\n• 0xc0001500 Kernel Entry\n• 0xc009a000 Memory Bitmaps\n• 0xc009e000 Main PCB / 0xc009f000 Stack\n• 0xc00b8000 VGA Video"]
    end

    subgraph UserSpace["User Virtual Space (0x00000000 - 0xbfffffff, 3 GB, per-process pgdir)"]
        U_STACK["0xbffff000 - 0xbfffffff\nUSER_STACK3_VADDR (1 page Ring-3 stack)"]
        U_HEAP["0x08048000 - ...\nUSER_VADDR_START (userprog_vaddr, sys_malloc PF_USER)"]
        U_UNMAP["0x00000000 - 0x08047fff\nUnmapped in user processes (NULL deref -> #PF)"]
    end
```

### Key Virtual Address Formulas ([memory.c](file:///d:/project/project-os/miniOs/chapter-15/kernel/memory.c#L75-L84))
- **PDE pointer** for `vaddr`: `0xfffff000 + ((vaddr & 0xffc00000) >> 22) * 4`
- **PTE pointer** for `vaddr`: `0xffc00000 + ((vaddr & 0xffc00000) >> 10) + ((vaddr & 0x003ff000) >> 12) * 4`
- **Note on PDE[0]**: `loader.S` maps `0x00000000`–`0x000fffff` in PDE[0] of the kernel page directory (`0x100000`), whereas `create_page_dir()` ([process.c](file:///d:/project/project-os/miniOs/chapter-15/user/process.c#L61-L78)) only copies PDEs `768..1023` (`0x300 * 4`), leaving `0x00000000`–`0x08047fff` unmapped in user processes.

---

## 5. GDT, Selectors & TSS Layout

Initialized in [loader.S](file:///d:/project/project-os/miniOs/chapter-15/loader/loader.S#L5-L29) and updated in [tss.c](file:///d:/project/project-os/miniOs/chapter-15/user/tss.c#L58-L80) at `0xc0000900`:

| GDT Index | Offset | Address | Selector | Privilege | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0` | `0x00` | `0xc0000900` | `0x00` | — | Null descriptor |
| `1` | `0x08` | `0xc0000908` | `SELECTOR_K_CODE = 0x08` | DPL 0 | Kernel flat 4 GB code |
| `2` | `0x10` | `0xc0000910` | `SELECTOR_K_DATA = 0x10` | DPL 0 | Kernel flat 4 GB data/stack |
| `3` | `0x18` | `0xc0000918` | `SELECTOR_K_GS = 0x18` | DPL 0 | Video RAM (`0xc00b8000`–`0xc00bffff`) |
| `4` | `0x20` | `0xc0000920` | `SELECTOR_TSS = 0x20` | DPL 0 | TSS (`esp0 = (uint32_t)pthread + 4096`) |
| `5` | `0x28` | `0xc0000928` | `SELECTOR_U_CODE = 0x2b` | DPL 3 | User flat 4 GB code |
| `6` | `0x30` | `0xc0000930` | `SELECTOR_U_DATA = 0x33` | DPL 3 | User flat 4 GB data/stack |

---

## 6. Boot & Initialization Sequence

```mermaid
sequenceDiagram
    participant BIOS as BIOS (0x7c00)
    participant MBR as mbr.S (0x7c00)
    participant LDR as loader.S (0xc00)
    participant MAIN as kernel/main.c (0xc0001500)
    participant INIT as init_all()
    participant USER as init -> my_shell (Ring 3)

    BIOS->>MBR: Load LBA 0 to 0x7c00
    MBR->>LDR: Read LBA 2 (4 sectors) to 0x900, jmp 0xc00
    LDR->>LDR: BIOS int 0x15 E820/E801/88 -> store total_mem_bytes at 0xb00
    LDR->>LDR: Load GDT (0x900), enable CR0.PE -> 32-bit protected mode
    LDR->>LDR: Read kernel.bin (LBA 9, 200 sectors) to 0x70000
    LDR->>LDR: setup_page() at 0x100000, enable CR0.PG, relocate GDT/esp +0xc0000000
    LDR->>MAIN: kernel_init() copies ELF segments, esp=0xc009f000, jmp 0xc0001500
    MAIN->>INIT: idt_init, timer_init, mem_init, thread_init, console, kbd, tss, syscall
    INIT->>INIT: intr_enable(), ide_init() (sda & sdb), filesys_init() (mount sdb1)
    INIT->>USER: process_execute(init, "init") -> start_process() -> iretd to Ring 3
    USER->>USER: fork() -> child runs my_shell()
```

---

## 7. Interrupts & System Calls

- **IDT** ([interrupt.c](file:///d:/project/project-os/miniOs/chapter-15/kernel/interrupt.c#L11-L74)): `IDT_DESC_CNT = 0x81` entries.
  - `0x00`–`0x1f`: CPU exceptions (`0x0e` = `#PF` Page-Fault Exception, reads `CR2`).
  - `0x20`: PIT timer (`timer.c`).
  - `0x21`: PS/2 keyboard (`keyboard.c`).
  - `0x2e` / `0x2f`: IDE0 / IDE1 (`ide.c`, `intr_hd_handler`).
  - `0x80`: System call gate (`IDT_DESC_ATTR_DPL3`), handled by `syscall_handler` in [kernel.S](file:///d:/project/project-os/miniOs/chapter-15/kernel/kernel.S#L110-L130) dispatching into `syscall_table[32]` ([syscall_init.c](file:///d:/project/project-os/miniOs/chapter-15/user/syscall_init.c#L25-L52)):
    - `eax` = syscall number, `ebx` = arg1, `ecx` = arg2, `edx` = arg3; return value written to saved `eax` on the Ring-0 stack (`[esp + 8*4]`).

---

## 8. Process, Memory & Filesystem Layers

- **Thread / Process (`thread.c`, `process.c`, `fork.c`)**:
  - Each thread/process has a 4 KB kernel page holding `struct task_struct` at the bottom and its Ring-0 kernel stack growing down from `pcb + 0x1000` (`tss.esp0`).
  - Kernel threads have `pgdir == NULL` (use `0x100000`); user processes have `pgdir` allocated via `create_page_dir()`, a per-process `userprog_vaddr` bitmap starting at `0x8048000`, and `u_block_desc[7]` for user heap blocks (`16`–`1024` B).
  - `sys_fork()` copies the parent's PCB/kernel stack, `userprog_vaddr` bitmap, and mapped user pages (including `0xbffff000` user stack), setting child `eax = 0` and returning `child_thread->pid` to parent.
- **Filesystem (`fs.c`, `dir.c`, `file.c`, `inode.c`)**:
  - Operates on default partition `sdb1` (`cur_part`), with `root_dir` opened at `open_root_dir(cur_part)`.
  - Each `inode` has 12 direct sector pointers (`i_sectors[0..11]`) and 1 single-indirect block pointer (`i_sectors[12]`, up to 128 blocks -> 140 blocks max per file/dir).
  - File descriptors map per-process `fd_table[0..7]` (`0` stdin, `1` stdout, `2` stderr) to the global `file_table[MAX_FILE_OPEN]`.
