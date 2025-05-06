# Table of Contents
1. [Introduction](#introduction)
   - [Origin](#origin)

## Introduction

Kaeru is a powerful tool that provides arbitrary code execution on MediaTek bootloaders. This utility gives you full control over the LK (Little Kernel) bootloader on ARMv7 devices, enabling significant customization of the boot process.

You can add your own fastboot commands, remap key combinations, remove those annoying bootloader warnings, and more. It's essentially a gateway into the earliest stages of your device's boot sequence.

> [!WARNING]
> Modifying bootloader images carries significant risks. Improper use can permanently brick your device. This tool is intended for experienced users who understand the implications of low-level system modifications.

### Origin
You might be wondering why this project is called kaeru. I'm a bit obsessed with frogs, they're my favorite animals. Kaeru means "frog" in Japanese, and I thought it was a fitting name for a project where you keep jumping between the bootloader and the payload, back and forth, like a frog in motion.

The project began in 2023, inspired by amonet's LK payload. Amonet used an exploit to load a payload at runtime that could patch certain lock checks, and thus unlock the bootloader on otherwise locked devices.

While amonet targeted locked devices, the original kaeru was designed for unfused devices, offering a way to modify the bootloader without needing an exploit. The first version only supported a single device model and wasn't particularly flexible.

After two years of development, kaeru was completely rewritten with its current structure; cleaner, more generic, and supporting a wider range of devices.
