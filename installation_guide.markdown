## Installation guide

### Notebook installation
This section describes the different steps required to deploy the ourBots from your notebook. This guide only applies for systems running Ubuntu 14.04.
* Install and configure ROS
    - Setup sources.list (in order to accept software from packages.ros.org)

    `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

    - Setup your keys

    `wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -`

    - Installation

    `sudo apt-get update`

    `sudo apt-get install ros-indigo-ros-base`

    - Initialize rosdep

    `sudo rosdep init`

    `rosdep update`

    - Environment setup (Add ROS environment variables automatically to your bash session every time a new shell is launched)

    `echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc`

    `source ~/.bashrc`

    - Getting rosinstall. This is a frequently used command-line tool in ROS that is distributed separately. It enables you to easily download many source trees for ROS packages with one command.

    `sudo apt-get install python-rosinstall`

* Install and configure Orocos
    - Install Orocos

    `sudo apt-get install ros-indigo-orocos-toolchain ros­-indigo­-rtt­-ros­-integration ros­-indigo­-rfsm`

    - Create symbolic link (see [this](http://www.orocos.org/forum/orocos/orocos-users/failure-deploy-helloworld-example-component-builders-manual) post)

    `sudo ln -s /opt/ros/indigo/bin /opt/ros/indigo/share/ocl/bin`

* Others required for deploy/write scripts
    - Netcdf4 python library

    `sudo pip install netcdf`

    - sshpass

    `sudo apt-get install sshpass`

### Odroid installation

* Install Eigen library

    `wget https://bitbucket.org/eigen/eigen/get/3.2.9.tar.gz`

    `tar -xvf 3.2.9.tar.gz`

    `sudo cp -r eigen-eigen-dc6cfdf9bcec/Eigen /usr/local/include`

* Install libslicot
    `sudo apt-get install libslicot-dev`
