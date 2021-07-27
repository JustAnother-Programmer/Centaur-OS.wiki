In this guide you will find out how to run Centaur OS.

Resources needed:
- [QEMU](https://www.qemu.org/download/)

**How to run Centaur OS:**

**1.** Install QEMU for your host OS

**2.** Navigate to the release/raw folder in the repository

**3.** Download os.bin

**4.** Go into the terminal or command prompt and type ```qemu-system-i386 -hda <path to folder where os.bin is located>/os.bin```

Example usage of above command: ```qemu-system-i386 -hda C:/Users/Test/Downloads/os.bin```

This will launch the QEMU emulator with Centaur OS! You can now freely explore the operating system.

**Would you prefer to run Centaur OS on bare metal? See here [Bare metal guide](https://github.com/JustAnother-Programmer/Centaur-OS/wiki/Bare-metal-guide)**

