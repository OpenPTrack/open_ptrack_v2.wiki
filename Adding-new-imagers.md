This page is a working document to help others add imagers to OpenPTrack.  

## ROS Wrapper
Each imager needs a ROS wrapper to subscribe to the various topics (i.e. data) needed to run tracking. Most imagers already have this; for example, we currently use [kinect2_bridge](https://github.com/code-iai/iai_kinect2/tree/master/kinect2_bridge)e for the Kinect v2, Stereolab's [zed-ros-wrapper](https://github.com/stereolabs/zed-ros-wrapper) for the Zed, and Intel's [realsense-ros](https://github.com/IntelRealSense/realsense-ros) wrapper for the realsense. This document assumes that you already have a ROS wrapper and doesn't cover how to make your own. Suggestions for external resources to help write a ROS wrapper are appreciated and will be added to this document as we find them.

## Launch files
The ROS wrapper will expose and publish the relevant topics for the imager. We then have to wire these topics to the appropriate nodes for OpenPTrack. This section walks through the launch files for a single camera RealSense as an example (TODO: multi-camera example). 

There are a series of imager specific launch files for each imager, as well as general launch files that are used for all imagers. You can follow these launch files starting with the base single camera [launch file](https://github.com/OpenPTrack/open_ptrack_docker_config/blob/223ce4a792e5f0a72e2b2b00e044bee3dfec4068/single_camera_tracking/open_ptrack_config/tracking/launch/single_camera_tracking_node.launch). The following tree summarizes these files:
![files](https://github.com/OpenPTrack/open_ptrack_v2/blob/master/images/add_imager.png)


For example, in the case of the RealSense, we first launch the imager using the launch file provided from the wrapper. Then for each tracking module (person/object/pose tracking), we launch a generic tracking node (which is the same for every imager) and an imager specific launch file. In this imager-specific file, you'll need to change the topic names to match those published by the Orbecc wrapper.


There may be further issues/peculiarities you run into while doing this, but hopefully this helps you get started. Again, I'll be adding notes to the wiki about this, and will update this thread when that has been completed!