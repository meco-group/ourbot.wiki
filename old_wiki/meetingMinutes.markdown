This page gives an overview of the discussions held and decisions made during the core team meetings.

**April 10**

Only pure C code runs on everything, that is why Lin only used C code for his mobile platforms.

- Link to his code: https://gitlab.mech.kuleuven.be/u/u0066910 

- Extra information: http://people.mech.kuleuven.be/~lin.zhang/miniRed/ 

Decided about platform size: 30x40cm 

**June 3**
### General:

We decided to make a mailing list, to centralize all information, and also to give access to students.

Teensy and LIDAR: both require communication via USB. This serial communication will need a certain protocol. We will use Mavlink for that, this makes it easy to just define a certain message based on an XML file. The predefined Mavlink library will take care of the low level generation/implementation. Encoding and decoding of messages takes place with predefined functions e.g. packing the serial data (= with the Mavlink protocol). This is easy to install, you just need to run a script mavGenerate.py which generates the required C-code for all your messages once. Of course if something changes to your messages you need to rerun this script.

### Component structure:

The scheme on our blackboard describes the structure of the different components, and the links between them. 

- Coordinator: 

Certainly required if there are several robots, will deploy every robot and bring him in the desired state. Will consist of a state machine which can deploy every robot. Some examples of required states: 
identifier: which makes it easy to identify the system e.g. bypass the controller, apply a multisine to the system and log the data 
controller: e.g. to apply a specific path to the robot 
**Note**: make sure that it is easy to add new states to this coordinator afterwards.

Probably we will need LUA for this, see http://www.orocos.org/wiki/orocos/toolchain/luacookbook 

* Configurator: 

Contains the size of the robot, the calibration of the sensors,... 
We will put this in a separate component instead of in the components of the sensors themselves such that it is easy to find this information and easy to adapt parameters for the whole system at once. 

* Reporter nc: component which collects all sensor data, which allows to read this sensor data in real time. Use to see where things go wrong. 

* Controller interface:

Note: an interface is a kind of virtual class, of which specific instances can be implemented e.g. a controller class is just a general controller, a specific implementation can be a PID, an H_inf etc. 

* Estimator interface: 

Contains the basis for implementing estimators

* Reference interface: 

Contains the basis for trajectory generation for the robot e.g. motion planning algorithms, distributed motion planning algorithms,… 

* Teensy 3.1: 

Maarten has made code to read out the encoders, to drive the motors,… We will use this code.

### Conventions

We agreed on some programming conventions about giving names. 

class variables: start with underscore e.g. _class_variable
methods use camelcasing e.g. getData()
properties are private (as far as possible) and work with getters and setters. So try to put as much code in the source file as possible, and not in the header file
local variables e.g. local_variable
port variables e.g. _lidar_inport 
port naming e.g. (“lidar_inport”, “command_inport”) 

### **TODO:**
 
LUA: how does it work?

CORBA with TAO or omniorb: how does it work?

Read Wannes software writing guidelines

Find out if you only need the header file to interface Orocos components?

Write all components (configurator, coordinator, controller, estimator, reference, teensy interface, lidar, ir sensors)

Discuss with Joris and Niels how CasADi and parametric optimization problems should be handled in our setup, via C?


