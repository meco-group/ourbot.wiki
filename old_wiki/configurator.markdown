## Configurator

Provides methods:

```C++
// Control parameters
int getPathLength();
int getControlSampleRate();
int getPathUpdSampleRate();
std::vector<double> getKinLimitations(); // {vmax, vmin, amax, amin}

// Sensory parameters
int getNrofIR();
int getLidarDataLength();
```

provides properties:
```C++
// Kinematic properties
double _platform_length; //[m]
double _platform_width; //[m]
double _wheel_radius; //[m]

// Sensory properties
std::string _teensy_usb_port_name;
double _teensy_usb_update_period;
uint32_t _encoder_ticks_per_revolution; //[-]
```