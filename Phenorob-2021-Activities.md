# List of SLAM frameworks used:
- Hector SLAM [2D lidar]: (http://wiki.ros.org/hector_mapping)  

_Kohlbrecher, S., Von Stryk, O., Meyer, J. and Klingauf, U., 2011, November. A flexible and scalable SLAM system with full 3D motion estimation. In 2011 IEEE international symposium on safety, security, and rescue robotics (pp. 155-160). IEEE._


- LIO-SAM [3D lidar]: (https://github.com/TixiaoShan/LIO-SAM)

_Shan, T., Englot, B., Meyers, D., Wang, W., Ratti, C. and Rus, D., 2020, October. Lio-sam: Tightly-coupled lidar inertial odometry via smoothing and mapping. In 2020 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) (pp. 5135-5142). IEEE._


- RTAB-SLAM [RGB-D]: (http://wiki.ros.org/rtabmap_ros)

_Labbé, M. and Michaud, F., 2019. RTAB‐Map as an open‐source lidar and visual simultaneous localization and mapping library for large‐scale and long‐term online operation. Journal of Field Robotics, 36(2), pp.416-446._


# Activities:
## 1 - Mapping with all 3 SLAM frameworks

### 1.1 - Hector SLAM
![](https://github.com/LCAS/bacchus_lcas/blob/summer_school_2021/etc/images/hector_mapping.png)

`roslaunch bacchus_slam hector_slam.launch`

**Parameters to tune (`~/ros_ws/src/bacchus_lcas/bacchus_slam/launch/hector_slam.launch` ):**
* a) laser_min_dist    [Default: 0.4]: The minimum distance [m] for laser scan endpoints to be used by the system. Scan endpoints closer than this value are ignored.
* b) laser_max_dist    [Default: 30.0]: The maximum distance [m] for laser scan endpoints to be used by the system. Scan endpoints farther away than this value are ignored.
* c) laser_z_min_value [Default: -1.0]: The minimum height [m] relative to the laser scanner frame for laser scan endpoints to be used by the system. Scan endpoints lower than this value are ignored.
* d) laser_z_max_value [Default: 1.0]: The maximum height [m] relative to the laser scanner frame for laser scan endpoints to be used by the system. Scan endpoints higher than this value are ignored.

**Saving the map**

In order to save the 2d occupancy map created, we can call the following command in a new terminal:

`rosrun map_server map_saver -f  <map_file_name>`

NOTE: the map will be saved in the location where the command is run (unless the path is specified in the <map_file_name>)

### 1.2 - LIO-SAM
![](https://github.com/LCAS/bacchus_lcas/blob/summer_school_2021/etc/images/lio_sam.png)
`roslaunch bacchus_slam lio_slam.launch`
 
**Parameters that we can tune (`~/ros_ws/src/bacchus_lcas/bacchus_slam/config/lio_sam_params.yaml` ):**

* a) edgeThreshold [Default: 1.0]:
* b) surfThreshold [Default: 0.1]:
* c) edgeFeatureMinValidNum [Default: 10] :
* d) surfFeatureMinValidNum [Default: 100]:

* e) surroundingkeyframeAddingDistThreshold [Default: 1.0]:meters, regulate keyframe adding threshold
* f) surroundingkeyframeAddingAngleThreshold [Default: 0.2]:radians, regulate keyframe adding threshold
* g) surroundingKeyframeDensity [Default: 2.0]:meters, downsample surrounding keyframe poses

* h) historyKeyframeSearchRadius [Default: 15.0]:meters, key frame that is within n meters from current pose will be considerd for loop closure
* i) historyKeyframeSearchTimeDiff [Default: 30.0]:seconds, key frame that is n seconds older will be considered for loop closure
* j) historyKeyframeSearchNum [Default: 25]:number of hostory key frames will be fused into a submap for loop closure
* k) historyKeyframeFitnessScore [Default: 0.3]:icp threshold, the smaller the better alignment



