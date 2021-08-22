# Setting up:
###  1 - Install docker
The only requirement to launch our system is to have docker installed. On Linux, to do so follow the next 2 steps, on other platforms, check https://docs.docker.com/get-docker/:

`curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh test-docker.sh`


To verify that Docker is installed correctly, run the `hello-world` image with:

`sudo docker run hello-world`

This command downloads a test image and runs it in a container. When the container runs, it prints an informational message and exits.

### 2 - Get our Docker image
Everything that is required to run our system including all dependencies is contained in our Docker image. 
In order to get it, run the following command: (8GB free disk space required)
 
`sudo docker pull sergimolina/phenorob_summer_school_2021:latest`

NOTE: If you are interested to get the source code in the future, please check:
https://github.com/LCAS/bacchus_lcas/tree/summer_school_2021


### 3 - Run the Docker image and access the virtual desktop
To run the image execute the following command:

`sudo docker run --rm -p 6080:80 -e RESOLUTION=1280x720  sergimolina/phenorob_summer_school_2021:latest`

NOTE: to stop the running image container do `Control+C` in the terminal where the previous `docker run` comand was executed.

Then, to access the virtual desktop, go to a web browser and type `localhost:6080`.
