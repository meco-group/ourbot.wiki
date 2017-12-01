# Software overview
As you already could deduce from the [installation guide](installation), [Orocos](www.orocos.org) is used as general software framework. Orocos composes the software in different components which can run in different threads and which can exchange information by means of *ports*.
This page gives an overview of the different orocos components and how they are interconnected. For each component its main goal is shortly stated. For more details you are referred to the source code of the component, which is located in the `src` subdirectory of the component's directory. Note that all stated update rates are nominal values. You can change them in the `system-config.cpf` files of both ourbot and emperor.

## Ourbot components
The figure below gives an overview of the components running on the onboard odroid of the ourbot.

<div align="center">
<img src="figures/ourbot-components.png" align="middle" width="40%" alt="Ourbot components"/>
</div>

### Deployer
The Deployer component implements a state-machine which is responsible for the different steps during deployment. Basically it loads all other components, load configuration properties, configures the components, connects the components and sets the activities of the components. It is triggered when a state transition event occurs.
### IO container
This component act as a container which takes care of several IO related components. It takes over the port interface of each of its embedded components and configures, starts, updates and stops the components when invoked with the related command. Currently 3 components can be embedded in the IO container: TeensyBridge, EagleBridge and RPLidar.
#### TeensyBridge
This component forms the interface to the Teensy, the low-level microcontroller which interfaces the motors, encoders and IMU's. The component itself is responsible for reading out encoder and IMU measurements and to provide velocity setpoints for the motors. Also controller parameters for the low-level velocity controller implemented on the Teensy can be passed by the TeensyBridge.
#### EagleBridge
This component interfaces with the `eagles`. These are the camera modules that are detecting the robots and obstacles in the environment. The EagleBridge receives messages from the `eagles` and buffers all incoming information.
#### RPLidar
This component is responsible for interfacing the Lidar. It provides the measured distances and their corresponding measure angle.
### Coordinator
The coordinator's task is twofold. First it implements a state-machine which allows to perform tasks in a sequential manner. Currently following sub-state-machines are implemented: 
* offline trajectory following
* motionplanning
* motionplanning with a second ourbots acting as dynamic obstacle
* formation motionplanning for 2 or 3 ourbots
* flexonomy: implementing the integration with the coordination software used in the flexonomy demo.
When an ourbot doesn't get a motion task, the gamepad can be used to steer its velocity.

The coordinator's second task consists of updating the IO container, Reference, Estimator, Controller, Communicator and Reporter component in a periodic manner. These components are running in the same thread of the Coordinator which act as kind of orchestrator triggering them on the right moment. The coordinator runs periodically with an update rate of 100 Hz.
#### Reference
The Reference component is responsible for sampling trajectories passed by the Motion Planning component. Each control period it provides one sample to the controller. 
#### Estimator
This component implements an estimator that gives an estimate of the robot's absolute pose (and maybe other state variables) based on the evaluation of an internal model and on measurements which are provided by the IO container and camera data.
#### Controller
This components implements a controller which track the reference provided by the Reference component based on the estimate retrieved from the Estimator component.
#### Communicator
The Communicator component makes communication possible with other ourbots and/or the emperor. It is capable to connect with ports of internal components and connect them using zeromq/zyre messages. The Coordinator and Deployer are connected to the Communicator in order to send/retrieve failure messages to/from other devices.
### Motion Planning
The motion planning component implements algorithms to retrieve (optimal) trajectories for the robot in order to reach a certain target position. It uses C++ libraries wich are exported from [omg-tools](https://github.com/meco-group/omg-tools). Both single-vehicle and distributed multi-vehicle motion planning algorithms are possible to execute. The Motion Planning component is triggered periodically at a rate of 2 Hz.
### Reporter
The Reporter is capable to log values which were put on output ports. You can easily add ports to the Reporter. Afterwords a `.nc`-file can be read out and interpreted. The Python script `getreports.py` can help you with this. The Reporter is triggered by the Coordinator in order to take snapshots with a rate of 10 Hz.

## Emperor components
The emperor is the central device deploying and orchestrating all ourbots. It is commonly implemented on the user's laptop. The figure below gives an overview of its components.

<div align="center">
<img src="figures/emperor-components.png" align="middle" width="40%" alt="Emperor components"/>
</div>

### Deployer
The Deployer component implements a state-machine which is responsible for the different steps during deployment. Basically it loads all other components, load configuration properties, configures the components, connects the components and set the activities of the components. It is triggered when a state transition event occurs.
### Emperor
The Emperor component implements a state-machine which allows to perform tasks in a sequential manner. These tasks are just sending events to the ourbots such that their Coordinator follows the state transitions. It also updates the Communicator component, which is running in the same thread, each update. The Emperor component runs periodically with an update rate of 100 Hz.
### Communicator
The Communicator component makes communication possible with the ourbots.
### Gamepad
This component interfaces a USB gamepad. This gamepad is used to toggle between the (very simple) menu's built from the Emperor's state-machine. It is also used as a manual velocity commander. The velocity commands are sent via the Communicator over WiFi to the ourbots. This component runs periodically with an update rate of 20 Hz.
### Camera
The Camera component can interface a ceiling camera attached via USB. Or it can receive messages from the `eagle` modules. If it is configured to use the USB camera, it uses the Project Eagle library to detect ourbots and obstacles in the environment. This information is broadcasted over the network to be captured by the EagleBridge of the ourbots. It also visualizes the detected objects. If the Camera component is to receive data from the `eagles`, it only visualizes the data it receives from the `eagles`. The Camera component runs periodically with an update rate of 10 Hz.
### Reporter
The Reporter is capable to log values which were put on output ports. You can easily add ports to the Reporter. Afterwords a `.nc`-file can be read and interpreted. The Reporter is triggered by the Coordinator in order to take snapshots with a rate of 10 Hz.

## Configuration of the components
Many components are provided with *properties*, that are variables from which their values can be adapted at run time (without the requirement to rebuild the component). The values of these properties are listed in configuration files located in the Configuration directory of both emperor and ourbot. Each component providing properties has a configuration file called `componentname-config.cpf`.
