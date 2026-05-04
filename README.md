# openipcmonster-camduck-x-xn
OpenIPC Custom Build for Camduck X
<img width="1200" height="1200" alt="1-Socket_Camera-Show" src="https://github.com/user-attachments/assets/7e761dc2-df5e-4b41-a3d4-02367b513a8d" />

OpenIPC for Camduck X/XN

The Camduck X and XN are concealed 2K cameras hidden in a wall socket extender. Both versions have:
-Goke GK7202V300 chipset
-Galaxycore GC2053 sensor
-8mb SPI flash
-ATBM6012B-X WiFi/Bluetooth via USB bus

This camera required a severe rewrite of it's WiFi drivers - the build uses "atbm-wifi" instead of what would seem the more obvious "atbm60xx" because the chip is 6012B-X. 
This driver needed to be compiled standalone - neither of the 2 ATBM drivers can be compiled in a build environment properly despite what OpenIPC's authors may say. 
The script to make WiFi work on boot was expecially difficult to make work. This build is the product of hours and hours of work, studying the build environments provided by OpenIPC (builder and the firmware repo).
4 Camduck X's were sacrificed in pursuit of this build.

Installation of this build requires teardown of the camera to gain access to it's UART interface for now - progress is being made on an SD card installer which will work for all common Camduck cameras. 

The X and XN are different models only in that XN has night vision and a lens attached to the sensor. More work will be needed for a complete build for the XN - common components of the current build should work but there will be issues with auto focus etc. 

INSTALLATION INSTRUCTIONS:
1. Tear down the camera. The camera is held together with MANY extremely low quality Phillips head screws dotted around the back of the body. Pry off the front of the camera lightly, be aware of the flex cables between the sensor and the body and the WiFi antenna.
2. Carefully set the camera up for UART connection. The camera mainboard is powered by leaching 5V off of the 110v plugs interface. This means you will need to ensure the JST plugs for power stay connected between the main device and camera mainboard without accidentally tearing the JST 5V power socket off the main device board.
3. The UART interface is just two tiny copper pads labeled RX and TX near the Goke CPU. Connect your RX probe to TX and TX probe to RX, then ground by using the SD card enclosure or the copper pad on the WiFi interface closest to the top left corner.
4. Connect via serial interface. The login for the camera is "root" and the password is "runtop10", but you will be skipping that by spamming the Esc key to enter into U-Boot. You should see a "goke:" prompt.
5. Flash the OpenIPC bootloader:
mw.b 0x42000000 0xff 0x50000
fatload mmc 0:1 0x42000000 u-boot-gk7202v300-universal.bin
sf probe 0; sf lock 0;
sf erase 0x0 0x50000; sf write 0x42000000 0x0 0x50000
reset
Run "run setnor8m" - camera will need to have OpenIPC U-Boot interrupted with Ctrl-C.

2. Flash UImage and rootfs:
mw.b 0x42000000 0xff 0x200000
fatload mmc 0:1 0x42000000 uImage.gk7202v300
sf probe 0; sf lock 0;
sf erase 0x50000 0x200000; sf write 0x42000000 0x50000 ${filesize}

mw.b 0x42000000 0xff 0x500000
fatload mmc 0:1 0x42000000 rootfs.squashfs.gk7202v300
sf probe 0; sf lock 0;
sf erase 0x250000 0x500000; sf write 0x42000000 0x250000 ${filesize}

sf erase 0x750000 0xb0000
reset

3. Set your Wifi network and password via envs:
    fw_setenv wlanssid "YourSSID"                                                                                                                                                                                                                                                                                                                        
  fw_setenv wlanpass "YourPassword"

And you will have a running OpenIPC Camduck X. 
