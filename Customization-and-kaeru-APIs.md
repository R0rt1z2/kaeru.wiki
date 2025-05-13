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

### Fastboot API

```c
// Register a custom fastboot command
// security_enabled: 0 = no security check, 1 = requires unlocked bootloader
void fastboot_register(const char *prefix, void (*handle)(const char *arg, void *data, unsigned sz),
                       unsigned char security_enabled);

// Send responses
void fastboot_okay(const char *reason);
void fastboot_fail(const char *reason);
void fastboot_info(const char *reason);

// Publish a fastboot variable
void fastboot_publish(const char *name, const char *value);
```

Example usage in a board file:
```c
void cmd_custom(const char *arg, void *data, unsigned size) {
    fastboot_info("Processing custom command...");
    fastboot_okay("");
}

void board_late_init(void) {
    // Register command with security check disabled
    fastboot_register("oem custom", cmd_custom, 0);
}
```

### Boot mode API

```c
// Boot mode enumeration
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

// Get current boot mode
bootmode_t get_bootmode(void);

// Set boot mode
void set_bootmode(bootmode_t mode);

// Convert boot mode to string
const char* bootmode2str(bootmode_t mode);

// Display boot mode on screen
void show_bootmode(bootmode_t mode);
```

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


