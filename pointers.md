# Further directions
This page gives an overview of all stuff that doesn't fit on the other pages.

## Coding guidelines and coding style
As we work with several people on the ourbot project, it is important to have some kind of rules how to code. Please take a look at our [Coding Tips & Tricks](coding_guidelines) page!

## Tutorials
- You aren't familiar with C++? [www.learncpp.com](www.learncpp.com) is a good tutorial!
- Searching for a hard tutorial of Orocos components, [here](http://www.orocos.org/stable/documentation/rtt/v2.x/doc-xml/orocos-components-manual.html) you are.
- Using Lua inside Orocos (finite state machines...), have a look at the [LuaCookbook](http://www.orocos.org/wiki/orocos/toolchain/luacookbook).
- In our code we often use `std::vector<T>`'s. This because it is a user-friendly way of defining dynamic array's and because it is supported by Orocos for real-time data transport. A good introduction/tutorial to `std::vector<T>` can be found [here](http://www.codeguru.com/cpp/cpp/cpp_mfc/stl/article.php/c4027/C-Tutorial-A-Beginners-Guide-to-stdvector-Part-1.htm).
- [Using USB within C](http://www.cmrr.umn.edu/~strupp/serial.html#3_1).
- [Using UDP within C](https://www.cs.rutgers.edu/~pxk/417/notes/sockets/udp.html).

## Interesting links
- Flashing an image to the eMMC: [here](http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools) or [here](http://com.odroid.com/sigong/blog/blog_list.php?bid=130). Images can be found [here](http://odroid.com/dokuwiki/doku.php?id=en:xu3_release_linux_ubuntu).

## Do's and don'ts
Just a sum up of stupid things we once did :)
### Do:
- Use jumper wires to measure voltage on pins indirectly. This lowers the risk of making a short circuit while measuring.
- If a cable is disconnected, use the wiring scheme to reconnect it at the right spot. Don't randomly put it back.
- When using electronics always ensure that there is a good, firm contact between the components and the wires. E.g. solder pins to new components before testing.
- Always disconnect the battery and especially the Lipo voltage checker after use. This last one consumes power! Especially during the weekend...

### Don't:
- Don't ever use the voltmeter to measure directly on pins of a component. The pins are very small and the chance exists that the probe of the voltmeter hits two pins at once, which can cause a short circuit.
- In special: be very careful when measuring between the 5V output of the Odroid and the ground, if you make a short circuit now this can ruin the whole Odroid (we verified this -unwillingly- experimentally).
- Never attach two Lipo batteries. It creates fire. Why are these connectors even allowing this?
