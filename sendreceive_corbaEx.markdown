Distributing Orocos Components with CORBA
=========================================

This transport allows Orocos components to live in separate processes, distributed over a network and still communicate with each other e.g. when one process runs on a notebook and the other on the Odroid.

In order to distribute Orocos components over a network, your computers must be setup correctly for using Corba. This requires the use of a naming service. Orocos uses the CORBA Naming Service such that components can find each other on the same or different networked stations. 

There are two ways to define a naming service: 

- TAO --> need to install it first via sudo aptitute etc. as given in the orocos user manual, see: http://orocos.org/wiki/rtt/frequently-asked-questions-faq/using-corba

- omniORB --> is installed with ROS see: http://orocos.org/wiki/rtt/frequently-asked-questions-faq/using-corba

**Note:**

In principle, the 'only' difference between omniorb and TAO is the 'networking'
setup of your system: The setup of the naming service is different and the
definition of endpoints (= where an orocos app listens to: network interface +
port number). Unfortunately, it seems neither TAO nor omniORB get this right
automatically. It's probably the largest frustration Orocos+CORBA users are
experiencing. We chose to use omniORB to create a NamingService.

## Basic example 1

To test your installation example described here is really useful: http://www.orocos.org/forum/orocos/orocos-users/corba-example-and-omniorb4 

```cpp
console 1:
deployer-corba-gnulinux //(will print IOR:0000etc. copy this complete "IOR:0000etc.")
console 2:
ctaskbrowser-gnulinux IOR:0000etc.
// Now you can test that we can access the first terminal from the second one e.g. type in console 2: AutoUnload = true (first this was false) ; type in console 1: AutoUnload (gives true)

console1: loadComponent("A" , "OCL::HelloWorld") //make a component
console2: cd A //you can also see the component here
console2: flag = true
console1: flag //now also returns true
```

So the communication between two components, over CORBA works, but the CORBA NamingService doesn't... Since it was not created yet... Let's create one!

We chose to use omniORB to create a NamingService.

```cpp
in console 1:
sudo omniNames -start &
```

**Note:** you only need one naming service!

**Note:** if this gives an error of a certain .log file: delete this file and the .bak file with same name and retry.

**Note:** if this gives an other error (~ omniNames already running), kill process (eg with htop...), or just neglect it

Test if your naming service runs:
```cpp
sudo netstat -tl 
```
You should see a service with port nr 2809, but it can take some time to get the full output.

**Note:** sometimes the naming service stops automatically? Normally the process keeps continuing, although it says something about NameSpace stopping...

## Basic example 2

Add lines to config file on both machines (which is two times the notebook here, so in fact: "in both terminals"):

```cpp
sudo gedit /etc/omniorb.cfg
                                                          //with 10.33.173.229 the machine's IP
endPoint = giop:tcp:10.33.173.229:                        //tell omniORB what endpoint CORBA objects created on that machine should listen on
NameService=corbaloc:iiop:10.33.173.229:2809/NameService  //http://www.ciaranmchale.com/corba-explained-simply/the-corbaloc-and-corbaname-urls.html

//Alternatively you can put: this last line also in the deployer command e.g.: deployer-corba-gnulinux -s run-client.ops -- \ -ORBInitRef NameService=corbaloc:iiop:192.168.0.20:2809/NameService

terminal1:
sudo omniNames -start & //start a naming service, using omniORB
deployer-corba-gnulinux

terminal2:
deployer-corba-gnulinux
loadComponent("A","OCL::HelloWorld")
server("A","true")         // make MyComponent a CORBA server, and
                           // register it with the Naming Service ('true')

terminal1:
loadComponent("A","CORBA") //load A over CORBA
```

## Example: communicating between the Odroid and the notebook

We choose one Odroid to setup the naming service. The notebook (and eventually other odroids) should refer to this one. Here how this is done:

```cpp
Notebook/other Ourbots:
sudo gedit /etc/omniorb.cfg
Add lines:                                               //with 192.168.0.21 the machine's IP in the ad-hoc network of the notebook
endPoint = giop:tcp:192.168.0.21:                        //tell omniORB what endpoint CORBA objects created on that machine should listen on
NameService=corbaloc:iiop:192.168.0.2:2809/NameService   //points to the Odroid, where the NameService is situated
Change line DefaultInitRef = corbaloc:: to DefaultInitRef = corbaloc:iiop:192.168.0.2 //otherwise it sends to the localhost instead of to the notebook 

Odroid:
sudo nano /etc/omniorb.cfg
Add lines:                                              //with 192.168.0.2 the Odroid IP
endPoint = giop:tcp:192.168.0.2:                        //tell omniORB what endpoint CORBA objects created on that machine should listen on
NameService=corbaloc:iiop:192.168.0.2:2809/NameService  //http://www.ciaranmchale.com/corba-explained-simply/the-corbaloc-and-corbaname-urls.html

Terminal odroid:
sudo omniNames -start & //start a naming service, using omniORB, on the notebook. Remark: you need only one naming service to run!
deployer-corba-gnulinux
loadComponent("A","OCL::HelloWorld")
server("A","true") //make a CORBA server of the component, this turns out to be a necessary step

Terminal notebook:
deployer-corba-gnulinux
loadComponent("A","CORBA") //load component A over CORBA

## Some used sources

http://www.orocos.org/stable/documentation/rtt/v2.x/doc-xml/orocos-components-manual.html#orocos-corba

http://www.orocos.org/forum/orocos/orocos-users/corba-example-and-omniorb4

http://orocos.org/wiki/rtt/frequently-asked-questions-faq/using-corba

http://www.orocos.org/forum/orocos/orocos-users/orocos-rtt-ros-installation

http://www.orocos.org/forum/orocos/orocos-users/ctaskcontext-name-could-not-find-corba-naming-service-orogen-example

http://www.orocos.org/book/export/html/1362

http://www.orocos.org/forum/orocos/orocos-users/ctaskcontext-name-could-not-find-corba-naming-service-orogen-example