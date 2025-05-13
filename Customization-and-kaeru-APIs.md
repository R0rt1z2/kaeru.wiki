This section of the wiki covers the process of customizing board-specific files after adding support for a new device. It also explains all the available APIs provided by kaeru and how to use them.

## Project structure
Kaeru follows a modular architecture similar to the Linux kernel, organized into several key directories:

| Directory | Purpose | Key Components |
|-----------|---------|----------------|
| **`arch/`** | Architecture-specific code | ARM assembly, cache management, linker scripts |
| **`board/`** | Device-specific implementations | Board files organized by vendor |
| **`configs/`** | Device configuration files | Defconfig files for each supported device |
| **`include/`** | Header files | API definitions, arch headers, library headers |
| **`lib/`** | Core library functions | Fastboot, bootmode, debug utilities |
| **`main/`** | Entry point | Main kaeru initialization |
| **`scripts/`** | Build system utilities | Kconfig, build helpers |
| **`utils/`** | Helper tools | Python utilities for patching and parsing |

### Architecture layer

The architecture layer handles low-level ARM operations:

- **`arm/cache.c`**: Cache management and memory barriers
- **`arm/ops.c`**: Atomic operations and CPU-specific functions
- **`arm/linker.lds.S`**: Linker script for payload layout

### Board support

Each vendor has a subdirectory containing device-specific board files:

```
board/
├── vendor1/
│   ├── board-device1.c
│   └── board-device2.c
├── vendor2/
│   └── board-device3.c
└── ...
```

Board files implement device-specific functions and configurations.

### Configurations

Device-specific configuration files define addresses, offsets, and device parameters:

```
CONFIG_BOOTLOADER_BASE=0x48000000
CONFIG_BOOTLOADER_SIZE=0xD4FF0
CONFIG_APP_ADDRESS=0x4801F2BC
CONFIG_FASTBOOT_CONTINUE=0x48021154
CONFIG_BOOTMODE_ADDRESS=0x480D75E4
...
```
### Library functions

The library contains core functionality used throughout kaeru:

| File | Purpose | Key Functions |
|------|---------|---------------|
| **`bootmode.c`** | Boot mode management | `get_bootmode()`, `set_bootmode()`, `show_bootmode()` |
| **`fastboot.c`** | Fastboot implementation | `fastboot_info()`, `fastboot_okay()`, `fastboot_register()` |
| **`common.c`** | Common utilities | `mtk_detect_key()`, `udelay()`, `print_kaeru_info()` |
| **`debug.c`** | Debug functionality | Debug output and logging |
| **`libc/`** | Standard C library functions | Memory and string operations |

## Available APIs

Kaeru provides several APIs for customizing device behavior.


### Debug API
With kaeru, you can debug your own code in several ways. It includes a debug library with multiple functions that will likely help you troubleshoot your board files or custom additions.

The first and most common debugging method is UART. This involves soldering wires to the phone's motherboard at the TX and RX pins, which is typically not ideal, as it also requires a USB-to-TTL adapter. Nevertheless, if you have access to UART, you can simply use the built-in `printf` function, and the output will appear in the serial console whenever the code is executed:
```c
void board_late_init(void) {
    printf("This will get printed to the UART console!\n");
}
```

> [!NOTE] 
> If your stock LK supports it (see `CONFIG_LK_LOG_STORE`), this will also write output to the `expdb` partition, which stores boot logs on non-legacy MediaTek devices. So even if you don’t have UART access, **`printf` might still be useful**.

If none of the above methods work for you, your last option, though not ideal, is to print messages directly to the screen using `video_printf`. It works similarly to the standard `printf` function, with the main difference being that it outputs to the display instead:
```c
void board_late_init(void) {
    video_printf("This will get printed to the screen!\n");
}
```
> [!WARNING] 
> Try not to overuse this function for heavy logging, as it can quickly fill the video buffer and potentially cause screen corruption or crashes.

In addition to standard printing functions, kaeru also provides hexdump utilities for easily dumping memory. The output is similar to running `hexdump -C file.bin`, showing both the ASCII representation and hexadecimal values in a readable format.

The following example dumps the first `0x200` bytes of LK and prints the output to both the UART console and the screen:
```c
void board_late_init(void) {
    // Cast CONFIG_BOOTLOADER_BASE to (void *) because the hexdump functions
    // expect a generic pointer type. This makes it clear that we're passing
    // a raw memory address rather than a typed object.
    video_hexdump((void *)CONFIG_BOOTLOADER_BASE, 0x200);
    uart_hexdump((void *)CONFIG_BOOTLOADER_BASE, 0x200);
}
```

### Fastboot API
One of the most interesting things you can do with this payload is implement your own fastboot commands. Due to the nature of the prebuilt `fastboot` binaries, you'll most likely need to prefix these commands with `oem`; otherwise, they won't be executable unless you build a custom client or use the raw fastboot protocol.

The function used to register these commands takes three parameters: the command prefix, a pointer to the function that handles the command, and a flag indicating whether the command can be used with a locked bootloader. **In this case, we always want the last parameter to be set to 1:**

```c
void cmd_custom(const char *arg, void *data, unsigned size) {
    fastboot_info("Processing custom command...");
    fastboot_okay("");
}

void board_late_init(void) {
    // Register command with security check disabled
    fastboot_register("oem custom", cmd_custom, 1);
}
```

### Boot mode API
Another thing you can take control of is the boot mode. MediaTek uses a specific enumeration to define the current boot mode, and kaeru includes this enumeration so you can easily reference all available modes:
```c
typedef enum {
    BOOTMODE_NORMAL = 0,
    BOOTMODE_META = 1,
    BOOTMODE_RECOVERY = 2,
    BOOTMODE_FACTORY = 4,
    BOOTMODE_ADVMETA = 5,
    BOOTMODE_ATEFACT = 6,
    BOOTMODE_ALARM = 7,
    BOOTMODE_POWEROFF_CHARGING = 9,
    BOOTMODE_FASTBOOT = 99,
    BOOTMODE_ERECOVERY = 101
} bootmode_t;
```

> [!WARNING]
> Some OEMs, such as Huawei, implement additional custom boot modes. For example, Huawei's eRecovery boot mode is included as a reference (`101`).

The boot mode is stored as a global variable in LK's memory at `CONFIG_BOOTMODE_ADDRESS`. For convenience, kaeru provides getter and setter functions to access and modify this variable:
```c
void board_late_init(void) {
    // Get the current boot mode from memory and show it
    bootmode_t mode = get_bootmode();
    show_bootmode(mode);

    // Set boot mode to recovery
    set_bootmode(BOOTMODE_RECOVERY);
    video_printf("Boot mode set to: %s\n", bootmode2str(BOOTMODE_RECOVERY));
}
```
> [!NOTE]
> If you prefer, you can always manage the boot mode using the low-level `WRITE32` and `READ32` macros (after all, that’s what the getter and setter functions use internally).


