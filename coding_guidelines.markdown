# Coding Tips & Tricks

## Coding tips
- Looking for a good C++ tutorial? Visit www.learncpp.com

- Using lua inside Orocos? Visit http://www.orocos.org/wiki/orocos/toolchain/luacookbook

- In our code we often use `std::vector<T>`'s. This because it is a user-friendly way of defining dynamic array's and because it is supported by Orocos for real-time data transport. A good introduction/tutorial to `std::vector<T>` can be found [here](http://www.codeguru.com/cpp/cpp/cpp_mfc/stl/article.php/c4027/C-Tutorial-A-Beginners-Guide-to-stdvector-Part-1.htm).

- Using inheritance in Orocos? To inherit from an Orocos component you need to make a library of it. This is done by adding at the bottom of the .cpp file: ORO_CREATE_COMPONENT_LIBRARY() and ORO_LIST_COMPONENT_TYPE(MASTER_COMPONENT) (instead of ORO_CREATE_COMPONENT(COMPONENTNAME) ). In the components which inherit you need to place ORO_LIST_COMPONENT_TYPE(COMPONENT_NAME) in the .cpp file. In the CmakeLists.txt you need to adapt the lines orocos_component and orocos_install_headers and include the other components. E.g. when you have a parent component SPIMaster, which contains several elements, then you need to include all these elements in the orocos_component en orocos_install_headers, with their corresponding folder. About the file structure: you make one main folder SPIMaster, which contains all elements of a standard Orocos component. The difference is that the src folder will now contain folders for all child components, and also for the parent component itself. The child component folders will only contain the .cpp and .hpp component files, the parent component folder will in addition also contain the plugin, service and support files. To be able to compile this component (SPIMaster) with all of its dependencies, you need to adapt the overall CmakeLists.txt (which is at the same level of the different component folders) like follows: 
```
orocos_component(SPIMaster SPIMaster/SPIMaster-component.hpp SPIMaster/SPIMaster-component.cpp SPIDeviceInterface/SPIDeviceInterface.cpp SPIDeviceInterface/SPIDeviceInterface.hpp SPIDeviceInterface/gpio.c SPIDeviceInterface/gpio.h IMU/IMU.cpp IMU/IMU.hpp IMU/sensor3d.cpp IMU/sensor3d.hpp)
orocos_install_headers(SPIMaster/SPIMaster-component.hpp SPIDeviceInterface/SPIDeviceInterface.hpp SPIDeviceInterface/gpio.h IMU/IMU.hpp IMU/sensor3d.hpp)
```
This expresses that the main component is SPIMaster, which contains the SPIDeviceInterface in the folder SPIDeviceInterface, the IMU in the folder IMU and also includes the required code gpio and sensor3d. 

Note: don't put this in 3 separate statements, that is only allowed in examples like EstimatorInterface which contains the interface, a standard implementation and an implementation for distributed control. When everything is connected, like in the SPIMaster or in the SerialInterface this is not allowed.

## Coding guidelines

Here are some guidelines listed for (good?) coding.

- If you pass a `std::string` or `std::vector<T>` or some other container with a lot of data to a method, do this by constant reference. In this way, only a reference to the variable is passed and the variable is not copied to the method. By making the reference constant, the variable where it refers to, can not be changed inside the method.

```C++
void myFancyMethod(std::vector<double> const& abigvector){
  std::cout<<"First element is: " << abigvector[0] << std::endl;
}
```

Do not pass standard primitive C types (double, int, bool, char,...) by reference, but do this by value. Because dereferencing the reference will take more work than just copying the value!

- If you use `std::vector<T>` it is a good attitude to reserve the desired of memory in advance. In this way, you prevent that (extra) memory is allocated at run-time (which takes some time). If you know the size at definition time, initialize it with a certain length (automatically it is initialized to zeros). If you don't know the size while defining the vector, you can use the `resize` command later.

```C++
std::vector<double> vector1(4) // defining a vector with size 4 and initializing it with 0.0's
std::vector<double> vector2    // defining a vector
vector2.resize(4)              // now memory for 4 doubles is provided and initialized with 0.0's
```

## Coding style

### Files
Files should be named after the class they implement, fully in lower case, e.g sensor.h, imu.cpp, ... . Classes of which the name consists of 2 or more words should have file names with underscores to separate the words, e.g. analog\_sensor.h, spi\_driver.cpp, ... .

The .h header file should always be encapsulated by include guards. These should be written in capital letters  in conformity with the file name. Consider my_example_header.h:
```C++
#ifndef MY_EXAMPLE_HEADER_H
#define MY_EXAMPLE_HEADER_H

// my example header's body

#endif //MY_EXAMPLE_HEADER_H
```

As from a readability point of view it is good practice to not overload the header file, use it only to declare the class and not to implement it. All implementation, i.e. members, constructors and functions should be implemented in the source files (.c/.cpp).


### Classes
Class names should be written down in CamelCasing, e.g. AnalogSensor, MotorDriver, SPIDriver, ... . If the class is meant to be abstract (one or more purely virtual methods are present), the class represents an interface and is not meant to be constructed. To clarify this by its name these classes should always end with Interface, e.g. ControllerInterface, SerialChannelInterface, ... . Of course, the header and source files should he named accordingly.

Access specification should be done as follows: private, protected, public. 
Member variables should start with an \_ and be written fully in lower case. Multiple words should be separated by \_. Examples are _raw_data, _active, \_motor\_controllers[4], ... .
Aim at maximum variable shielding by making all variables either private or protected and const if possible. Variables should be accessed via specific get and set methods.

Class methods should be written in camelCase where the first letter however is lower case, for example void calibrateAccelerometer(), bool detectWall(), float getRawAcceleration(), void setAccelerationScaling(), ... .
Methods designed to access member variables should start with a 'get', set methods should accordingly start with 'set'.

Definition of a constructor setting local variables should include the member variable name without the underscore. Suppose we want to set the member variable \_my\_member\_variable, which should be initialized via the constructor. The constructor should look like this: 
MyClass(my\_member\_variable) : \_my\_member\_variable(my\_member\_variable) {};

Always keep in mind that it is better to initialize the class variables using the initializer list (as shown above) rather than assigning them in the constructor's body. Try to avoid the latter as much as possible. 
From a hardware perspective, also avoid doing hardware initialization in the constructor body. Provide some sort of bool init() function which does this for you. This can be called in a later stage of your program. When using OROCOS, this init() function is of course the configureHook() of your component. When not using OROCOS (e.g. low level arduino/teensy code), provide an bool init() function.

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

### OROCOS ports
Ports should be named after the data or event they carry and the type they are of. Examples hereof are \_lidar\_raw\_data\_inport, \_analog\_sensor\_outport, \_init\_evport, ... . The port's name should comply with the variable name, i.e. \_lidar\_raw\_data\_inport should carry "lidar\_raw\_data\_inport" as its name.