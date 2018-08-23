To run just the person tracking module on a single camera, run the following command:

`roslaunch tracking single_camera_tracking_node.launch enable_pose:=false enable_people_tracking:=true enable_object:=false`

It is also possible to have all modules activated either with:

`roslaunch tracking single_camera_tracking_node.launch enable_pose:=true enable_people_tracking:=true enable_object:=true`

or simply:

`roslaunch tracking single_camera_tracking_node.launch`


It is possible to activate or deactivate modules by setting the flags to true or false. 

Note: Depending on your graphic processor, running pose annotation with the other two modules may be too much for your node.