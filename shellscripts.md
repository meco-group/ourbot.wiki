# Awesome shell scripts

## Before using the scripts

### Odroid side
Before you can use the scripts, some configurations should be made on the Odroids. Because commands are sent over ssh, only standard environment variables are available (because you are using an non-interactive bash service). Therefore commands concerning ROS or Orocos are not found by default. Let's change this: open `/etc/ssh/sshd_config` on the Odroid and add following option: `PermitUserEnvironment yes`. Now ask for the environment variables, by calling `env`, and copy the whole list. Make the file `~/.ssh/environment` and paste the list of environment variables there. Reboot the system. Now all environment variables are available for commands-over-ssh! This should be done only once.

### PC side
The scripts depend on some non-standard applications. Install them as follows:

`sudo apt-get install sshpass`

`sudo apt-get install screen`

## How to use the scripts
The goal of the scripts is to make life easier and especially working with the Ourbot (which can take a representative part of life).

Still, some things should be done manually:
- creating the folder structure on the Odroid: under `~/orocos/` the ROS workspace should be made. This folder containts the components (one folder per component)
- creating the components: by hitting the command `rosrun ocl orocreate-pkg ComponentName` under `~/orocos/`. This creates the skeleton of the component and links everything to the installed ROS and Orocos files. Do not forget to comment the line concerning the typekits in `CMakeLists.txt` (see [here](helloworldEx)). 

## The scripts

### Remote copy and build

`./write2ourbots.py`

This script create new components on the ourbots, copies the source codes from PC and build the components.
This is done based on the directory structure on the local PC (starting from local_root).
Run ./write2ourbots.py --help for available options.

Arguments:

  1: local root folder of orocos components

  2: remote root folder of orocos components

 if arguments are not provided, default values are used:

  1: current directory/orocos/ourbot

  2; /home/odroid/orocos

Options:

  -b, --build: build all components

  -n, --buildnew: build new created components

  -l, --buildlist: list of components to build

  -u, --username: ssh username

  -p, --password: ssh password

  -c, --createcomponents: create missing components


### Create CORBA Name Service and deploy all Ourbots

`./deployourbots.sh`

This script creates a Name Service at one Ourbot and deploys all the Ourbots by calling its `run.ops` script. Adapt the variable HOSTS to a list of multiple ip's for multiple Odroids. Adapt the variable SERVER to set the ip address of the device which creates the Name Service.