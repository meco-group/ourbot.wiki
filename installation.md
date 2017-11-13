# Installation guide
This page describes how you can setup a notebook and the on-board odroids. If you are a student this information is probably not relevant for you as the on-board odroids are set up and a laptop is available where everything is installed on.

## Notebook installation
This section describes the different steps required to install the necessary software in order to deploy the ourbots from a notebook. This guide only applies for systems running Ubuntu 14.04.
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

    - Environment setup (add ROS environment variables automatically to your bash session every time a new shell is launched)

    `echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc`

    `source ~/.bashrc`

    - Getting rosinstall. This is a frequently used command-line tool in ROS that is distributed separately. It enables you to easily download many source trees for ROS packages with one command.

    `sudo apt-get install python-rosinstall`

* Install and configure Orocos
    - Install Orocos

    `sudo apt-get install ros-indigo-orocos-toolchain ros­-indigo­-rtt­-ros­-integration ros­-indigo­-rfsm`

    - Create required symbolic link (see [this](http://www.orocos.org/forum/orocos/orocos-users/failure-deploy-helloworld-example-component-builders-manual) post)

    `sudo ln -s /opt/ros/indigo/bin /opt/ros/indigo/share/ocl/bin`

* Install openCV
    - Older version: `sudo apt-get install libopencv-dev libopencv-highgui-dev`
    - OpenCV 3.2 (master/develop branch use this version):
        * Download source from [here](https://github.com/opencv/opencv/releases).
        * `mkdir build` and `cd build`
        * `cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..`
        * `make` and `sudo make install`

* Build and install zeromq and zyre (see [this](https://github.com/zyre) for instructions)

* Install and configure NTP daemon
    We use NTP in order to synchronize the system clocks of all robots and the notebook. This is required in order to merge global positions determined by the camera and the notebook at the correct time in the Kalman filter running on the robots.

    - In order to use NTP, you will need to install the NTP daemon

        `sudo apt-get install ntp`

    - Then you will need to adapt your `/etc/ntp.conf` file in order to use server from the Belgian pool. It should look like this:

    ```
    # /etc/ntp.conf, configuration for ntpd; see ntp.conf(5) for help
    driftfile /var/lib/ntp/ntp.drift

    # Enable this if you want statistics to be logged.
    #statsdir /var/log/ntpstats/

    statistics loopstats peerstats clockstats
    filegen loopstats file loopstats type day enable
    filegen peerstats file peerstats type day enable
    filegen clockstats file clockstats type day enable

    # Specify one or more NTP servers.

    # Use servers from the NTP Pool Project. Approved by Ubuntu Technical Board
    # on 2011-02-08 (LP: #104525). See http://www.pool.ntp.org/join.html for
    # more information.
    server 0.be.pool.ntp.org iburst
    server 1.be.pool.ntp.org
    server 2.be.pool.ntp.org
    server 3.be.pool.ntp.org

    # Access control configuration; see /usr/share/doc/ntp-doc/html/accopt.html for
    # details.  The web page <http://support.ntp.org/bin/view/Support/AccessRestrictions>
    # might also be helpful.
    #
    # Note that "restrict" applies to both servers and clients, so a configuration
    # that might be intended to block requests from certain clients could also end
    # up blocking replies from your own upstream servers.

    # By default, exchange time with everybody, but don't allow configuration.
    restrict -4 default kod notrap nomodify nopeer noquery
    restrict -6 default kod notrap nomodify nopeer noquery

    # Local users may interrogate the ntp server more closely.
    restrict 127.0.0.1
    restrict ::1
    ```
    - Debugging is done with `ntpq -pn`

* Other required software used in the scripts for deploying

    `sudo pip install netcdf`
    `sudo apt-get install sshpass`

## odroid installation
* First boot of the odroid
    - Make sure the eMMC module says 'click' when you attach it to the odroid board (this is not as easy as it sounds).
    - When connecting the power supply, the red power LED should light up and the blue LED should blink. Normally the fan starts rotating. It stops after a while (CPU temperature is ok).
    - The odroid is configurated to receive an IP-address via DHCP. Connect your notebook and the odroid to a DHCP server (eg. simple router). Determine your notebook's IP and corresponding network address: `sudo ifconfig`. Find the IP of the odroid in your network: `nmap -sP 192.168.0.0/24` (replace with your network address). Connect with the odroid via ssh: `ssh odroid@192.168.0.100` (replace with odroid's IP). The standard ssh password for odroid is `odroid`.
    - Open odroid utility: `sudo odroid-utility.sh`
        * Extend the root partition: The root partition is only 4.9GB with 313MB available (run `df -h`). In order to extend it to our full 32GB, select 'Resize your root partition'. After this you should reboot the odroid.
        * 'Change hostname': Changed it to *dave*/*kurt*/*krist*/...
* Set the network config file: we have configured the odroid's network interfaces as follows:
    - `eth0`: receives IP via DHCP
    - `wlan2`: receive IP via DHCP.
The WPA supplicant config file (`/etc/wpa_supplicant/wpa_supplicant.conf`) looks as follows:

    ```
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1

    network={
    ssid="ourbot"
    psk="******"
    id_str="ourbot"
    }

    network={
    ssid="RoboNet_24"
    psk="******"
    id_str="robonet"
    }
    ```

    The network file (`/etc/network/interfaces`) looks as follows:

    ```
    # interfaces(5) file used by ifup(8) and ifdown(8)
    # Include files from /etc/network/interfaces.d:
    source-directory /etc/network/interfaces.d

    auto lo
    iface lo inet loopback

    auto eth0
    iface eth0 inet dhcp

    auto wlan0
    allow-hotplug wlan0
    iface wlan0 inet manual
    wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf

    iface wlan0 inet dhcp
    wpa-ssid RoboNet_24
    wpa-psk ******

    iface wlan0 inet dhcp

    wpa-ssid odroid
    wpa-psk ******
    ```

    As you can see, the odroids are configured to connect to two possible networks: *ourbot*, which is a network created by the router at our office. *RoboNet_24* is the wirelles network of the robot-lab that we can use. You should replace ****** by the proper password. Just ask us. The DHCP server of both networks is configured to give a fixed IP to a certain device (based on the MAC of NIC). An overview of these IP's is listed [here](network).

    If you want to provide the odroid with a temporary internet connection (eg. in order to download software), connect the odroid via ethernet cable to a PC. On the PC, configure the ethernet port to share its internet connection to devices connected to this port (in Ubuntu: go to network manager, and select 'Options' for Wired Connection. Go to tab 'IPv4 Settings' and select Method:'Shared to other computers'. Now, your PC will function as a NAT router with DHCP: the odroid gets an IP address of the PC (+gateway = ethernet port of the PC) and can connect to the internet through the PC. Search the IP it retrieves via `nmap` and you can `ssh` into it and download the stuff you want. Note: this is of course not necessary when your wireless network provides internet access (as *RoboNet_24* does).

    If you want to change the WiFi dongle, you better clear the `udev` rules. These link a new dongle to a new `wlanx` interface. As the network interface file works with `wlan0`, we should make sure that our new dongle will get this interface. Therefore open the file `/etc/udev/rules.d/70-persistend-net.rules` and remove the related entries.

* Install and configure ROS
* Install and configure Orocos
* Install and build CasADi from sources. Simply follow the steps stated [here](https://github.com/casadi/casadi/wiki/InstallationLinux).
* Install and configure NTP daemon
* Build and install zeromq and zyre
* Install Canonical Scan Matcher library

    `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

    `sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116`

    `sudo apt-get update`

    `sudo apt-get install ros-indigo-csm`

* Install Eigen library

    `wget https://bitbucket.org/eigen/eigen/get/3.2.9.tar.gz`

    `tar -xvf 3.2.9.tar.gz`

    `sudo cp -r eigen-eigen-dc6cfdf9bcec/Eigen /usr/local/include`

* Install libslicot

    `sudo apt-get install libslicot-dev`

* Configurations for RPLidar

    `cd /etc/udev/rules.d/`

    `sudo touch 50-usb-serial.rules`

    `sudo nano 50-usb-serial.rules`

    - Write in this file:
        `KERNEL=="ttyUSB0", USER="$odroid$", MODE="0666"`
    - Reload the file calling:
        `sudo /etc/init.d/udev restart`

    `sudo gpasswd --add ${USER} dialout`

## Account cloning
We use different Linux users for different people working with the ourbots. These user accounts are cloned from a basic account. Here some instructions how this works.

### Notebook cloning
On the meco laptop the basic account is `ourbot`. As a preparation for the cloning, following commands are executed:
```
sudo groupadd rosuser
sudo chgrp -R rosuser /home/ourbot/.ros
sudo chmod -R 770 /home/ourbot/.ros
sudo usermod -a -G rosuser ourbot meco
```
Cloning from the `ourbot` account is done by the `clone` script (located in the `home` directory):
```
#!/bin/bash
useradd -mk ~ourbot $1
sudo passwd $1
sudo usermod -a -G dialout $1
sudo usermod -a -G rosuser $1
```
Afterwards, run the `init_ros` script (located in the `home` directory) in the cloned account:
```
#!/bin/bash
rm ~/ourbot/orocos/.rosinstall
rosws init ~/ourbot/orocos /opt/ros/indigo
source ~/ourbot/orocos/setup.bash
rosws set ~/ourbot/orocos/ourbot
```

### Odroid cloning
On the odroids the basic account is `odroid`. As a preparation for the cloning, following commands are executed:
```
sudo groupadd rosuser
sudo chgrp -R rosuser /home/odroid/.ros
sudo chmod -R 770 /home/odroid/.ros
sudo usermod -a -G rosuser odroid
sudo dpkg-reconfigure dash #select 'no' when you're asked
```
And in '/home/odroid/.bashrc' the line `source ~/orocos/setup.bash` is replaced by `source $PWD/orocos/setup.bash`.

Cloning from the `odroid` account is done by the `clone` script (located in the `home` directory):
```
#!/bin/bash
useradd -mk ~odroid $1
sudo passwd $1
sudo usermod -a -G dialout $1
sudo usermod -a -G rosuser $1
```
Afterwards, run the `init_ros` script (located in the `home` directory) in the cloned account:
```
#!/bin/bash
rm $PWD/orocos/.rosinstall
rosws init $PWD/orocos /opt/ros/indigo
source $PWD/orocos/setup.bash
rosws set $PWD/orocos/ourbot
```
