# Guition JC4880P443C_I_W_Y 4.3-inch firmware

Dutch CyberWorks build of XiaoZhi 2.5.3 for the **Guition JC4880P443C_I_W_Y**, ESP32-P4 revision 1.3, 16 MB flash.

- [Download the single merged firmware image](Guition_JC4880P443C_I_W_Y_ESP32P4_XiaoZhi_2.5.3_merged.bin)
- SHA-256: `d7795d1d48d0c1dfa6f96ab504c831deaa4f4249ccccf8ff16db8dff972dca3f`
- Flash address: **0x0**; SPI mode DIO, flash frequency 80 MHz, flash size 16 MB.
- The merged image includes a bootloader, partition table, OTA initialization, application, and assets from the previous board package. It does not contain a device NVS backup.

A second matching board was successfully flashed with this merged image. The application was tested on the first board. Theme and emoji assets come from an earlier package and may not match a particular device's current customization.

## Camera issues

The camera works, but in the tested indoor room its images remain dim, soft, grainy and sometimes hazy or purple. Color and exposure can vary across shots, and an overhead light can cause glare. The factory demo on another board also appeared grainy in the same setting. This firmware does not claim to fix these camera limitations.

## Flashing and setup

Check the exact board model before flashing. Choose the merged file and address `0x0` in Espressif's flash tool. If the serial connection is unstable, try 115200 baud. A merged flash can erase existing settings and partitions covered by the image; back up anything needed first.

After flashing, connect to Wi-Fi and configure the desired cloud service. An empty custom OTA URL falls back to the default XiaoZhi OTA service. Allow the board's new user to configure their own Wi-Fi and account.

This build is derived from [XiaoZhi ESP32](https://github.com/78/xiaozhi-esp32) and includes Dutch CyberWorks board-specific work. The [upstream MIT license](../licenses/XiaoZhi-MIT.txt) is included; other dependencies and assets may have their own licenses.
