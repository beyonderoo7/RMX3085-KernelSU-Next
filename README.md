KernelSU-Next for Realme 8 (RMX3085)

"Device" (https://img.shields.io/badge/Device-Realme%208-blue)
"Kernel" (https://img.shields.io/badge/Kernel-4.19-orange)
"Root" (https://img.shields.io/badge/Root-KernelSU--Next-green)
"Status" (https://img.shields.io/badge/Status-Experimental-red)

Unofficial KernelSU-Next integration for Realme 8 4G (RMX3085).

📱 Device Information

Property| Details
Device| Realme 8 4G
Codename| RMX3085
ROM| Modified DRUI F.10
Kernel| Linux 4.19
Root Solution| KernelSU-Next
Build| Unofficial

✨ Features

- KernelSU-Next kernel integration
- Custom boot image
- Compatible KernelSU-Next Manager included
- Designed for Realme 8 RMX3085

📥 Downloads

"Download Latest Release" (../../releases/latest)

Release assets:

File| Description
"boot-ksunext.img"| KernelSU-Next patched boot image
"KernelSU_Next_v3.4.2-405-gb810f4c6_33760-release.apk"| KernelSU-Next Manager

⚙️ Requirements

- Realme 8 4G (RMX3085)
- Unlocked bootloader
- ADB and Fastboot
- Original boot image backup
- At least 50% battery

🚀 Installation

1. Flash Boot Image

Download "boot-ksunext.img" and enter Fastboot Mode.

fastboot devices
fastboot flash boot boot-ksunext.img
fastboot reboot

2. Install KernelSU-Next Manager

Install the included APK:

"KernelSU_Next_v3.4.2-405-gb810f4c6_33760-release.apk"

Open the Manager and check whether KernelSU-Next is detected.

3. Verify Installation

- Open KernelSU-Next Manager.
- Check kernel integration status.
- Verify that KernelSU-Next is working correctly.

⚠️ Warnings

- Experimental and unofficial build.
- Intended for the specified device and compatible ROM/kernel configuration.
- Always back up your original boot image.
- Incompatible images can cause bootloops.
- Flash at your own risk.

🔄 Recovery

If your device fails to boot, restore your original boot image:

fastboot flash boot boot-original.img
fastboot reboot

🤝 Credits

- "KernelSU-Next" (https://github.com/KernelSU-Next/KernelSU-Next)
- Realme 8 kernel source contributors
- RMX3085 development community

📌 Disclaimer

This project is unofficial and is not affiliated with Realme or the official KernelSU-Next developers.

No warranty is provided. Always maintain a working backup.

---

Made for Realme 8 (RMX3085) ❤️
