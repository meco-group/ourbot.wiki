## Summary

This component is responsible for all SPI communication. The component opens the SPI bus, makes all SPI settings and passes this information on to the SPI devices by using output ports.

## Functionality of the component

- Open the SPI bus, this gives a file descriptor which will be used for all SPI communication
- Close the SPI bus, destroys de file descriptor
- setSPIWordLength: bits per word
- setSPISpeed: this depends on your specific SPI components, the slowest one will determine the maximum speed
- setSPIMode: 0...3, the number depends on your SPI components, look in the data sheet to determine the correct mode

## Properties

The properties are loaded from a .cpf file, which is written in XML. A higher level component will be responsible for loading the contents of the .cpf file into the SPIMaster.

_device

_mode

_bits

_speed


## Ports

_fd_port: File descriptor output port

_spi_mode_port: SPI mode output port

_spi_speed_port: SPI speed output port

_spi_word_length_port: SPI word length output port

## How it works

SPI stands for Serial Peripheral Interface and is a kind of communication standard. The Odroid XU3-lite contains a specific SPI interface, located at /dev/spidev1.0. In fact, it is a realization of linux' spidev module. Some documentation on this can be found [here](https://www.kernel.org/doc/Documentation/spi/spi-summary) and [here](https://www.kernel.org/doc/Documentation/spi/spidev). The source code of spidev can be found [here](https://github.com/hardkernel/linux/blob/odroid-3.8.y/drivers/spi/spidev.c), documentation on spidev can be found [here](http://lxr.free-electrons.com/source/include/uapi/linux/spi/spidev.h). Information about how to install the SPI interface on the Odroid can be found [here](http://odroid.com/dokuwiki/doku.php?id=en:xu3_hardware_spi). This webpage also contains example code to send a SPI message. Note that it is important to initialize all variables of the tr struct. The type of SPI that is used is full duplex SPI, meaning that sending and receiving is done sequentially i.e. send byte 1, receive byte 1, send byte 2,... Also note that to be able to read n bytes you also need to write (nonsense) n bytes.

For every SPIdevice there is: 
  - Clock: which controls/times the whole communication
  - MISO: master in slave out, typically data which comes in from the SPI device (sensor) e.g. sensor data
  - MOSI: master out slave in, typically data sent from the master (odroid) to the SPI device (sensor) to make settings e.g. range 
  - Chip select: pin which selects if the sensor is read or not, or which part of the sensor is read e.g. accelerometer or gyroscope part of the IMU.

To steer a SPI device you will need to use the GPIO-pins on the expansion header of the Odroid. Information about the meaning of each pin can be found [here](http://odroid.com/dokuwiki/doku.php?id=en:xu3_hardware#expansion_connectors). The necessary pins for SPI are: SPI_1.MOSI, SPI_1.MISO, SPI_1.CLK. Note that the chip select is missing here, we will create our own chip select by using a GPIO. These GPIO numbers are displayed in the overview as e.g. XE.INT13 GPX1.5 (#21). This means that the GPIO number is 21. The GPIO's are located on a specific chip and need to be exported to make them accessible. For more info about using GPIO's see [here](spideviceinterface).  

A first test would be to steer a LED ([see](http://forum.odroid.com/viewtopic.php?f=80&t=4894)). First connect to the Odroid by using SSH.

```
cd /sys/class/gpio/
echo 173 > export  //export the gpio
cd gpio173
echo out > direction //make the gpio an output pin
echo 0 > value //set pin low
echo 1 > value //set pin high
```

Or via a .c file:

```
First export gpio 173and make it an output pin.

#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    
    FILE *zero, *one;
    zero = fopen("/sys/class/gpio/gpio173/value", "w");
    one = fopen("/sys/class/gpio/gpio173/value", "w");

    while(1) {
        fputs("0\n", zero);
        fflush(zero);
        sleep (1);
        fputs("1\n", one);
        fflush(one);
        sleep(1);
    }
}
```

Exporting GPIO pins is only allowed to root users by default. On the other hand the export and unexport commands are also only for root users. Finally the folder /dev/spidev1.0, which contains the SPI-bus also requires root permissions to use. That is why we need to change these permissions. This is done by the script launchSPI.sh, which is located in the home directory. The script is added to the ~/.bashrc, so executed at startup of the Odroid. Contents:

```
#! /bin/bash
sudo chmod 606 /dev/spidev1.0
sudo chmod 606 /sys/class/gpio/export
sudo chmod 606 /sys/class/gpio/unexport
sleep 1
echo 18 > /sys/class/gpio/export
sleep 1
sudo chmod 606 /sys/class/gpio/gpio18/value
sudo chmod 606 /sys/class/gpio/gpio18/direction
echo 21 > /sys/class/gpio/export
sleep 1
sudo chmod 606 /sys/class/gpio/gpio21/value
sudo chmod 606 /sys/class/gpio/gpio21/direction 
```
## Cooperates with

[IMU](imu)

[SPIDeviceInterface](spideviceinterface)