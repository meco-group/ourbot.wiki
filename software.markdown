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

## Examples

### HelloWorld example


# HelloWorld for Orocos with ROS

- Create your ROS workspace (you may replace 'orocos' with a directory name of your choice)

`rosws init ~/orocos ​/opt/ros/indigo` 
(if this does not work, `cd /opt/ros/indigo` and `rosws init ~/orocos`)

- Create ROS package for 'HelloWorld' orocos component

`cd orocos`

`rosrun ocl orocreate-pkg HelloWorld`

- Add HelloWorld directory to the ROS workspace

`rosws set ~/orocos/HelloWorld`

Source setup file

`source ~/orocos/setup.bash`

Every time the entries in the workspace change, it is necessary to re-source ~/orocos/setup.bash
It can be convenient to add this to your .bashrc:

`echo "source ~/orocos/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`

setup.bash sets your environment variables (certainly ROS_PACKAGE_PATH: the path where ROS looks for packages)
Check this:

`echo $ROS_PACKAGE_PATH`

This should look as:

/home/odroid/orocos/HelloWorld:/opt/ros/indigo/share:/opt/ros/indigo/stacks

- Build component
`cd HelloWorld`

`make`

I encountered problems while making the component. I followed the instructions [here](http://www.orocos.org/forum/orocos/orocos-users/result-orocreate-pkg-failed-compile) and opened CMakeLists.txt and commented the line `orocos_typegen_headers(include/HelloWorld/HelloWorld-types.hpp)`

- Create deployer script
Create 'helloworld.ops' Orocos Program Script :

```
require("print")			//for print.ln
import("rtt_ros")			//Tells that apart from RTT_COMPONENT_PATH, orocos looks at ROS_PACKAGE_PATH
ros.import("HelloWorld")		//Import ROS package

print.ln("Script imported HelloWorld package:")
displayComponentTypes() 		// Function of the DeploymentComponent
loadComponent("Hello", "HelloWorld") 	// Creates a new component of type 'HelloWorld'
print.ln("Script created Hello Component with period: " + Hello.getPeriod() )
```

- Deploy

`deployer -s helloworld.ops`

(no errors should occur, and component Hello should be created)

### Send-Receive example

This example shows you how to make a simple sender and receiver. 

- Set up a ROS workspace:

`rosws init ~/workspaceName ​/opt/ros/indigo (if this does not work, cd /opt/ros/indigo and rosws init ~/workspaceName)`

Replace workspaceName with the name of your choice.

- Make two new components in this workspace:

  `orocreate-pkg sender`
  `orocreate-pkg receiver`

- Add the new components to your workspace:

  `rosws set ~/orocos/sender`
  `rosws set ~/orocos/receiver`

- Source the setup file

  `source ~/orocos/setup.bash`

- Edit the empty component's code:   

    receiver-component.hpp = header files:
```cpp
    #ifndef OROCOS_RECEIVER_COMPONENT_HPP
    #define OROCOS_RECEIVER_COMPONENT_HPP

    #include <rtt/RTT.hpp>
    #include <rtt/Port.hpp> //to be able to create ports
    using namespace RTT;    //otherwise you have to put RTT. to reference something

    class Receiver : public RTT::TaskContext{
 
      InputPort<double>evPort;
      InputPort<double>inPort;
 
    public:
      Receiver(std::string const& name);
      bool configureHook();
      bool startHook();
      void updateHook();
      void stopHook();
      void cleanupHook();
   };
   #endif
```
  receiver-component.cpp = code itself

```cpp 
  #include "receiver-component.hpp"
  #include <rtt/Component.hpp>
  #include <iostream>

  Receiver::Receiver(std::string const& name) : TaskContext(name){

    this->ports()->addPort("inPort", inPort); //make input port
    this->ports()->addEventPort("evPort", evPort); //make output port

    std::cout << "Receiver constructed !" <<std::endl;
  }

  bool Receiver::configureHook(){
    std::cout << "Receiver configured !" <<std::endl;
    return true;
  }

  bool Receiver::startHook(){
    std::cout << "Receiver started !" <<std::endl;
    return true;
 }

  void Receiver::updateHook(){
	double result;
	//if(inPort.read(result)==NewData)
	evPort.read(result);                   //read event port
        std::cout << "I received: "<<result <<std::endl;//print result
  }

  void Receiver::stopHook() {
    std::cout << "Receiver executes stopping !" <<std::endl;
  }

  void Receiver::cleanupHook() {
    std::cout << "Receiver cleaning up !" <<std::endl;
  }

  ORO_CREATE_COMPONENT(Receiver)  
```

   sender-component.hpp = header files:
```cpp
  #ifndef OROCOS_SENDER_COMPONENT_HPP
  #define OROCOS_SENDER_COMPONENT_HPP

  #include <rtt/RTT.hpp>
  #include <rtt/Port.hpp>
  using namespace RTT;

  class Sender : public RTT::TaskContext{

    OutputPort<double>outPort; //make output port

  private:
    double time;   //make variable time

  public:
    Sender(std::string const& name);
    bool configureHook();
    bool startHook();
    void updateHook();
    void stopHook();
    void cleanupHook();  

  };
  #endif
```
   sender-component.cpp:

```cpp
  #include "sender-component.hpp"
  #include <rtt/Component.hpp>
  #include <iostream>

  Sender::Sender(std::string const& name) : TaskContext(name), time(0.0){ //initialize time var

    this->ports()->addPort("outPort", outPort);  //make output port
    std::cout << "Sender constructed !" <<std::endl;
  }

  bool Sender::configureHook(){
    std::cout << "Sender configured !" <<std::endl;
    return this->setPeriod(1); //configure sender to send periodically at 1Hz
  }

  bool Sender::startHook(){
    std::cout << "Sender started !" <<std::endl;
    return true;
  }

  void Sender::updateHook(){
    //std::cout << "Sender executes updateHook !" <<std::endl;
    time += 1.0;   //update the time variable
    outPort.write(time); //write time to port
  }

  void Sender::stopHook() {
    std::cout << "Sender executes stopping !" <<std::endl;
  }

  void Sender::cleanupHook() {
    std::cout << "Sender cleaning up !" <<std::endl;
  }

  ORO_CREATE_COMPONENT(Sender)   
```

- Make the .ops script to execute the send-receive application:

```cpp
  import("rtt_ros")
  ros.import("sender")
  ros.import("receiver")

  displayComponentTypes()                //this should show you some standard components + sender and receiver
  loadComponent("the_sender", "Sender")  //make a new sender component, called the_sender
  loadComponent("the_receiver", "Receiver")

  var ConnPolicy cp   //make a connection policy
  cp.type = DATA  
  cp.lock_policy = LOCKED
  connect("the_sender.outPort", "the_receiver.evPort", cp); //connect the outPort of the sender with the evPort of the receiver

  the_sender.configure() //configure the sender (= make perdiodical)
  the_sender.start()     //start components
  the_receiver.start()
```
  
- Note: 

You have two options, or you read in the inPort = in a synchronous way:

```cpp
  bool Receiver::configureHook(){
  std::cout << "Receiver configured !" <<std::endl;
  return this->setPeriod(2);

  In updateHook(): 
    if(inPort.read(result)==NewData)

  In sendReceive.ops: 
    connect("the_sender.outPort", "the_receiver.inPort", cp);
  
    the_sender.configure()
    the_sender.start()
    the_receiver.configure()
    the_receiver.start()
```

Or you read in the evPort = asynchronous:
```cpp
  In updateHook(): 
     evPort.read(result);
     std::cout << "I received: "<<result <<std::endl;
  in sendReceive.ops: 
     connect("the_sender.outPort", "the_receiver.evPort", cp);
```

- Note: 

There is a difference between the creation of an input or output port and an eventport:

```cpp

  this->ports()->addPort("inPort", inPort);
  this->ports()->addEventPort("evPort", evPort);

```


