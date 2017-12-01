# Hardware
## Overview
The picture below gives an overview of the hardware components inside an ourbot.

<div align="center">
<img src="figures/ourbot-inside.png" align="middle" width="40%" alt="Ourbot components"/>
</div>

* Odroid: This is the onboard computer, which performs the motion planning, pose control and estimation of the robot. A WiFi dongle is attached in order to communicate with it from a remote device.
* Teensy: This is a micro-controller which implements the low-level velocity control of the four DC motors and interfaces the encoders and IMU's.
* IMU (Inertial Measurement Unit): This device has onboard accelerometers, gyroscopes and a compass. Two IMU's are attached on the ourbot in order to acquire an accurate state estimation.
* Motor controller: This device contains H-bridges which steer the DC motors. One motor controller can steer two motors.
* DC motors: Each Mecanum wheel is directly connected to a DC motor.
* Battery: Everything is powered by a 24V battery.

## Component list

Component | Unit price (eur)
----------|------------
[Odroid XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825) | 93
[eMMC module 32 GB](http://hardkernel.com/main/products/prdt_info.php?g_code=G140470977486) | 46.25
[WiFi dongle](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G137447734369) | 7.55
[RP Lidar](http://www.robotshop.com/en/rplidar-360-laser-scanner.html) | 379.20
[Pololu motor drives](http://www.robotshop.com/eu/en/pololu-dual-dc-motor-driver-3a-5v-28v-mc33926.html) | 29.03
[Adafruit IMU](http://www.robotshop.com/eu/en/adafruit-lsm9ds0-9dof-2000-sec-16g-imu.html) | 25.54
[Teensy 3.1](http://www.robotshop.com/eu/en/teensy-31-usb-microcontroller-development-board.html) | 19.80
[Pololu set down 24V -> 5V 7A](http://www.robotshop.com/eu/en/bracket-pair-sharp-range-sensor-parallel.html) | 26.35
[4x Mecanum wheels 100m](http://www.robotshop.com/eu/en/100mm-mecanum-wheel-set.html) | 145.75
[Mecanum screw hub](http://www.robotshop.com/eu/en/set-screw-hub-6mm.html) | 13.06
[4x Maxon DC motors](doc/info/maxon_motor.pdf) | 1249.44
[LIPO battery](https://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=26760) | 24.41
[LIPO voltage checker](http://hobbyking.com/hobbyking/store/__45007__HobbyKing_8482_Lipoly_Low_Voltage_Alarm_2s_6s_EU_Warehouse_.html) | 2.70
[Camera See3Cam CU 40](https://www.e-consystems.com/OV4682-RGB-IR-USB3-camera.asp) | 140
## Mechanical drawings
This table gives an overview of al CAD drawings of the ourbot's frame parts.

Part | dft | pdf
-----|-----|-----
Base plate | [(dft)](doc/cad/baseplate.dft) | [(pdf)](doc/cad/baseplate.pdf)
Top plate | [(dft)](doc/cad/topplate.dft) | [(pdf)](doc/cad/topplate.pdf)
Motor holder 1 | [(dft)](doc/cad/u_profile_full_1.dft) | [(pdf)](doc/cad/u_profile_full_1.pdf)
Motor holder 2 | [(dft)](doc/cad/u_profile_full_2.dft) | [(pdf)](doc/cad/u_profile_full_2.pdf)
Motor holder 3 | [(dft)](doc/cad/u_profile_regular_1.dft) | [(pdf)](doc/cad/u_profile_regular_1.pdf)
Motor holder 4 | [(dft)](doc/cad/u_profile_regular_2.dft) | [(pdf)](doc/cad/u_profile_regular_2.pdf)
Motor hub | [(dft)](doc/cad/motorhub.dft) | [(pdf)](doc/cad/motorhub.pdf)
Battery plate | [(dft)](doc/cad/batteryplate.dft) | [(pdf)](doc/cad/batteryplate.pdf)
Battery holder | [(dft)](doc/cad/batteryhook.dft) | [(pdf)](doc/cad/batteryhook.pdf)

This table gives an overview of `svg` files that are ready for use on a laser cutter.

Part | svg
-----|-----
Wifi mount | [(svg)](doc/svg/wifi_mount.svg)
Teensy spacer | [(svg)](doc/svg/teensy_spacer.svg)
Motor driver spacer | [(svg)](doc/svg/motor_driver_mount.svg)
Camera mount | [(svg)](doc/svg/camera_mount.svg)
Markers | [(svg)](doc/svg/ourbot_markers.svg)
Basket | [(svg)](doc/svg/basket.svg)

A clean svg of the markers is found [here](doc/markers/marker.svg).

## Electrical drawings and wiring
This table gives an overview of the pcbs and spacers.

Part | gerber | pdf | spacer
-----|-----|-----|-----
Power board | [(gerber)](missing) | [(pdf)](doc/electronics/powerboard.pdf) | none
Teensy board | [(gerber)](missing) | [(pdf)](doc/electronics/teensy_breakout_board.pdf) | [(spacer)](doc/svg/teensy_spacer.svg)
Motor driver | - | - | [(spacer)](doc/svg/motor_driver_mount.svg)
Wifi antenna | - | - | [(spacer)](doc/svg/wifi_mount.svg)

The wiring of different components to the teensy microcontroller is as follows:

Motor | ID | EncA | EncB | In1 | In2 |  Current |
-----|-----|-----|-----|-----|-----|-----|-----
Front Left | 0 | 17 | 16 | 21 | 20 | A18
Front Right | 1 | 8 | 7 | 5 | 6 | A16
Rear Left | 2 | 19 | 18 | 23 | 22 | A17
Rear Right | 3 | 1 | 0 | 3 | 4 | A15

This information is also found in ourbot_hal.cpp.
