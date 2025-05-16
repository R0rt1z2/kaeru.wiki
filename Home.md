# かえる
This wiki explains how to use [kaeru](https://github.com/R0rt1z2/kaeru), covers its most important features, and provides detailed guides to help you get started.

## Table of contents
1. [Introduction](https://github.com/R0rt1z2/kaeru-private/wiki/Introduction)
   - [The origin of kaeru](https://github.com/R0rt1z2/kaeru-private/wiki/Introduction#origin)
   - [Who is kaeru for?](https://github.com/R0rt1z2/kaeru-private/wiki/Introduction#who-is-kaeru-for)
2. [Can I use kaeru on my device?](https://github.com/R0rt1z2/kaeru-private/wiki/Can-I-use-kaeru-on-my-device%3F)
   - [Background](https://github.com/R0rt1z2/kaeru-private/wiki/Can-I-use-kaeru-on-my-device%3F#background)
   - [Verifying if I can use kaeru](https://github.com/R0rt1z2/kaeru-private/wiki/Can-I-use-kaeru-on-my-device%3F#verifying-if-i-can-use-kaeru)
3. [Porting kaeru to a new device](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device)
   - [Setting up a development environment](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#setting-up-a-development-environment)
   - [Generating required files for your device](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#generating-required-files-for-your-device)
   - [Adjusting offsets / addresses](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#generating-required-files-for-your-device)
   - [Loading the image into Ghidra](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#loading-the-image-into-ghidra)
   - [Finding the correct boot mode address](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#finding-the-correct-boot-mode-address)
   - [Finding `app()` and its caller](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#finding-app-and-its-caller)
   - [Finding `platform_init()` and its caller](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#finding-platform_init-and-its-caller)
   - [Verifying other functions](https://github.com/R0rt1z2/kaeru-private/wiki/Porting-kaeru-to-a-new-device#verifying-other-functions)
4. [Customization and kaeru APIs?](https://github.com/R0rt1z2/kaeru-private/wiki/Customization-and-kaeru-APIs)
   - [Project structure](https://github.com/R0rt1z2/kaeru-private/wiki/Customization-and-kaeru-APIs#project-structure)
   - [Available APIs](https://github.com/R0rt1z2/kaeru-private/wiki/Customization-and-kaeru-APIs#project-structure)

## Start here
The next page introduces the project and provides a brief overview of its history.

**Continue: [Introduction](https://github.com/R0rt1z2/kaeru-private/wiki/Introduction)**