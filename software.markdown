# Installed software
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

### HelloWorld example

Move to here, instead of in ROS & Orocos installation?

### Basic component creation

Workflow:
```cpp
	orocreate-pkg newComponent
	cd newComponent
	make
	cd build
	sudo make install
	deployer
	import("newComponent")
        #make a new component 'comp' of type newComponent
	loadComponent("comp","NewComponent") 
```

### Send-Receive example



