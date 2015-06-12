## PathGeneratorInterface

This component implements an interface for path generators. A path generator implementation should inherit from the PathGeneratorInterface class. The PathGeneratorInterface component does the proper writing/reading to/from ports and makes everything available for the Child component via setters and getters (see further). Note: if input ports are not connected (which can be connected), zeros are presumed for its value.
The path generator generates the path with respect to the initial (at time 0) frame of the robot (and not the world=map frame). Estimators and controllers are also estimating/controlling wrt to this frame. In this way it is prevented that there occur sudden jumps in the estimated pose (which should happen when doing everything in world frame) which will result in undesired controller behaviour. By doing everything relatively wrt to the initial robot frame, only the absolute desired target position and obstacle poses will change over the path updates. This is not a problem, because the path generator should recalculate a path which is smooth relatively to your current pose.
The implementer of the path generator shouldn't bother about absolute/relative frames. Everything is implemented in the PathGeneratorInterface.

Input ports:

```C++
_est_pose_inport           // Can be connected - est pose relative wrt initial frame
_est_global_offset_inport  // Can be connected - est offset of initial frame wrt to world frame
_map_obstacles_inport      // Can be connected - data of obstacles wrt to woorld frame
_target_abspose_inport     // Can be connected - abs target
_target relpose_inport     // Can be connected - rel target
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
int getObsDataLenght();
std::vector<double> getEstPose();
std::vector<double> getTargetPose();
std::vector<double> getObstacleData();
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