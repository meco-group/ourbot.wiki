## Summary

This sensor is actually a package of 3 sensors: accelerometer, gyroscope and magnetometer. There is also an integrated temperature sensor. With these measurements it is possible to determine the acceleration, angular velocity and orientation of the sensor (and the robot) in the world.

## Functionality of the component

- Set offset, scale and range
- Measure raw data
- Calibrate measured data
- Calculate roll, pitch, yaw angles
- Send out calibrated data

## Properties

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



## Wiring scheme

See [wiring](wiring)

## Cooperates with

- Sensor3d.h
- [SPIDeviceInterface](spideviceinterface)