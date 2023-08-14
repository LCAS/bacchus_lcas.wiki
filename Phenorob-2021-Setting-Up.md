# Setting up:

We'll be running a ready-to-go system in a docker container. It's best to install this on your own computer, if your computer is powerful enough. Containerisation with Docker means that you can run our Ubuntu+ROS system on any host operating systems (Windows, Mac, Linux) that docker supports. Please follow the instructions below to install docker and run our docker image. If, however, you have no suitable computer available to run docker and our software, we can offer you [remote access](PhenoRob-Summer-School-Remote-Access) on one of our machines. Please note that this is a fallback solution, your experience will be better if you install the software as described below.

##  1 - Install docker
The only requirement to launch our system is to have docker installed. On Linux, to do so follow the next 2 steps, on other platforms, check https://docs.docker.com/get-docker/:

`curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh get-docker.sh`


To verify that Docker is installed correctly, run the `hello-world` image with:

`sudo docker run hello-world`

This command downloads a test image and runs it in a container. When the container runs, it prints an informational message and exits. The output of the last command would look something like this: 

![docker-hello-world](https://user-images.githubusercontent.com/16346552/130629362-e016b7d3-31ef-45f6-8841-5e446ad54ab8.png)

## 2 - Get our Docker image
Everything that is required to run our system including all dependencies is contained in our Docker image. 
In order to get it, run the following command: (~7GB free disk space required)

First, log into the L-CAS docker registry: `docker login lcas.lincoln.ac.uk`, use username `lcas` and password `lincoln`
Then, to run the image execute the following command:
 
`sudo docker pull lcas.lincoln.ac.uk/lcas/bacchus_lcas:summer_school_2023`

NOTE: If you are interested to get the source code in the future, please check:
https://github.com/LCAS/bacchus_lcas/tree/summer_school_2023


## 3 - Run the Docker image and access the virtual desktop

First, log into the L-CAS docker registry: `docker login lcas.lincoln.ac.uk`, use username `lcas` and password `lincoln`
Then, to run the image execute the following command:

`sudo docker run --rm -p 6080:80 -e RESOLUTION=1920x1080 lcas.lincoln.ac.uk/lcas/bacchus_lcas:summer_school_2023`

NOTE: to stop the running image container do `Control+C` in the terminal where the previous `docker run` command was executed. You may change the resolution to something that suits you. You may change the resolution to something that suits your setup better.

Then, to access the virtual desktop, go to a web browser and type `http://localhost:6080`, you should see something like the image below.

![](https://github.com/LCAS/bacchus_lcas/blob/summer_school_2021/etc/images/virtual_desktop.png)

