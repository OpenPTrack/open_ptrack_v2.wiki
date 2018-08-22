The following instructions will get you a copy of OpenPTrack running using Docker. 

## Prerequisites

Please see [Supported Hardware](https://github.com/OpenPTrack/open_ptrack_v2/wiki/Supported-Hardware). 

Docker, nvidia driver, nvidia-docker are required to be installed before using Open_PTrack docker images and this page guides you through the process.

### Installation
Clone the open_ptrack_docker_config repository:

    git clone https://github.com/OpenPTrack/open_ptrack_docker_config.git
    cd open_ptrack_config

If you have not yet installed docker and nvidia-docker 2 and nvidia-384 execute the following:

    chmod +x setup_host
    ./setup_host
`./setup_host` will install docker and nvidia-docker 2 and nvidia-384 driver.

**N.B.:** If you have nvidia-docker 1.0 installed, you need to remove it and all existing GPU containers before running `./setup.host`. Run the following to do this:

  ` sudo docker volume ls -q -f driver=nvidia-docker | xargs -r -I{} -n1 docker ps -q -a -f volume={} | xargs -r docker rm -f`

 ` sudo apt-get purge -y nvidia-docker`


After successfully executing `setup_host`, reboot your system. After rebooting your system test nvidia-docker 2 by running

`sudo docker run --runtime=nvidia --rm nvidia/cuda nvidia-smi`

You should see an output similar to this:

```
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 384.130                Driver Version: 384.130                   |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce GTX 750 Ti  Off  | 00000000:01:00.0  On |                  N/A |
| 40%   31C    P8     1W /  38W |    188MiB /  1998MiB |      1%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
+-----------------------------------------------------------------------------+
```

## Build Docker Images (Optional)
This step is not required to run OpenPtrack as pre-built images are already available. If however you want to build the images yourself, this project contains two images: `open_ptrack-dep` and `open_ptrack`. Dockerfiles for both images are located in open_ptrack_v2/docker/

Clone the open_ptrack_v2 repository:

    git clone https://github.com/OpenPTrack/open_ptrack_v2.git
    cd open_ptrack_v2/docker/


* ### open_ptrack-dep
open_ptrack-dep is the base image for open_ptrack and includes all the dependencies required for open_ptrack. This image is based on nvidia/opengl:1.0-glvnd-runtime-ubuntu16.04, contains all the installation processes for open_ptrack and it is based on the instructions [here](https://docs.google.com/document/d/1iagy-zU1cbV92YQI6EJhieM5-09BGrVsVmmz0QjK0XA/edit) . 
To build the image :

    cd open_ptrack-dep
    sudo docker build -t openptrack/open_ptrack-dep .

Note : dot (.) is part of the command. It means the current directory. This build could take more than an hour. 

* ### open_ptrack
open_ptrack is based on open_ptrack-dep. This image includes open_ptrack installation.

To build the image:

     cd ~/open_ptrack_v2/docker/
     cd open_ptrack/
     sudo docker build -t openptrack/open_ptrack .
    

or to choose a specific branch

     cd ~/open_ptrack_v2/docker/
     cd open_ptrack
     sudo docker build -t openptrack/open_ptrack --build-arg branch=branch_name .

Note : dot (.) is part of the command. It means the current directory. 


## Running containers
After installing the [prerequisites](), simply start a single_camera_tracking or multi_camera_tracking container depending on your need. 
 
### single_camera_tracking 

**Instructions:**

```
cd ~/open_ptrack_docker_config
cd single_camera_tracking
chmod +x run_single_camera
./run_single_camera
```
To remove the container run : `./run_multicamera.sh -r`

To stop the container run: `./run_multicamera.sh -s`

### multi_camera_tracking 

**Instructions:**

```
cd ~/open_ptrack_docker_config
cd multi_camera_tracking
```

Edit ros_network.config inside multi_camera_tracking to match your system network configuration and then run:

```
chmod +x run_multi_camera
./run_multi_camera
```
To remove the container run : `./run_multicamera.sh -r`

To stop the container run: `./run_multicamera.sh -s`
 

Once your container is running, follow Time Synchronization on the wiki [here](https://github.com/OpenPTrack/open_ptrack_v2/wiki/Time-Synchronization) and then continue with the rest of the calibration.

## Deployment
To create a new terminal for a running container for example during calibration or multi camera tracking or face recognition, simply open a new terminal and follow the same procedure as above. 