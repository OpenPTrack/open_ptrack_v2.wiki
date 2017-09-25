### Supported Imagers

RGB-D Imagers currently supported:

* [Mesa SwissRanger 4500](http://www.mesa-imaging.ch/products/sr4500/)
* [Kinect v2](http://support.xbox.com/en-US/browse/xbox-one/kinect?icid=furl_xboxone-kinect)
* [ZED Setero Camera](https://www.stereolabs.com)

Legacy:
* [Kinect v1](http://www.microsoftstore.com/store/msusa/en_US/pdp/Kinect-for-Xbox-360/productID.253169000) (XBOX, not Kinect for Windows)
* [Stereo Camera](http://wwx.ptgrey.com//USB3/Blackfly) (Point Grey BlackFly - USB or IP) 

**N.B.:** These images should still function with OpenPtrack v2, however driver updates that are not supported by the OpenPTrack Team


### Supported Hardware
The main requirement for each compute node: Linux-compatible x86 hardware capable of running Ubuntu 16.04 and the Robot Operating System (ROS). Most likely, one compute node will be needed per imager. Our deployment experience suggests that modern Ubuntu-compatible machines with i7 CPUs and at least 8 GB RAM constitute a good setup for each node. Running on pre-2011 hardware is not recommended. OpenPTrack will not compile on a machine with less than 2.7GB RAM.  

Faster CPU(s) can mean better tracking performance, and may also enable running more than one detection process (i.e., more than one sensor) per node. Do not run any node close to 100% CPU utilization, or tracking performance suffer will most likely suffer. 

Kinect v2 support requires a CUDA-capable GPU. The NVIDIA GPUs that have been tested so far: NVidia GeForce 650, 660, 670, 740, 750, 760, 770, 840, 850, 860, 870, 1070, and 1080.

**N.B.:**pose annotation requires a NVidia 1070 or 1080 chip set with the 1080 being recommend.


The [Deployment Guide](https://github.com/OpenPTrack/open_ptrack/wiki/Deployment-Guide) contains additional hardware recommendations, in the [Tested Hardware](https://github.com/OpenPTrack/open_ptrack/wiki/Tested-Hardware) section.

### Supported OS

* Person and object detection and tracking & pose annotation hosts: Ubuntu 16.04. 
* Consumers: Any platform that can receive UDP datagrams.