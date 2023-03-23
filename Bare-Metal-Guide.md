In this guide you will find out how to run Centaur OS on your own hardware.

**THIS TUTORIAL IS FOR LINUX**

**Note:* Depending on a number of factors Centaur may not boot depending on the hardware installed in your system.

If you do not want to take the risk or simply do not have a USB stick, see booting Centaur from [QEMU.](https://github.com/JustAnother-Programmer/Centaur-OS/wiki/Getting-up-and-running-with-Centaur-OS) 

Resources needed:
- [Copy of Centaur OS](https://github.com/JustAnother-Programmer/Centaur-OS/tree/main/release/raw)
- USB Stick (Please make sure you have nothing of value on here as it will all be wiped)
- Another computer (Optional)

**How to run Centaur OS on bare metal:**

**1.** Download the Centaur OS release bin file (See resources above)

**2.** Navigate to where you downloaded the bin file (e.g cd Downloads)

**3.** Plug the USB Stick into your computer

**4.** Run the command ```sudo fdisk -l``` to find your USB Stick (Its likely to appear as /dev/sdb)

**5.** Next run the command ```sudo dd if=./os.bin of=/dev/sdb```

**6.** Remove the USB stick and plug it into your other computer (Only if using another computer)

**7.** Enter the other computers BIOS and boot from the USB stick

**8.** Centaur OS should now boot once you save the changes in the BIOS and restart

**9.** To continue to use your computer without Centaur OS just simply change the boot device back to whatever your primary drive is

**10.** When you are done you will need to reformat your USB stick to use it normally again
