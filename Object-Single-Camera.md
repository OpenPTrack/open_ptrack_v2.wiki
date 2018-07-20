To run just object detection on a single camera, run the following command:

`roslaunch tracking single_camera_tracking_node.launch enable_pose:=false enable_people_tracking:=false enable_object:=true`

It is also possible to run with other modules activated by setting the enable flags for the modules to true. For example, the command below sets all modules to true:

`roslaunch tracking single_camera_tracking_node.launch enable_pose:=true enable_people_tracking:=true enable_object:=true`


Note: Depending on your graphic processor, running pose annotation with the other two modules activated may be too much for your node.