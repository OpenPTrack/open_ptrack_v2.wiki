## Overview of an OpenPTrack's Components

When setting up an OpenPTrack system, you will need, at a minimum, an imager and a computer to connect it to. This will allow you to run person tracking with the single imager. However, to take full advantage of OpenPTrack's features multiple images, with Nvidia CUDA graphics cards are required along with consumer grade networking equipment. For example this is the hardware required for a (3) Kinect v2 OpenPTrack system that can run **person tracking, object tracking, pose annotation, and can utilize YOLO** for person detection:

* (3) - Computers with i7 Intel processors
* (3) - Nvidia 1070 or 1080 graphic processors (for pose annotation), or other NVidia GPU for Kinect v2 integration.
* (3) - Microsoft Kinect v2
* (1) - Router
* (1) - Networking Switch (if needed)

This is in addition to any interconnects needed such as cat5e/6 cables, power cabling, etc. 

A person and object tracking system would be similar to the system outlined above, but the GPU requirements are less constrained. Any Nvidia GPU with an architecture of **870** or above will suffice for person and object tracking. 