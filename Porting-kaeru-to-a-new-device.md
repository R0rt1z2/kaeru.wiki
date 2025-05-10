## Porting kaeru to a new device
This section of the wiki covers the process of adding support for a new device to kaeru. It also explains how to set up the necessary requirements and assumes that you have already verified your eligibility to load unsigned bootloaders.

### Setting up a development environment
Kaeru uses a build system similar to the Linux kernel one. To build kaeru, you'll need to set up a set of prerequisites.

> [!WARNING]
> To build kaeru, you must use a Linux-based system. While it may also work using WSL on Windows machines, this has not been officially tested so proceed at your own risk.

#### Debian / Ubuntu
```bash
sudo apt-get update
sudo apt-get install gcc-arm-linux-gnueabihf python3 python3-pip git make
```

#### Arch Linux
```bash
sudo pacman -Syu python git make # Usually not required.
yay -S arm-linux-gnueabihf-gcc-stage1 arm-linux-gnueabihf-gcc-stage2 arm-linux-gnueabihf-glibc arm-linux-gnueabihf-gcc 
```

Once you've installed the necessary requirements, simply clone the repository to any location you prefer:
```bash
git clone https://github.com/R0rt1z2/kaeru.git kaeru && cd kaeru
```

### Generating required files for your device
If your device is not yet supported by kaeru, you’ll need to start by creating the required device-specific files. This can be done either manually or by using the provided `setup.sh` script.

The script supports two modes: interactive and command-line. As the names suggest, the interactive mode will prompt you to enter details such as the device model, platform, and more, while the command-line mode expects all necessary information to be provided up front.

#### Interactive mode
To start the interactive mode, run the following command:
```bash
./setup.sh
```

This will prompt you for all the necessary information.

#### Command line mode
For this mode, you’ll need to provide all the required information when running the script:
```bash
./setup.sh -c CODENAME -m "DEVICE MODEL" -v VENDOR -l /path/to/lk.bin -s SOC_MODEL
```

These are the parameters the script expects you to provide:
- `-c, --codename`: Device codename (e.g., penangf)
- `-m, --model`: Device model (e.g., Motorola G13)
- `-v, --vendor`: Device vendor/brand (e.g., motorola)
- `-l, --lk`: Path to the LK image file
- `-s, --soc`: MediaTek SoC model (e.g., MT6765)
- `-d, --debug`: Enable debug output
- `-h, --help`: Show help message

