# Installation ROS
(http://wiki.ros.org/indigo/Installation/Ubuntu)

- Setup sources.list (in order to accept software from packages.ros.org)

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'`

- Setup your keys

`wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -`

- Installation

`sudo apt-get update`

`sudo apt-get install ros-indigo-ros-base`

- Initialize rosdep

`sudo rosdep init`

`rosdep update`

- Environment setup
(Add ROS environment variables automatically to your bash session every time a new shell is launched)

`echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`

If you just want to change the environment of your current shell, you can type: 

`source /opt/ros/indigo/setup.bash`

- Getting rosinstall
(rosinstall is a frequently used command-line tool in ROS that is distributed separately. It enables you to easily download many source trees for ROS packages with one command.)

`sudo apt-get install python-rosinstall`

# Installation Orocos

- orocos toolchain

`sudo apt-get install ros-indigo-orocos-toolchain`

- orocos real-time toolkit integration

`sudo apt-get install ros­-indigo­-rtt­-ros­-integration`

- ros rfsm (real finite state machine)

`sudo apt-get install ros­-indigo­-rfsm`

## Additional configurations

Create a symbolic link between /opt/ros/indigo/share/ocl/bin and /opt/ros/indigo/bin (due to a known error in ROS?? found this [here](http://www.orocos.org/forum/orocos/orocos-users/failure-deploy-helloworld-example-component-builders-manual).

`sudo ln -s /opt/ros/indigo/bin /opt/ros/indigo/share/ocl/bin`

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

`cd build`

`sudo make install`		

I encountered problems while making the component. I followed the instructions [her](http://www.orocos.org/forum/orocos/orocos-users/result-orocreate-pkg-failed-compile) and opened CMakeLists.txt and commented the line `orocos_typegen_headers(include/HelloWorld/HelloWorld-types.hpp)`

(Not sure if `make install` is necessary for ROS users as us)

- Create deployer script
Create 'helloworld.ops' Orocos Program Script :

```
require("print")			//for print.ln
import("rtt_ros")			//Tells that apart from RTT_COMPONENT_PATH, orocos looks at ROS_PACKAGE_PATH
import("HelloWorld")			//Import ROS package

print.ln("Script imported HelloWorld package:")
displayComponentTypes() 		// Function of the DeploymentComponent
loadComponent("Hello", "HelloWorld") 	// Creates a new component of type 'HelloWorld'
print.ln("Script created Hello Component with period: " + Hello.getPeriod() )
```

- Deploy

`deployer -s helloworld.ops`

(no errors should occur, and component Hello should be created)

