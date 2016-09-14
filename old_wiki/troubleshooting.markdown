- [Corrupt eMMC](emmc)

- Orocos code compilation: 
  * rosws set ~/path_to_code: to be able to use 'make'
  * don't forget to do source ~/.bashrc when you added a new component
  * make -j4: to use all cores of your pc
  * make -B: to completely make the whole code again: can fix errors sometimes
  * When you get a clock skew warning with a fresh compilation you can neglect these
  * Internal compiler error: try a normal make, not make -j4 -B
  * Compiler errors: try a make clean or sudo make clean in the build folder or try sudo make

- Publishing data to Orocos ports:
  * Orocos can't work with uint8_t, so better use put data of the type int on ports
  * When putting vector data on ports it is necessary to set a data sample on the port after creation

- Device or resource busy while trying to export GPIO's: blacklist some drivers, see [here](http://forum.odroid.com/viewtopic.php?f=99&t=12262) and [here](http://odroid.com/dokuwiki/doku.php?id=en:xu3_hardware_gpio)