## Configurator

Provides methods:

```C++
// Kinematic parameters
double getPlatformWidth();
double getPlatformLength();
double getWheelRadius();

// Control parameters
int getPathLength();
int getControlSampleRate();
int getPathUpdSampleRate();
std::vector<double> getKinLimitations(); // {vmax, vmin, amax, amin}

// Sensory parameters
double getEncoderTicksPerRevolution();
int getNrofIR();
int getLidarDataLength();
```