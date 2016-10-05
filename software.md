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
This component act as a container which takes care of several IO related components. It takes over the port interface of each of its embedded components and configures, starts, updates and stops the components when invoked with the related command. This component is running periodically with an update rate of 200 Hz. Currently 2 components can be embedded in the IO container: TeensyBridge and RPLidar.
#### TeensyBridge
This component forms the interface to the Teensy, the low-level microcontroller which interfaces the motors, encoders and IMU's. The component itself is responsible for reading out encoder and IMU measurements and to provide velocity setpoints for the motors. Also controller parameters for the low-level velocity controller implemented on the Teensy can be passed by the TeensyBridge.
#### RPLidar
This component is responsible for interfacing the Lidar. It provides the measured distances and their corresponding measure angle.
### Coordinator
The coordinator's task is twofold. First it implements a state-machine which allows to perform tasks in a sequential manner. Currently 3 sub-state-machines are implemented: one for velocity control by gamepad, one for offline trajectory following and one for online motion planning. Its second task consists of updating the Reference, Estimator, Controller and Communicator component in a periodic manner. These components are running in the same thread of the Coordinator which act as kind of orchestrator triggering them on the right moment. The coordinator runs periodically with an update rate of 100 Hz.
#### Reference
The Reference component is responsible for sampling trajectories passed by the Motion Planning component. Each control period it provides one sample to the controller. This component also keeps track of the required motion planning update rate (lower than control rate) and triggers the Motion Planning component when required. It also monitors the required time of the Motion Planning component for solving its motion planning problem. If this time exceeds the motion planning update time, the Reference is possible to proceed with its previous trajectory. However when the Motion Planning component really takes too long to come up with a new trajectory, the Reference brings the system in failure state.
#### Estimator
This component implements an estimator that gives an estimate of the robot's absolute pose (and maybe other state variables) based on the evaluation of an internal model and on measurements which are provided by the IO container and HawkEye (on Emperor).
#### Controller
This components implements a controller which track the reference provided by the Reference component based on the estimate retrieved from the Estimator component.
#### Communicator
The Communicator component makes communication possible with other ourbots and/or the emperor. It is capable to connect with ports of internal components and connect them with UDP/IP ports. The Coordinator and Deployer are connected to the Communicator in order to send/retrieve failure messages to/from other devices. The TeensyBridge can retrieve possible velocity commands from the Communicator which were for example sent from the Emperor's Gamepad component. The Estimator can retrieve pose estimates provided by the HawkEye component of the Emperor.
### Motion Planning
The motion planning component implements algorithms to retrieve (optimal) trajectories for the robot in order to reach a certain target position. It uses C++ libraries wich are exported from [omg-tools](https://github.com/meco-group/omg-tools). Both single-vehicle as distributed multi-vehicle motion planning algorithms are possible to execute. The Motion Planning component is triggered periodically by the Reference component at a rate of 2 Hz.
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
The Communicator component makes communication possible with the ourbots. It is capable to connect with ports of internal components and connect them with UDP/IP ports. The Emperor and Deployer are connected to the Communicator in order to send/retrieve failure messages to/from other devices. The Emperor also sends events in order to perform state transitions in the state-machines of the ourbot's Coordinator. The GamePad sends velocity commands to the ourbots via the Communicator. The HawkEye uses it to send its retrieved absolute pose and detected obstacles.
### Gamepad
This component interfaces a USB gamepad. This gamepad is used to toggle between the (very simple) menu's built from the Emperor's state-machine. It is also used as a manual velocity commander. The velocity commands are sent via the Communicator over WiFi to the ourbots. This component runs periodically with an update rate of 20 Hz.
### HawkEye
The HawkEye interfaces a camera attached to the roof. It implements image recognition algorithms that detect the ourbots based on template matching and obstacles in the environment based on background subtraction. The localization of the ourbots can be used as a global pose measurement which can definitely improve an ourbot's estimated state. This component runs periodically with an update rate of ~4 Hz.
### Reporter
The Reporter is capable to log values which were put on output ports. You can easily add ports to the Reporter. Afterwords a `.nc`-file can be read and interpreted. The Reporter is triggered by the Coordinator in order to take snapshots with a rate of 10 Hz.

## Configuration of the components
Many components are provided with *properties*, that are variables from which their values can be adapted during execution time (without the requirement to rebuild the component). The values of these properties are listed in configuration files located in the Configuration directory of both emperor and ourbot. Each component providing properties has a configuration file called `componentname-config.cpf`.
