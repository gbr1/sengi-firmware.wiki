To upload a new firmware you need a **STLink v2** or newer programmer or a **ST Nucleo64 board**.<br>

***NOTE: In following steps a ST Nucleo 64 board is used.***

<br>

# Uploading steps

### 1. Connect the Nucleo to Sengi board.
    Remove STlink jumpers.
    Using some Female-Female cables connect CN4 pins, from 2 to 5, to Sengi as shown in photo.

![connections](https://user-images.githubusercontent.com/9216366/68541842-bd14d380-03a4-11ea-815d-438b7de2de57.jpg)

### 2. Connect Nucleo to your computer.
    Plug usb cable into your computer and into the Nucleo board.

### 3. Turn on Erwhi robot or just the Sengi.<br>
    You can power Sengi by turning on Erwhi robot.
    If you are working on standalone Sengi board you can power it from exposed pins +5V and GND.

### 4. Upload firmware
    In PlatformIO, press **CTRL+ALT+U**, or the upload button, to flash new firmware to Sengi board.
    If everything is correct you should see an "Firmware uploaded correctly" message in yellow in PlatformIO terminal.