


```shell
ros2 topic pub --once /sas_g1/g1_1/set/target_base_height std_msgs/msg/Float64 "{data: 0.0}"
```


```shell
ros2 launch sas_legged_client_window sas_legged_client_window_launch.py legged_robot_prefix:=sas_g1/g1_1
```