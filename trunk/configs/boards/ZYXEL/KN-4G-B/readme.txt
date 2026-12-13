The GPIO mapping in board.h properly connects the front-panel LEDs
when using the /uboot/mips/profiles/zyxel_kn-lite/uboot.img bootloader.

Stock bootloader limitation: Just like on the Zyxel Keenetic Lite, flashing a firmware image
larger than 5,177,344 bytes on the original stock bootloader puts the router
into a bootloop (see trunk/configs/boards/ZYXEL/KN-LITE/readme.txt).
Updating to zyxel_kn-lite/uboot.img resolves this limit (allowing images up to 7,798,784 bytes).
