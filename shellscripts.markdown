# Useful shell scripts

## Before using the scripts

### Odroid side
Before you can use the scripts, some configurations should be made on the Odroids. Because commands are sent over ssh, only standard environment variables are available (because you are using an non-interactive bash service). Therefore commands concerning ROS or Orocos are not found by default. Let's change this: open `/etc/ssh/sshd_config` on the Odroid and add following option: `PermitUserEnvironment yes`. Now ask for the environment variables, by calling `env`, and copy the whole list. Make the file `~/.ssh/environment` and past the list of environment variables there. Reboot the system. Now all environment variables are available for commands-over-ssh!

### PC side
The scripts depend on some non-standard applications. Install them as follows:

`sudo apt-get install sshpass`

`sudo apt-get install screen`

## How to use the scripts
The goal of the scripts is to make life easier and especially the work-flow off interacting with the Ourbot (which can take a representative part of your life).

Still, some things should be done manually:
- creating the folder structure on the Odroid: under `~/orocos/` the ROS workspace should be made. This folder containts the components (one folder per component)
- creating the components: by hitting the command `rosrun ocl orocreate-pkg ComponentName` under `~/orocos/`. This creates the skeleton of the component and links everything to the installed ROS and Orocos files. Do not forget to comment the line concerning the typekits in `CMakeLists.txt` (see here[]). 

## The scripts

### Remote copy and build

`./write2ourbots.sh`

This script writes all modified source files from the PC to the Ourbots using the `rsync` command. Adapt the variable SOURCEDIR to the path where your ourbot components are written. Adapt the variable HOSTS to a list of multiple ip's for multiple Odroids.

In order to build the components on Odroid side, use the argument "build"

`./write2ourbot.sh build`

### Create CORBA Name Service anddeploy all Ourbots

`./deployourbots.sh

This script creates a Name Service at one Ourbot and deploys all the Ourbots by calling its `run.ops` script. Adapt the variable HOSTS to a list of multiple ip's for multiple Odroids. Adapt the variable SERVER to set the ip address of the device which creates the Name Service.