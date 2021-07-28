# Pre-set up:
The only requirement to launch our system is to have docker installed. To do so following the next steps:

`curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh test-docker.sh`

To verify that Docker is installed correctly, run the `hello-world` image:
`sudo docker run hello-world`
This command downloads a test image and runs it in a container. When the container runs, it prints an informational message and exits.

# List of SLAM frameworks to use:
- 2D lidar: Hector SLAM
- 3D lidar: LIO-SAM
- RGB-D: RTAB-SLAM

# Paremeters:
HECTOR

LIO-SAM

RTAB-SLAM

# List of experiments:

- mapping with all the SLAM system and tuning them with the parameters specified in the previous section. 

- 2 worlds where the plants are the same but the terrain is different (1 flat, 1 bumpy): to show the difference between indoor-like environment vs going outdoors where the terrain is more difficult and we cannot rely on the wheel odometry.

- mapping and then localisation with RTAB/hector between two different plant stages: to show the consequences of temporal changes in the structure of the environment. 

# Navigation:
regarding navigation, we can make the robot move with teleoporation as the activbity will be more engaging in that way. 
 
Since we have the move_base ready, we can also give the possibiliy to make the robot move autonomusly between a set of predefined poses.

