


```shell
ros2 topic pub --once /sas_g1/g1_1/set/target_base_height std_msgs/msg/Float64 "{data: 0.0}"
```


```shell
ros2 launch sas_legged_client_window sas_legged_client_window_launch.py legged_robot_prefix:=sas_g1/g1_1
```


```shell

ros2 launch sas_legged_client_window sas_legged_client_window_launch.py legged_robot_prefix:=sas_g1/g1_1
[INFO] [launch]: All log files can be found below /home/s55322jq/.ros/log/2026-10-21-14-24-51-147947-clerice-1658133
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [sas_legged_client_window-1]: process started with pid [1658137]
[sas_legged_client_window-1] terminate called after throwing an instance of 'rclcpp::exceptions::InvalidParameterValueException'
[sas_legged_client_window-1]   what():  parameter_value_from failed for parameter 'own_driver_limb_prefixes': No parameter value set
[ERROR] [sas_legged_client_window-1]: process has died [pid 1658137, exit code -6, cmd '/home/s55322jq/ros2_ws/install/sas_legged_client_window/lib/sas_legged_client_window/sas_legged_client_window --ros-args -r __node:=sas_legged_client_window --params-file /tmp/launch_params_8d5hsynn'].

```


```shell
ros2 run sas_legged_client_window sas_legged_client_window --ros-args -p legged_robot_prefix:=sas_g1/g1_1
```