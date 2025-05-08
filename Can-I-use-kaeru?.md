## How to check if I can kaeru
This section of the wiki explains how to determine whether your device is eligible to run kaeru.

> 

### Background
As stated in the project's initial README, **this payload only supports unfused ARMv7 MediaTek devices**. Before proceeding to the next page, which explains how to set up a development environment for kaeru, it's important to first confirm whether your device can boot unsigned bootloaders. This will help prevent the risk of bricking your device and save you time.

To understand how this works, we need to know how, why, and when LK is verified, and by whom. This is where knowledge of the MediaTek bootchain becomes useful.

On MediaTek devices, the Preloader (primary bootloader) is responsible for loading and verifying the integrity of the LK image. On non-legacy MediaTek devices, the LK partition contains two headers, cert1 and cert2, which the Preloader uses to verify the image. On most devices, if the LK partition is altered, the Preloader refuses to boot the image, and the device falls back to BootROM mode (if available).

Whether or not images are verified is controlled by something called the _sec policy_, [which is bundled into the Preloader itself](https://github.com/svoboda18/preloader/blob/main/platform/mt6768/src/security/inc/sec_policy_config4.h). I'm not 100% sure, but I believe the Preloader's verification process works differently. The BootROM will attempt to verify the Preloader if the SBC fuse is blown; otherwise, it will accept any Preloader image.

As far as I can tell, the security policy supports three different modes (or at least, these are the ones I've identified so far):

* **Never verify:** Images are never verified, even if the bootloader is locked. This mode is quite rare but still present on quite a few Chinesebrand phone(s).
* **Verify only when the bootloader is locked:** Images are verified as long as the bootloader's unlock status is set to `false` in `seccfg` (locked bootloader).
* **Always verify, no matter what:** As the name implies, **__images are always verified regardless of the bootloader state__**. If your device uses this policy for LK, you can forget about using kaeru.

These security policies are usually determined by the ODM (Original Design Manufacturer) of the device, rather than the brand itself. For example, many Nokia phones use Type 1, while others use Type 3. The key difference lies in the company that actually manufactured the phone, such as Huaqin, Longcheer, Tinno, and others.

### Verifying if my device is elegible
> [!CAUTION]
> If your device uses the third security policy type, **IT WILL MOST LIKELY BRICK WITH THIS METHOD**, so make sure you have a reliable way to recover it. As always, I am not responsible for any damage caused to your device(s). Proceed at your own risk.