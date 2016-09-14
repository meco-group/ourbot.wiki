## EstimatorInterface
This component implements an interface for estimators. An estimator implementation should inherit from the EstimatorInterface class. The EstimatorInterface component does the proper writing/reading to/from ports and makes everything available for the Child component via setters and getters (see further). Note: if input ports are not connected (which can be connected), zeros are presumed for its value.

Input ports:

```C++
_cal_lidar_distances_inport   // Must be connected
_cal_lidar_angles_inport      // Must be connected
_cal_ir_distances_inport      // Must be connected
_cal_ir_angles_inport         // Must be connected
_cal_imul_transacc_inport     // Must be connected
_cal_imul_dorientation_inport // Must be connected
_cal_imul_orientation_inport  // Must be connected
_cal_imur_transacc_inport     // Must be connected
_cal_imur_dorientation_inport // Must be connected
_cal_imur_orientation_inport  // Must be connected
_cal_enc_pose_inport          // Must be connected
_cal_motor_current            // Must be connected

_cmd_velocity_inport          // Must be connected
```
Output ports:

```C++
_est_pose_outport
_est_velocity_outport
_est_acceleration_outport
_est_global_offset_outport
_map_obstacles_outport
```

Provides following methods for Child component:

```C++
int getSampleRate();
int getLidarDataLength();
int getNrofIR();
int getObsDataLength();

std::vector<std::vector<double>> getLidarData();    //contains 2 vectors: distances(0) and angles(1)
std::vector<std::vector<double>> getIRData();       //contains 2 vectors: distances(0) and angles(1)
std::vector<double> getImuLTransAcc();
double getImuLDOrientation();
double getImuLOrientation();
std::vector<double> getImuRTransAcc();
double getImuRDOrientation();
double getImuROrientation();
std::vector<double> getEncPose();
std::vector<double> getMotorCurrent();
std::vector<double> getCmdVelocity();

void setEstPose(std::vector<double> const&);
void setEstVelocity(std::vector<double> const&);
void setEstAcceleration(std::vector<double> const&);
void setEstGlobalOffset(std::vector<double> const&);
void setObstalceData(std::vector<double> const&);
```

Following methods must be overridden by Child component:

```C++
bool estimateUpdate();// executed in updateHook()
bool initialize();    // executed in startHook()
```
### DistributedEstimatorInterface

This interface class inherits from EstimatorInterface.

Input ports:

```C++
_com_inA_inport        // Can be connected
_com_inB_inport        // Can be connected
```
Output ports:

```C++
_est_poseA_outport
_est_poseB_outport
```
Provides following methods for Child component:

```C++
std::vector<double> getComInA();
std::vector<double> getComInB();
void setEstPoseA(std::vector<double> const&);
void setEstPoseB(std::vector<double> const&);
```
Following methods must be overridden by Child component:

```C++
bool estimateUpdate(); // executed in updateHook()
bool initialize();    // executed in startHook()
```
Constructor has an extra argument: `int com_size` (the length of communication signals between the distributed estimators)