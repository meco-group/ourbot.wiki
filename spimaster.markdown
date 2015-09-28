## Summary

This component is responsible for all SPI communication. The component opens the SPI bus, makes all SPI settings and passes this information on to the SPI devices by using output ports.

## Functionality of the component

- Open the SPI bus, this gives a file descriptor which will be used for all SPI communication
- Close the SPI bus, destroys de file descriptor
- setSPIWordLength: bits per word
- setSPISpeed: this depends on your specific SPI components, the slowest one will determine the maximum speed
- setSPIMode: 0...3, the number depends on your SPI components, look in the data sheet to determine the correct mode

## Properties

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

SPI stands for Serial Peripheral Interface and is a kind of communication standard. The Odroid XU3-lite contains a specific SPI interface, located at /dev/spidev1.0. In fact, it is a realization of linux' spidev module. 

For every SPIdevice there is: 
  - Clock: which controls/times the whole communication
  - MISO: master in slave out, typically data which comes in from the SPI device (sensor) e.g. sensor data
  - MOSI: master out slave in, typically data sent from the master (odroid) to the SPI device (sensor) to make settings e.g. range 
  - Chip select: pin which selects if the sensor is read or not, or which part of the sensor is read e.g. accelerometer or gyroscope



## Cooperates with

[IMU](imu)

[SPIDeviceInterface](spideviceinterface)