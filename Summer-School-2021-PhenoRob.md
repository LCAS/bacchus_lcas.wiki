# Setting up:
###  1 - Install docker
The only requirement to launch our system is to have docker installed. To do so follow the next 2 steps:

`curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh test-docker.sh`


To verify that Docker is installed correctly, run the `hello-world` image with:

`sudo docker run hello-world`

This command downloads a test image and runs it in a container. When the container runs, it prints an informational message and exits.

### 2 - Get our Docker image
Everything that is required to run our system including all dependencies is contained in our Docker image. 
In order to get it, run the following command: (9GB free required)
 
`sudo docker pull lcasuol/bacchus_gazebo`

NOTE: If you are interested to get the source code in the future, please check:
https://github.com/LCAS/bacchus_lcas/tree/summer_school_2021


### 3 - Run the Docker image and access the virtual desktop
To run the image execute the following command:
`sudo docker run --name phenorob -p 6080:6080  lcasuol/bacchus_gazebo`

NOTE: to stop the running image container run:  `sudo docker stop phenorob`

Then, to access the virtual desktop, go to a web browser, type `localhost:6080` and then click on `vnc_lite.html`:
![](https://github.com/LCAS/bacchus_lcas/blob/summer_school_2021/etc/images/access_virtual_desktop.png)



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
`roslaunch bacchus_slam hector_slam.launch`

Hector SLAM parameters can be changed in `/bacchus_lcas/bacchus_slam/launc/hector_slam.launch` 

**Parameters to tune:**
* a) laser_min_dist    [Default: 0.4]: The minimum distance [m] for laser scan endpoints to be used by the system. Scan endpoints closer than this value are ignored.
* b) laser_max_dist    [Default: 30.0]: The maximum distance [m] for laser scan endpoints to be used by the system. Scan endpoints farther away than this value are ignored.
* c) laser_z_min_value [Default: -1.0]: The minimum height [m] relative to the laser scanner frame for laser scan endpoints to be used by the system. Scan endpoints lower than this value are ignored.
* d) laser_z_max_value [Default: 1.0]: The maximum height [m] relative to the laser scanner frame for laser scan endpoints to be used by the system. Scan endpoints higher than this value are ignored.


### 1.2 - LIO-SAM
`roslaunch bacchus_slam lio_slam.launch`
 
 LIO-SAM parameters could be found in <catkin_ws>/src/liosam/config/params.yaml 

Parameters to tune are the loop closure params:
* a) loopClosureEnableFlag [Default: true]
* b) loopClosureFrequency [Default: 1.0, Hz]
* c) surroundingKeyframeSize [Default: 50] 
* d) historyKeyframeSearchRadius [Default: 15.0, meters]
* e) historyKeyframeSearchTimeDiff [Default: 30.0, seconds]
* f) historyKeyframeSearchNum [Default: 25]
* g) historyKeyframeFitnessScore [Default: 0.3]


### 1.3 - RTAB-SLAM
`roslaunch bacchus_slam rtabmap_slam.launch`

 RTAB-MAP has around 460 params that could be tuned, the full list could be found [here](https://github.com/introlab/rtabmap/blob/master/corelib/include/rtabmap/core/Parameters.h). However, due to time brevity, we will be experimenting with the following parameters: 
* a) Optimizer_Strategy [Default: 2, Graph optimization strategy: 0=TORO, 1=g2o, 2=GTSAM and 3=Ceres.]
* b) Optimizer_Iterations [Default: 20, Optimization iterations. ]
* c) Optimizer_Epsilon [Default: 0.001, Stop optimizing when the error improvement is less than this value.]
* d) Reg_Strategy [Default: 1, Loop closure transformation: 0=Visual, 1=ICP, 2=Visual+ICP]
* e) Reg_Force3DoF [Default: true, Force 3 degrees-of-freedom transform (3Dof: x,y and yaw). Parameters z, roll and pitch will be set to 0.]
* f) Odom_Strategy [Default: 0, 0=Frame-to-Map (F2M) 1=Frame-to-Frame (F2F) 2=Fovis 3=viso2 4=DVO-SLAM 5=ORB_SLAM2 6=OKVIS 7=LOAM 8=MSCKF_VIO 9=VINS-Fusion.]
* g) Icp_CorrespondenceRatio [Default: 0.3, Ratio of matching correspondences to accept the transform.]
* h) Vis_MinInliers [Default: 15, 3D visual words minimum inliers to accept loop closure.]
* i) Vis_InlierDistance [Default: 0.1, 3D visual words correspondence distance]
* j) GridGlobal_MinSize [Default: 20, Minimum map size (m).]
* k) RGBD_ProximityBySpace [Default: true, Local loop closure detection (using estimated position) with locations in WM.]


## 2 - Localising with a built map
* a) Hector SLAM: `roslaunch bacchus_slam hector_localization.launch`
* b) RTAB-SLAM: `roslaunch bacchus_slam rtabmap_slam.launch localization:=true`

### 2.1 - Using the same plant stage
> sdwfasdfasdf
### 2.2 - Using a different plant stage
 
### REMOVE: List of experiments:

- mapping with all the SLAM system and tuning them with the parameters specified in the previous section. 

- 2 worlds where the plants are the same but the terrain is different (1 flat, 1 bumpy): to show the difference between indoor-like environment vs going outdoors where the terrain is more difficult and we cannot rely on the wheel odometry.

- mapping and then localisation with RTAB/hector between two different plant stages: to show the consequences of temporal changes in the structure of the environment. 

# REMOVE: Navigation:
regarding navigation, we can make the robot move with teleoperation as the activity will be more engaging in that way. 
 
Since we have the move_base ready, we can also give the possibiliy to make the robot move autonomusly between a set of predefined poses.

