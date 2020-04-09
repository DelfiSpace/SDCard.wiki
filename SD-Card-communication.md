The SD Card is expected to be used in SPI mode to simplify the interface with the [MCU](https://github.com/DelfiSpace/Delfi-PQ/wiki/Microcontroller) and this section explains how to set up communication between the two.

# SPI communication

The SD Card, by default, is set in SD mode at start-up and needs to be configured for SPI mode. This is explained [here](http://elm-chan.org/docs/mmc/mmc_e.html).

Detailed documentation on the SD Card standard can be found [here](https://github.com/DelfiSpace/SDCard/wiki/Part1_Physical_Layer_Simplified_Specification_Ver7.10.pdf).

Manufacturer-specific specifications can be found below for the different suppliers:
* [SanDisk](https://github.com/DelfiSpace/SDCard/wiki/ProdManualSDCardv1.9.pdf) 
* [Kensington](https://github.com/DelfiSpace/SDCard/wiki/SDCIT-specsheet-64gb_us.pdf)
* [Transcend](https://github.com/DelfiSpace/SDCard/wiki/DATASHEET_CMP-SDXC10-64G.pdf)

# File System

Different file-systems are available for SD Cards and the selection requirements are reported below:
* Power-loss resilience
* Small FLASH / RAM usage

Some examples of File systems could be:
* [LittleFS](https://github.com/ARMmbed/littlefs)
* [lwext4](https://github.com/gkostka/lwext4)