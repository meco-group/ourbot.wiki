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

## ControllerInterface
This component implements an interface for controllers. A controller implementation should inherit from the ControllerInterface class. The ControllerInterface component does the proper writing/reading to/from ports and makes everything available for the Child component via setters and getters (see further). Note: if input ports are not connected (which can be connected), zeros are presumed for its value.

Input ports:

```C++
_est_pose_inport   // Must be connected
_ref_pose_inport   // Must be connected
_ref_ffw_inport    // Can be connected
```
Output ports:

```C++
_set_velocity_outport
```

Provides following methods for Child component:

```C++
double getSampleRate();
std::vector<double> getRefPose();
std::vector<double> getRefFfw();
std::vector<double> getEstPose();
std::vector<double> getSetVelocity();
void setSetVelocity(std::vector<double> const&);
```

Following methods must be overridden by Child component:

```C++
bool controlUpdate(); // executed in updateHook()
bool initialize();    // executed in startHook()
```
### DistributedControllerInterface

This interface class inherits from ControllerInterface.

Input ports:

```C++
_ref_relposeA_inport   // Must be connected
_ref_relposeB_inport   // Can be connected
_est_poseA_inport      // Must be connected
_est_poseB_inport      // Can be connected
_com_inA_inport        // Can be connected
_com_inB_inport        // Can be connected

```
Output ports:

```C++
_com_outA_outport
_com_outB_outport
```

Provides following methods for Child component:

```C++
std::vector<double> getRefRelPoseA();
std::vector<double> getRefRelPoseB();
std::vector<double> getEstPoseA();
std::vector<double> getEstPoseB();
std::vector<double> getComInA();
std::vector<double> getComInB();
void setComOutA(std::vector<double> const&);
void setComOutB(std::vector<double> const&);
```

Following methods must be overridden by Child component:

```C++
bool controlUpdate(); // executed in updateHook()
bool initialize();    // executed in startHook()
```

Constructor has an extra argument: `int com_size` (the length of communication signals between the distributed controllers)

## PathGeneratorInterface

This component implements an interface for path generators. A path generator implementation should inherit from the PathGeneratorInterface class. The PathGeneratorInterface component does the proper writing/reading to/from ports and makes everything available for the Child component via setters and getters (see further). Note: if input ports are not connected (which can be connected), zeros are presumed for its value.

Input ports:

```C++
_est_pose_inport   // Can be connected
```
Output ports:

```C++
_ref_pose_path_x_outport
_ref_pose_path_y_outport
_ref_pose_path_t_outport
_ref_ffw_path_x_outport
_ref_ffw_path_y_outport
_ref_ffw_path_t_outport
```

Provides following methods for Child component:

```C++
int getPathLength();
int getControlSampleRate();
int getPathUpdSampleRate();
std::vector<double> getKinLimitations();
std::vector<double> getEstPose();
void setRefPosePath(std::vector<double> const&, std::vector<double> const&, std::vector<double> const&);
void setRefFfwPath(std::vector<double> const&, std::vector<double> const&, std::vector<double> const&);
```

Following methods must be overridden by Child component:

```C++
bool pathUpdate();    // executed in updateHook()
bool initialize();    // executed in startHook()
```
### DistributedPathGeneratorInterface

This interface class inherits from PathGeneratorInterface.

Input ports:

```C++
_est_poseA_inport           // Can be connected
_est_poseB_inport           // Can be connected
_ref_inA_path_x_inport      // Can be connected
_ref_inA_path_y_inport      // Can be connected
_ref_inA_path_t_inport      // Can be connected
_ref_inB_path_x_inport      // Can be connected
_ref_inB_path_y_inport      // Can be connected
_ref_inB_path_t_inport      // Can be connected
```
Output ports:

```C++
_ref_relposeA_path_outport  // Can be connected
_ref_relposeB_path_outport
```

Provides following methods for Child component:

```C++
std::vector<double> getEstPoseA();
std::vector<double> getEstPoseB();
std::vector<double> getRefInAPath_x();
std::vector<double> getRefInAPath_y();
std::vector<double> getRefInAPath_t();
std::vector<double> getRefInBPath_x();
std::vector<double> getRefInBPath_y();
std::vector<double> getRefInBPath_t();
void setRefRelPoseAPath(std::vector<double> const&, std::vector<double> const&, std::vector<double> const&);
void setRefRelPoseBPath(std::vector<double> const&, std::vector<double> const&, std::vector<double> const&);
```

Following methods must be overridden by Child component:

```C++
bool pathUpdate();    // executed in updateHook()
bool initialize();    // executed in startHook()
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