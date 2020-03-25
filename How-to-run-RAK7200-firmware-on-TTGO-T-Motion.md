## Instructions

For the time being RAK 7200 firmware does not support AcSiP S76G USB port on PA11/PA12 pins.<br>
However, it operates nicely over PA9/PA10 UART pins:

<br>

![](https://github.com/lyusupov/POST_S76G/raw/master/documents/images/t-motion-30.jpg)

<br>

To proceed with further steps you need to connect your T-Motion with a USB-Serial adapter and install all drivers necessary. 

1. Take most recent RAK7200 bootloader and firmware binaries from [this location](https://downloads.rakwireless.com/en/LoRa/RAK7200-Tracker/Firmware/)
2. Follow [these RAK instructions](https://doc.rakwireless.com/rak7200-lora---tracker/burning-the-bootloader) and put serial bootloader into T-Motion's flash memory
3. Then proceed with [these instructions](https://doc.rakwireless.com/rak7200-lora---tracker/upgrading-the-firmware) to install the RAK 7200 firmware itself

Once the process is complete, the T-Motion is able to successfully boot the RAK firmware for 7200 LoRaWAN tracker:<br>

![](https://github.com/lyusupov/POST_S76G/raw/master/documents/images/t-motion-6.jpg)

It is also known to work nicely with genuine [RAK SERIAL PORT TOOL](https://downloads.rakwireless.com/en/LoRa/Tools/) as well:

![](https://github.com/lyusupov/POST_S76G/raw/master/documents/images/rak7200-1.JPG)

## Known issues and limitations

- T-Motion does not have status LEDs, so this RAK7200 functionality will not work
- 9 DOF sensor function will not work too unless you connect a proper MPU9250 module, like this one:

![](https://github.com/lyusupov/POST_S76G/raw/master/documents/images/mpu9250.jpg)
 