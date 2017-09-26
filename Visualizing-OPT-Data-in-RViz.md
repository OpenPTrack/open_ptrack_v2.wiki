The ROS Tool RViz makes it easy to view a variety of different internal data available in OpenPTrack.   

# Using RViz

Review the RViz manual here for information on it's basic operation: http://wiki.ros.org/rviz/UserGuide 

To add topics using the most appropriate visual display, click on Add > By Topic and then select the topic desired.  

# Visualizing the World
* **/opt_calibration/markers** - Calibration markers (camera position?)
* origin? 

# Visualizing Imager Data (Kinect 2) 
* **/<sensor_name>/depth_ir/points** - Point cloud per image
* RGB image? 
* camera position? 

# Visualizing Person Tracking Data
* **/tracker/tracks_smoothed** - Person tracks, smoothed (as reported in UDB)
* **/tracker/alive_ids** - IDs of tracks considered alive
* **/tracker/history_smoothed** - Historical trail of person tracks
* **/tracker/markers_array_smoothed** - ??
* **/detector/detections** - Raw detections (per detection node)
* **/tracker/markers** - ?? 

# Visualizing Object Tracking Data
* **/tracker/object_markers_array_smoothed** - Object tracks, smoothed (as reported in UDP)
* **/tracker/object_history** - Path history of objects
* Object ids? 

# Visualizing Pose Recognition Data
* **/tracker/skeleton_marker_array** - Raw skeletons
* **/recognizer/markers** - Recognized poses
* Pose id? 

