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

void board_init(void) {
    // Register command with security check disabled
    fastboot_register("oem custom", cmd_custom, 0);
}
```

Implementation details:
```c
// fastboot.c shows direct calls to original LK functions
void fastboot_info(const char *reason) {
    ((void (*)(const char *))(CONFIG_FASTBOOT_INFO_ADDRESS | 1))(reason);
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

Implementation details:
```c
// bootmode.c shows direct memory access
bootmode_t get_bootmode(void) {
    return READL(CONFIG_BOOTMODE_ADDRESS);
}

void set_bootmode(bootmode_t mode) {
    WRITEL(CONFIG_BOOTMODE_ADDRESS, mode);
}
```
### Debug API
Kaeru provides two main ways to debug your code:

1. **Serial Console Output (`printf`)**:
   - Always outputs to UART serial console
   - If `CONFIG_LK_LOG_STORE` is defined and enabled, it also writes to `expdb`
   - Useful when you have UART access to the device
   
   ```c
   // If LK_LOG_STORE is enabled, this appears in both UART and expdb
   printf("Debug message: value = %d\n", some_value);
   ```

2. **Screen Output (`video_printf`)**:
   - Displays text directly on the device screen
   - Useful when UART is not available
   - Requires `CONFIG_VIDEO_PRINTF_ADDRESS` to be defined
   
   ```c
   // This text appears on the device screen
   video_printf("Current boot mode: %s\n", bootmode2str(get_bootmode()));
   ```

3. **Hexdump Support**:
   ```c
   // Dump memory to UART
   uart_hexdump(buffer, sizeof(buffer));
   
   // Dump memory to screen
   video_hexdump(buffer, sizeof(buffer));
   ```


