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




## Reference

This component stores the reference and push it sample per sample to the controller, while it gets new reference paths from the PathGenerator. Note: if input ports are not connected, zeros are presumed for its value.

Input ports

```C++
_ref_pose_path_x_inport        // Can be connected
_ref_pose_path_y_inport        // Can be connected
_ref_pose_path_t_inport        // Can be connected
_ref_ffw_path_x_inport         // Can be connected
_ref_ffw_path_y_inport         // Can be connected
_ref_ffw_path_t_inport         // Can be connected
_ref_relposeA_path_x_inport    // Can be connected
_ref_relposeA_path_y_inport    // Can be connected
_ref_relposeA_path_t_inport    // Can be connected
_ref_relposeB_path_x_inport    // Can be connected
_ref_relposeB_path_y_inport    // Can be connected
_ref_relposeB_path_t_inport    // Can be connected
```
Output ports

```C++
_ref_pose_outport
_ref_ffw_outport
_ref_relposeA_outport
_ref_relposeB_outport
```