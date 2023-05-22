AxOS is in BETA version. It is not recommended to launch the installation, until this message disappear !

**1. Flash your drive**

First of all, we need to flash a external drive (USB drive is better, 4Go>= capacity).
________________________________
*Windows*:
1. Download a flasher software, like Rufus or Balena Etcher.
2. Download the official ISO image of AxOS (can be found on the website or GitHub).
3. Flash the ISO Image on the USB drive. Follow the instructions of the software you chose.
________________________________
*Linux*:
It is also possible to use softwares, like Balena Etcher. But you also can use the command line:

1. Download the official ISO image of AxOS.
2. In a terminal, type `sudo dd if=path/to/iso of=/dev/sda bs=4k status=progress`. Be sure to replace `path/to/iso` to the path of the image you downloaded, and replace `sda` with your usb label.

**2. Boot with your flashed drive**

Now that the drive is ready, we have to use it to start the live session of AxOS.

With some computers, you can simply boot your computer with the flashed drive plugged in.
If it is not the case, you will have to enter the bios (click `echap` or `suppr`), and choose to boot on your drive.

After you booted on the drive, you will enter the Live Session of AxOS. Here, you can test AxOS, but some issues may be encountered, like no blur, or performances issues. This is completely normal, because some drivers are not loaded.

**3. Install on the disk**

You finally decided to install AxOS ? Then you will find an application named `"install system"`. Normally, this app start automatically at system live startup. You will just have to follow the instructions of the app.

________________________________

Congratulation! You installed AxOS :+1: 

If you have any ideas to upgrade AxOS, you can tell us on discord, or by emailing <LVArdox@proton.me>.