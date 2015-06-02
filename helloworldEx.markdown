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