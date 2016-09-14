## Summary

This sensor is actually a package of 3 sensors: accelerometer, gyroscope and magnetometer. There is also an integrated temperature sensor. With these measurements it is possible to determine the acceleration, angular velocity and orientation of the sensor (and the robot) in the world.

The sensor is a LSM9DS0, connected to an Adafruit breakout board. The datasheet of the breakout board can be found [here] (https://learn.adafruit.com/downloads/pdf/adafruit-lsm9ds0-accelerometer-gyro-magnetometer-9-dof-breakouts.pdf). The datasheet of the sensor itself can be found [here](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/DM00087365.pdf)
Example code to interface the sensor can be found [here](https://github.com/adafruit/Adafruit_LSM9DS0_Library)

## Functionality of the component

- Set offset, scale and range
- Measure raw data
- Calibrate measured data
- Calculate roll, pitch, yaw angles
- Send out calibrated data, this happens in the updatehook of the IMU, which is executed by the IO-component
- The IO-component continuously offers data to all its slaves, the slaves pick off the data if they need it e.g. estimator asks the IO-component for measurements

## Properties

The properties are loaded from a .cpf file, which is written in XML. A higher level component will be responsible for loading the contents of the .cpf file into the IMU.

_acc_offset: User defined offset of accelerometer

_mag_offset: User defined offset of magnetometer

_gyr_offset: User defined offset of gyroscope

_tmp_offset: User defined offset of temperature sensor

_acc_scale:  User defined  scaling factor for accelerometer

_mag_scale:  User defined  scaling factor for magnetometer

_gyr_scale:  User defined  scaling factor for gyroscope

_tmp_scale:  User defined  scaling factor for temperature sensor

_acc_range:  Range for accelerometer

_mag_range:  Range for magnetometer

_gyr_range:  Range for gyroscope

_pin_accmag: Chip select pin of accelerometer and magnetometer

_pin_gyr:    Chip select pin of gyroscope

## Ports

_raw_imu_acc_port: accelerometer data input port

_raw_imu_gyr_port: gyroscope data input port

_raw_imu_mag_port: magnetometer data input port

_raw_imu_tmp_port: temperature data input port

_cal_imu_transacc_port: translational acceleration port

_cal_imu_dorientation_3d_port: angular velocity (3d) port

_cal_imu_orientation_3d_port: orientation (3d) port

_cal_imu_dorientation_port:  angular velocity around z-axis port

_cal_imu_orientation_port: orientation in x-y plane port

_cal_imu_temperature_port: temperature port

## How it works

The IMU has 6 pins (see also the explanation of SPI in [SPImaster](spimaster)):

  - Clock (SCL): synchronizes everything
  - MISO (SDOXM, SDOG): divided over two pins, one contains the output of the accelerometer and magnetometer (accmag), the other contains output of the gyroscope. Both are connected to each other since there can only be one output active at a time.
  - MOSI (SDA): data send to this port always contains a certain register to read from/write to first. The following data contains e.g. the range of the sensor, selection of the x-axis of the accelerometer,...
  - Chip select (CSXM, CSG): divided over two pins, one for the accmag, one for the gyroscope. If you want to read data from e.g. the gyroscope, the chip select of the gyroscope has to be pulled low.

About the code: 

- Shifting bits
`
LSM9DS0_ACCELRANGE_2G = (0b000 << 3) ` 
All registers of the accelerometer are set by 8-bit numbers. E.g. to set the range of the accelerometer you have to write a certain number to a certain register. The number that you will write consists of 8 bits, above you can see that only 3 bits will determine the range. These bits turn out to be bit 3, 4, 5, why? Since the number 0b000 (= binary 000) is shifted 3 bits to the left, starting from the rightmost bit (number 8). Meaning that they come in place 3,4,5. Suppose that we have xxxx xxxx and then put 0b000<<3 then this becomes xx00 0xxx.

- The values of output (measurements) are expressed as two's complement and as low and high parts 8 bit numbers, to get the full 16 bit number you have to concatenate them. This looks like: 

```
  uint8_t xlo = buffer[1]; //low  bit of x-measurement
  int16_t xhi = buffer[2]; //high bit of x-measurement
  uint8_t ylo = buffer[3];
  int16_t yhi = buffer[4];
  uint8_t zlo = buffer[5];
  int16_t zhi = buffer[6];

  // Shift values to create properly formed integer (low byte first)
  xhi <<= 8; xhi |= xlo;
  yhi <<= 8; yhi |= ylo;
  zhi <<= 8; zhi |= zlo;
```
About the magnetometer:

The magnetometer measures the magnetic field of the earth in 3 axis. These measurements can be used to calculate the heading of the sensor. But tilting of the sensor will have an influence on this calculations. So in practice you need to use the accelerometer measurements to compensate for sensor tilting while calculating the roll, pitch, yaw angles. Documentation can be found [here](https://www.pololu.com/file/download/LSM303DLH-compass-app-note.pdf?file_id=0J434) on page 19 and following. The heading will now be the angle w.r.t. the north pole.
To implement these formulas the accelerometer and magnetometer data was normalized. 

## Wiring scheme

See [wiring](wiring)

Note the need of a level shifter. The reason that you need a level shifter is that the Odroid pins give 1.8V on the output while the IMU works at 3.3V and is powered with 3.3-5V. The level shifter makes sure that e.g. the chip select signals are shifted from 1.8V to 3.3V.

## Cooperates with

- Sensor3d.h: This class describes a sensor which makes measurements in the 3D space. Each sensor has an ID, offset, scale, conversion factor (measurement units to SI-units). Raw data is written to the sensor, is then calibrated and is stored in the sensor's data field. There will be four instances of this class: accelerometer, gyroscope, magnetometer and temperature sensor.
- [SPIDeviceInterface](spideviceinterface)