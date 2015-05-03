# Installation ROS
(http://wiki.ros.org/indigo/Installation/Ubuntu)

Setup sources.list (in order to accept software from packages.ros.org)

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'`

Setup your keys

`wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -`

Installation

`sudo apt-get update`

`sudo apt-get install ros-indigo-ros-base`

Initialize rosdep

`sudo rosdep init`

`rosdep update`

Environment setup
(Add ROS environment variables automatically to your bash session every time a new shell is launched)

`echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`

If you just want to change the environment of your current shell, you can type: 

`source /opt/ros/indigo/setup.bash`

Getting rosinstall
(rosinstall is a frequently used command-line tool in ROS that is distributed separately. It enables you to easily download many source trees for ROS packages with one command.)

`sudo apt-get install python-rosinstall`