# Building the software

## Cloning and building the Orocos components on the Notebook
The software framework both on the notebook and odroids is composed of different Orocos components. The source code of these components is available at the ourbot repository. However it is still necessary to manually create the orocos components. Afterwards you can clone the repository such that the source files are adapted. This approach is a bit inconvenient and we are very sorry for that. Hopefully you get there by following these steps:

* Mimic the basic directory structure of the repository on your system, i.e. create a folder `ourbot` with inside a folder `orocos` and in there `emperor` and `ourbot`. In the next steps, we assume the `ourbot` directory is located in your home folder.
* Use the `orocos` subfolder as your ROS workspace: `rosws init ~/ourbot/orocos ​/opt/ros/indigo`. If this does not work, `cd /opt/ros/indigo` and `rosws init ~/ourbot/orocos`.
* Set the ROS workspace:
    - `rosws set ~/ourbot/orocos/ourbot`
    - `rosws set ~/ourbot/orocos/emperor`
* Add update command of ROS environment to `.bashrc`: `echo "source ~/ourbot/orocos/setup.bash" >> ~/.bashrc`

* Create all components. For all subdirectories in the repository of `ourbot` and `emperor` which contains a `src` subdirectory, you should follow the next steps (we use the example of the `Controller` component):
    - navigate to the parent folder: `cd ~/ourbot/orocos/ourbot/`
    - create the component: `rosrun ocl orocreate-pkg Controller`
    - remove the source files: `rm ~/ourbot/orocos/ourbot/Controller/src/*`
    - update your ROS workspace: `source ~/.bashrc`
    - now, this component should be added to your `$ROS_PACKAGE_PATH`.
* Configure `git` for this project:
    - navigate to the `ourbot` folder: `cd ~/ourbot`.
    - init `git`: `git init`
    - add remote: `git remote add origin https://gitlab.mech.kuleuven.be/meco-setups/ourbot.git`
    - pull: `git pull origin master`
* Build all components: navigate to all component subfolders (the ones with a `src` directory) and invoke the command `make`.

If everything went well, you have a working setup and are ready to [deploy](deploy) the ourbots!

## Building the Orocos components on the odroid
For creating the software framework on the odroid, a similar approach is used: you create the basic directory structure, set-up your ROS environment and create all the components. However you are not obliged to use `git` on the odroid. You can transfer the source files from the notebook by using the `write2ourbots.py` script. This file copies all (changed) source files from notebook to the odroid. Use `write2ourbots.py --info` to get more information.
