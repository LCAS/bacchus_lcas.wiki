# List of SLAM frameworks used:
- Hector SLAM [2D lidar]: (http://wiki.ros.org/hector_mapping)  

_Kohlbrecher, S., Von Stryk, O., Meyer, J. and Klingauf, U., 2011, November. A flexible and scalable SLAM system with full 3D motion estimation. In 2011 IEEE international symposium on safety, security, and rescue robotics (pp. 155-160). IEEE._


- RTAB-SLAM [RGB-D]: (http://wiki.ros.org/rtabmap_ros)

_Labbé, M. and Michaud, F., 2019. RTAB‐Map as an open‐source lidar and visual simultaneous localization and mapping library for large‐scale and long‐term online operation. Journal of Field Robotics, 36(2), pp.416-446._


- LIO-SAM [3D lidar]: (https://github.com/TixiaoShan/LIO-SAM)

_Shan, T., Englot, B., Meyers, D., Wang, W., Ratti, C. and Rus, D., 2020, October. Lio-sam: Tightly-coupled lidar inertial odometry via smoothing and mapping. In 2020 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) (pp. 5135-5142). IEEE._

# Activities:
## 1 - Mapping with all 3 SLAM frameworks

### 1.1 - Hector SLAM
`roslaunch bacchus_slam hector_slam.launch`

Hector SLAM parameters can be changed in `~/ros_ws/src/bacchus_lcas/bacchus_slam/launch/hector_slam.launch` 

**Parameters to tune:**
* a) laser_min_dist    [Default: 0.4]: The minimum distance [m] for laser scan endpoints to be used by the system. Scan endpoints closer than this value are ignored.
* b) laser_max_dist    [Default: 30.0]: The maximum distance [m] for laser scan endpoints to be used by the system. Scan endpoints farther away than this value are ignored.
* c) laser_z_min_value [Default: -1.0]: The minimum height [m] relative to the laser scanner frame for laser scan endpoints to be used by the system. Scan endpoints lower than this value are ignored.
* d) laser_z_max_value [Default: 1.0]: The maximum height [m] relative to the laser scanner frame for laser scan endpoints to be used by the system. Scan endpoints higher than this value are ignored.

**Saving the map**

In order to save the 2d occupancy map created, we can call the following command in a new terminal:

`rosrun map_server map_saver -f  <map_file_name>`

NOTE: the map will be saved in the location where the command is run (unless the path is specified in the <map_file_name>)


### 1.2 - RTAB-SLAM
`roslaunch bacchus_slam rtabmap_slam.launch`

 RTAB-MAP has around 460 params that could be tuned, the full list could be found [here](https://github.com/introlab/rtabmap/blob/master/corelib/include/rtabmap/core/Parameters.h). However, due to time brevity, we can experiment with the following parameters: 
* a) Reg/Strategy [Default: 1, Loop closure transformation: 0=Visual, 1=ICP, 2=Visual+ICP]
* b) Reg/Force3DoF [Default: true, Force 3 degrees-of-freedom transform (3Dof: x,y and yaw). Parameters z, roll and pitch will be set to 0.]
* c) GridGlobal/MinSize [Default: 20, Minimum map size (m).]




### 1.2 - LIO-SAM
`roslaunch bacchus_slam lio_slam.launch`
 
LIO-SAM parameters can be changed in `~/ros_ws/src/bacchus_lcas/bacchus_slam/config/lio_sam_params.yaml` 

Parameters that we can tune:
* a) loopClosureEnableFlag [Default: true]
* b) loopClosureFrequency [Default: 1.0, Hz]
* c) surroundingKeyframeSize [Default: 50] 
* d) historyKeyframeSearchRadius [Default: 15.0, meters]
* e) historyKeyframeSearchTimeDiff [Default: 30.0, seconds]
* f) historyKeyframeSearchNum [Default: 25]
* g) historyKeyframeFitnessScore [Default: 0.3]


## 2 - Localising with a built map
### 2.1 - AMCL 
#### 2.1.1 - Using the same plant stage 
In order to localise using the 2D occupancy map created previously in section 1.1 with Hector SLAM, we can use the AMCL probabilistic localization system. To do so, change the `nav_map_yaml` paremeter in `~/row_ws/src/bacchus_lcas/bacchus_slam/amcl_localization.launch` to the map name created in section 1.1.

Then launch the following, and test the localisation perfomance:

`roslaunch bacchus_slam amcl_localization.launch`


#### 2.1.2 - Using another plant stage 
In this step we will use the same map as in the previous step, however we will change the plant stage simulating that some time has passed since the mapping activity, and the plants have grown.

To do so, change the `world_name` parameter in `~/row_ws/src/bacchus_lcas/bacchus_slam/amcl_localization.launch` to `summer_school_stage3`. Check again the localisation performance running again the system with:

`roslaunch bacchus_slam amcl_localization.launch`


### 2.2 - RTAB-SLAM
Following the same concept as in section 2.1, we are going to test now the RTAB-SLAM framework in localisation only mode. 
#### 2.2.1 - Using the same plant stage 
In order to localise with the map created in section 1.3 with RTAB-SLAM, we need to change the `localization` parameter in `~/row_ws/src/bacchus_lcas/bacchus_slam/rtabmap_slam.launch` to `True`.
And then run:

`roslaunch bacchus_slam rtabmap_slam.launch`

#### 2.2.2 - Using another plant stage 
In this step we will use the same map as in the previous step, however we will change the plant stage simulating that some time has passed since the mapping activity, and the plants have grown.

To do so, change the `world_name` parameter in `~/row_ws/src/bacchus_lcas/bacchus_slam/rtabmap_slam.launch` to `summer_school_stage3`. Check again the localisation performance running again the system with:

`roslaunch bacchus_slam rtabmap_slam.launch`

# Navigation:
In order to control the robot with the keyboard. Launch the following command after the simulation has started:

`roslaunch bacchus_slam thorvald_teleop.launch`

The instructions on how to give the command will appear on screen.

NOTE: Remember that in order to provide the moving inputs, the terminal window/tab with the previous `roslaunch` command has to be the active window.
