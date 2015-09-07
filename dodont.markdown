# Do:

- Use jumper wires to measure voltage on pins indirectly. This lowers the risk of making a short circuit while measuring.
- If a cable is disconnected use the wiring scheme to reconnect it at the right spot. Don't randomly put it back.
- When using electronics always ensure that there is a good, firm contact between the components and the wires. E.g. solder pins to new components before testing.

# Don't:

- Don't ever use the voltmeter to measure directly on pins of a component. The pins are very small and the chance exists that the probe of the voltmeter hits two pins at once, which can cause a short circuit. 
- In special: be very careful when measuring between the 5V output of the Odroid and the ground, if you make a short circuit now this can ruin the whole Odroid (we verified this -unwillingly- experimentally).