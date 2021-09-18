## Hardware

* Products
    * [LilyGO&#174; T-Impulse](https://s.click.aliexpress.com/e/_AVK1N4) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
    * [TTGO T-Motion](http://www.lilygo.cn/prod_view.aspx?Id=1254) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * [AcSiP S76GXB Developer Kit](https://techship.com/products/acsip-s76gxb-developer-kit/)
    * [RAK 7200 tracker](https://store.rakwireless.com/products/rak7200-lora-tracker)

* Components
    * STM32L073RZ [overview](https://www.st.com/en/microcontrollers-microprocessors/stm32l073rz.html) , [unofficial](http://stefanfrings.de/stm32/stm32l0.html) (DE) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * Semtech SX1276 [overview](https://www.semtech.com/products/wireless-rf/lora-transceivers/sx1276)
    * Sony CXD5603GF [specs](https://www.sony-semicon.co.jp/e/products/lsi/gps/product.html) , [commands set](https://developer.sony.com/develop/spresense/developer-tools/get-started-using-nuttx/nuttx-developer-guide#_application_examples) , [datasheet](https://github.com/Xinyuan-LilyGO/LilyGO-T-Motion/blob/master/datasheet/CXD5603GF_UsersManual_E_013_TianQin.pdf)

* Designs
    * [S76G Application Note](https://github.com/Xinyuan-LilyGO/TTGO-T-Watch/files/3567409/S76G.Application.Note_Ver.C_20190403.pdf)
    * TTGO T-Motion [schematics](https://github.com/Xinyuan-LilyGO/LilyGO-T-Beam/blob/master/schematic/T-Motion.pdf) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * NUCLEO-L073RZ [schematics](https://www.st.com/en/evaluation-tools/nucleo-l073rz.html#resource)

## Software

* Firmware
    * [Factory](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/STM32/S76G/factory)
    * [TTGO T-Motion and  T-Impulse Power-on Self Test (Arduino sketch)](https://github.com/lyusupov/POST_S76G) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * [SoftRF Dongle Edition](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * [TTN Mapper](https://github.com/lyusupov/ttgo-tmotion-ttn-tracker) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * [A GNSS and LoRa demo sketch for PlatformIO](https://github.com/lewisxhe/Acsip-S7XG_GPS-speedometer). Created by [Lewis He](https://github.com/lewisxhe) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * [Port of Dragino LGT-92 firmware](https://github.com/lyusupov/STM32CubeExpansion_LRWAN_V1.1.4) <sup>1</sup>
    * [How to run RAK7200 firmware on TTGO T-Motion](https://github.com/lyusupov/POST_S76G/wiki/How-to-run-RAK7200-firmware-on-TTGO-T-Motion)

* Firmware tools
    * [STM32CubeProg](https://www.st.com/en/development-tools/stm32cubeprog.html)
    * [DfuSe Demo](https://www.st.com/en/development-tools/stsw-stm32080.html#overview)
    * [dfu-util](http://dfu-util.sourceforge.net/) ( [tips for Windows 64-bit](https://www.hanselman.com/blog/HowToFixDfuutilSTMWinUSBZadigBootloadersAndOtherFirmwareFlashingIssuesOnWindows.aspx) ) 

* Compiler and runtime
    * [MicroPython](http://micropython.org/stm32/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

* AcSiP SDK
    * [S7x**G**](https://github.com/lyusupov/POST_S76G/tree/master/extras/SDK) (ZIP)
    * [S7xS](https://github.com/leotseng1977/s7678s_ping_pong_sdk)

* Libraries
    * [Arduino library for genuine S7xG commands set](https://github.com/lewisxhe/S7xG_Library)
    * One more [Arduino S7XG Library](https://github.com/xoseperez/s7xg)
    * [few application examples for S76**S**](https://github.com/pinyadaj/Lib_ACSip-S76s)
    * [one more library for S76**S**](https://github.com/iDemoLive/CAT-Lora-libraries)

<sup>1</sup> - this firmware development has "_work in progress_" status

## Forums

* [The Things Network. RAK 7200 tracker](https://www.thethingsnetwork.org/forum/t/rak-7200-tracker/28940)
* [RAK forum topic](https://forum.rakwireless.com/t/rak7200-node-gps-tracker/658)