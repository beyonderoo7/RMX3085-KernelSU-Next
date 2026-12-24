KernelSU-Next for Realme 8 (RMX3085)

<p align="center">
  <img src="https://img.shields.io/badge/Device-Realme%208%204G-blue">
  <img src="https://img.shields.io/badge/Kernel-4.19-orange">
  <img src="https://img.shields.io/badge/Root-KernelSU--Next-green">
  <img src="https://img.shields.io/badge/Status-Experimental-red">
</p>Unofficial KernelSU-Next integration for Realme 8 4G (RMX3085) running Debloated Realme UI 4 (F.10).

---

📱 Device Information

Property| Details
Device| Realme 8 4G
Codename| RMX3085
ROM| Debloated Realme UI 4 (F.10)
Kernel| Linux 4.19
Root Solution| KernelSU-Next
Build| Unofficial

✨ Features

- KernelSU-Next kernel integration
- Custom patched boot image
- Compatible KernelSU-Next Manager included
- Built for Realme 8 (RMX3085)

📥 Downloads

"⬇️ Download Latest Release" (https://github.com/beyonderoo7/RMX3085-KernelSU-Next/releases/latest)

Release Assets

File| Description
"boot-ksunext.img"| KernelSU-Next-enabled boot image
"KernelSU_Next_v3.4.2-405-gb810f4c6_33760-release.apk"| KernelSU-Next Manager

⚙️ Requirements

- Realme 8 4G (RMX3085)
- Unlocked bootloader
- ADB and Fastboot
- Original boot image backup
- At least 50% battery

🚀 Installation Guide

Step 1: Download Files

Download the following files from the latest release:

- "boot-ksunext.img"
- KernelSU-Next Manager APK

Step 2: Enter Fastboot Mode

Connect your phone to a computer and boot into Fastboot Mode.

Step 3: Flash Boot Image

Open a terminal or command prompt in the folder containing the boot image.

fastboot devices
fastboot flash boot boot-ksunext.img
fastboot reboot

Step 4: Install KernelSU-Next Manager

Install the downloaded APK on your phone.

Open KernelSU-Next Manager and check whether KernelSU-Next is detected.

Step 5: Verify Installation

- Open KernelSU-Next Manager.
- Check kernel integration status.
- Verify that KernelSU-Next is working correctly.

⚠️ Important Warnings

- This is an unofficial and experimental build.
- Intended for the specified device and compatible ROM/kernel configuration.
- Always back up your original boot image.
- Flashing incompatible images may cause bootloops.
- Do not flash on other devices.
- Flash at your own risk.

🔄 Recovery

If your device fails to boot, restore your original boot image using Fastboot:

fastboot flash boot boot-original.img
fastboot reboot

Replace "boot-original.img" with your actual backup filename.

🤝 Credits

- "KernelSU-Next" (https://github.com/KernelSU-Next/KernelSU-Next)
- Realme 8 kernel source contributors
- RMX3085 development community
- All developers and testers involved

📌 Disclaimer

This project is unofficial and is not affiliated with Realme or the official KernelSU-Next developers.

No warranty is provided. Always maintain a working backup before flashing.

---

<p align="center">
  <b>Made for Realme 8 (RMX3085) ❤️</b>
</p>
-SPECIAL THANKS TO HOWWOF
