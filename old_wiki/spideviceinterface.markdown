## Summary

This is a pure virtual class which gives the interface of a SPI device. The component reads in the SPI settings and the file descriptor and uses these to do SPI communication. The SPI device interface contains functions to read and write bytes via SPI.

## Functionality of the component

- Read in the SPI settings and the file descriptor
- Update the SPI settings and the file descriptor
- read and write byte(s)
- init and clean up GPIO's

## Properties

/

## Ports
_fd_port: File descriptor input port

_spi_mode_port: SPI mode input port

_spi_speed_port: SPI speed input port

_spi_word_length_port: SPI word length input port

## How it works

readByte(), writeByte(), readBytes() and writeBytes() functions all make use of the function transfer(). Each of these functions will contain an address which tells where to write to/read from. This is determined by adding something to the address. In the datasheet it is seen that the first two bits of all the addresses are the same. That is because these first two bits determine read/write and single/multiple. If you want to write a single byte the address that you send is the location of the address (binary number) OR'ed with 00: 
```
reg = (reg | 0x00 | 0x00);
```
To read multiple bytes the command this gives the following:
```
reg = (reg | 0x80 | 0x40);
```

When executing readByte you will see two clocks, one while writing (the address) and one while reading.

Note that readByte and writeByte still require a 4 byte buffer, of which only the first byte is of importance.

## Cooperates with

- gpio.h: Linux file system has a feature that simplifies GPIO access. In Linux, memory is separated into two spaces, i.e., kernel space and user space. Kernel space is part of memory occupied by the kernel modules, device drivers and everything that is under kernel’s control, whilst user space is the memory area which all user applications use. Linux treats all devices as if they are files. For instance, GPIOs are just files to the Linux. Thus, accessing GPIOs is like reading/writing of/to these files. Usually these GPIO pins are in kernel space (i.e., directly managed by kernel modules), but there is an easy way to manage these pins from user space.
The feature to do GPIO access is called SYSfs. SYSfs exports information about devices and drivers from the kernel space to user space. For more information see [here] (https://www.kernel.org/doc/Documentation/gpio/sysfs.txt)