# Installation guide
## CasADi
Followed instructions [here](https://github.com/casadi/casadi/wiki/InstallationLinux). Installed CasADi with Ipopt and HSL linear solver.
## ROS & Orocos
Instruction on installation and first configurations, and workflow are written down [here](ros-orocos)

# Software guide
This section will contain information on how to use CasADi, ROS and Orocos. Some simple examples will be given.

## CasADi

Some basic information about CasADi syntax and usage can be found [here](http://casadi.sourceforge.net/users_guide/casadi-users_guide.pdf). Later we will also add some basic examples to this section.

## ROS

A good introduction to ROS can be found [here](http://wiki.ros.org/ROS/Tutorials).

## Orocos

A brief introduction to Orocos can be found [here](http://people.mech.kuleuven.be/~orocos/pub/stable/documentation/rtt/v2.6.x/doc-xml/orocos-user-manual.html).

[This page] (http://www.orocos.org/stable/documentation/rtt/v2.x/doc-xml/orocos-components-manual.html) contains a manual for component builders, including some simple examples.

If you are looking for examples, [this page](http://www.orocos.org/wiki/rtt/examples-and-tutorials) contains example code for the RTT.

### Examples

[HelloWorld example](helloworldEx)

[Send-Receive example](sendreceiveEx)

[Send-Receive with CORBA example](sendreceive_corbaEx)

# Coding style

## Files
Files should be named after the class they implement, fully in lower case, e.g sensor.h, imu.cpp, ... . Classes of which the name consists of 2 or more words should have file names with underscores to separate the words, e.g. analog_sensor.h, spi_driver.cpp, ... . 
As from a readability point of view it is good practice to not overload the header file, use it only to declare the class and not to implement it. All implementation, i.e. members, constructors and functions should be implemented in the source files (.c/.cpp).

## Classes
Class names should be written down in CamelCasing, e.g. AnalogSensor, MotorDriver, SPIDriver, ... . Acces specification should be done as follows: private, protected, public. 
Member variables should start with an _ and be written fully in lower case. Multiple words should be separated by _. Examples are _raw_data, _active, _cotor_controllers[4], ... .
Aim at maximum variable shielding by making all variables either private or protected and const if possible. Variables should be accessed via specific get and set methods.

Class methods should be written in camelCase where the first letter however is lower case, for example void calibrateAccelerometer(), bool detectWall(), float getRawAcceleration(), void setAccelerationScaling(), ... .
Methods designed to access member variables should start with a 'get', set methods should accordingly start with 'set'.

Definition of a constructor setting local variables should include the member variable name without the underscore. Suppose we want to set the member variable _my_member_variable, which should be initialized via the constructor. The constructor should look like this: 
MyClass(my_member_variable) : _my_member_variable(my_member_variable) {};

A class example:
my_example_class.h
```C++
#ifndef MY_EXAMPLE_CLASS_H
#define MY_EXAMPLE_CLASS_H

class MyExampleClass
{
private:
    const int _my_const_member_variable;
    int _my_member_variable;

public:
    MyExampleClass(int my_const_member_variable, int my_member_variable = 0);

    int getMyConstMemberVariable();
    int getMyMemberVariable();

    void setMyMemberVariable(int my_member_variable);
};

#endif MY_EXAMPLE_CLASS_H
```
my_example_class.cpp
```C++
#include <my_example_class.h>

MyExampleClass::MyExampleClass(int my_const_member_variable, int my_member_variable)
    _my_const_member_variable(my_const_member_variable),
    _my_member_variable(my_member_variable)
{
    //do nothing
}

int MyExampleClass::getMyConstMemberVariable(){ return my_const_member_variable; }
int MyExampleClass::getMyMemberVariable(){ return my_member_variable; }
void MyExampleClass::setMyMemberVariable(int my_member_variable){ _my_member_variable = my_member_variable; }
```

## OROCOS ports
Ports should be named after the data or event they carry and the type they are of. Examples hereof are \_lidar\_raw\_data\_inport, _analog_sensor_outport, _init_evport, ... . The port's name should comply with the variable name, i.e. _lidar_raw_data_inport should carry "lidar_raw_data_inport" as its name.