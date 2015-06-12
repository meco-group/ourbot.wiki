# Components

This page gives an overview of the functionality of the written Orocos Components.

## Coordinator

Provides methods:

```C++
int getPathLength();
int getControlSampleRate();
int getPathUpdSampleRate();
std::vector<double> getKinLimitations(); // {vmax, vmin, amax, amin}
```




