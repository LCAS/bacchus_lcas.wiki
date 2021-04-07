## 0 - Requirements

```bash
sudo apt-get install -y python3-vcstool python-catkin-tools
```
## 1 - Creating local workspace

```bash
mkdir -p ~/catkin_ws/src
```

## 2 - Getting the code

### From source (recommended)

```bash
cd ~/catkin_ws/src
git clone https://github.com/LCAS/bacchus_lcas.git
vcs import --input https://raw.githubusercontent.com/RobotnikAutomation/rbsherpa_sim/melodic-master/doc/rbsherpa_sim.repos  # Obtain the Robotnik modules
rosdep install --from-paths . --ignore-src -y
sudo dpkg -i rbsherpa_common/libraries/*  # install the controllers, robotnik_msgs and components
cd ..
catkin build  # compile the workspace
```

### From installed packages
1. Enable ROS and L-CAS Ubuntu repositories: https://github.com/LCAS/rosdistro/wiki#using-the-l-cas-repository
2. Install `sudo apt-get install ros-melodic-bacchus-gazebo`
Note: installing from source doesn't import the Robotnik platform, which still needs to be manually cloned and compiled.