### 1.3 - RTAB-SLAM
![](https://github.com/LCAS/bacchus_lcas/blob/summer_school_2021/etc/images/rtabmap_slam.png)
`roslaunch bacchus_slam rtabmap_rgbd_slam.launch`

**Parameters to tune (`~/ros_ws/src/bacchus_lcas/bacchus_slam/launch/rtabmap_rgbd_slam.launch`):**

* a) Odom/Strategy [Default: 0]: 0=Frame-to-Map (F2M) 1=Frame-to-Frame (F2F) 2=Fovis 3=viso2 4=DVO-SLAM 5=ORB_SLAM2 6=OKVIS 7=LOAM 8=MSCKF_VIO 9=VINS-Fusion
* b) Kp/DetectorStrategy [Default: 9]: 2=ORB  7=BRISK 8=GFTT/ORB 9=KAZE 10=ORB-OCTREE 11=SuperPoint 15=PyDetector
* c) Optimizer/Strategy [Default: 3]: Graph optimization strategy: 0=TORO, 1=g2o, 3=Ceres
* d) RGBD/OptimizeMaxError [Default: 3]: Reject loop closures if optimization error ratio is greater than this value [meters] (0=disabled). Ratio is computed as absolute error over standard deviation of each link. This will help to detect when a wrong loop closure is added to the graph.


NOTE: Between the RTAB-MAP and the visual odometry nodes, there are hundreds of parameters that could be tuned (find them by doing `rosrun rtabmap_ros rtabmap --params` and `rosrun rtabmap_ros rgbd_odometry --params`). Feel free to added them in the launch file and tune them.


## 2 - Localising with a built map
### 2.1 - AMCL 
#### 2.1.1 - Using the same plant stage 
![](https://github.com/LCAS/bacchus_lcas/blob/summer_school_2021/etc/images/amcl_localisation_stage0.png)
In order to localise using the 2D occupancy map created previously in section 1.1 with Hector SLAM, we can use the AMCL probabilistic localization system. To do so, change the `nav_map_yaml` paremeter in `~/row_ws/src/bacchus_lcas/bacchus_slam/amcl_localization.launch` to the map name created in section 1.1.

Then launch the following, and test the localisation perfomance:

`roslaunch bacchus_slam amcl_localization.launch`


#### 2.1.2 - Using another plant stage 
![](https://github.com/LCAS/bacchus_lcas/blob/summer_school_2021/etc/images/amcl_localisation_stage3.png)
In this step we will use the same map as in the previous step, however we will change the plant stage simulating that some time has passed since the mapping activity, and the plants have grown.

To do so, change the `world_name` parameter in `~/row_ws/src/bacchus_lcas/bacchus_slam/amcl_localization.launch` to `summer_school_stage3`. Check again the localisation performance running again the system with:

`roslaunch bacchus_slam amcl_localization.launch`

#### 2.1.3 - Spawning the robot into different location in the map (optional)
This activity is mainly to test if the localization algorithm can recover the robot location if it has been spawn into new location, in robotics community this is known as 'Kidnapped robot problem'. 

For example to spawn the robot at (10,10), run the following command:

`roslaunch bacchus_slam amcl_localization.launch X_INIT:=10 Y_INIT:=10`


### 2.2 - RTAB-SLAM
Following the same concept as in section 2.1, we are going to test now the RTAB-SLAM framework in localisation only mode. 
#### 2.2.1 - Using the same plant stage 
In order to localise with the map created in section 1.3 with RTAB-SLAM, we need to change the `localization` parameter in `~/row_ws/src/bacchus_lcas/bacchus_slam/rtabmap_rgbd_slam.launch` to `True`.
And then run:

`roslaunch bacchus_slam rtabmap_rgbd_slam.launch`

Or we can pass the `localization` argument through the command line as follows:

`roslaunch bacchus_slam rtabmap_rgbd_slam.launch localization:=True`

#### 2.2.2 - Using another plant stage 
In this step we will use the same map as in the previous step, however we will change the plant stage simulating that some time has passed since the mapping activity, and the plants have grown.

To do so, change the `world_name` parameter in `~/row_ws/src/bacchus_lcas/bacchus_slam/rtabmap_rgbd_slam.launch` to `summer_school_stage3`. Check again the localisation performance running again the system with:

`roslaunch bacchus_slam rtabmap_rgbd_slam.launch`

#### 2.2.3 - Spawning the robot into different location in the map (optional)
For example to spawn the robot at (10,10), run the following command:

`roslaunch bacchus_slam rtabmap_rgbd_slam.launch localization:=true X_INIT:=10 Y_INIT:=10`


# Navigation:
In order to control the robot with the keyboard. Launch the following command after the simulation has started:

`roslaunch bacchus_slam thorvald_teleop.launch`

The instructions on how to give the command will appear on screen.

NOTE: Remember that in order to provide the moving inputs, the terminal window/tab with the previous `roslaunch` command has to be the active window.
