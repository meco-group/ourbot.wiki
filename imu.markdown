## Summary

This sensor is actually a package of 3 sensors: accelerometer, gyroscope and magnetometer. There is also an integrated temperature sensor. With these measurements it is possible to determine the acceleration, angular velocity and orientation of the sensor (and the robot) in the world.

## Functionality of the component

- Set offset, scale and range
- Measure raw data
- Calibrate measured data
- Calculate roll, pitch, yaw angles
- Send out calibrated data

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



## Wiring scheme

See [wiring](wiring)

## Cooperates with

- Sensor3d.h
- [SPIDeviceInterface](spideviceinterface)