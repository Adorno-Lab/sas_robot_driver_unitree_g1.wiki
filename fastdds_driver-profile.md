```shell
cat > /tmp/fastdds_driver.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<dds xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
  <profiles>
    <transport_descriptors>
      <transport_descriptor>
        <transport_id>udp_non_blocking</transport_id>
        <type>UDPv4</type>
        <sendBufferSize>4194304</sendBufferSize>
        <receiveBufferSize>4194304</receiveBufferSize>
        <non_blocking_send>true</non_blocking_send>
      </transport_descriptor>
    </transport_descriptors>
    <participant profile_name="driver_participant" is_default_profile="true">
      <rtps>
        <userTransports>
          <transport_id>udp_non_blocking</transport_id>
        </userTransports>
        <useBuiltinTransports>false</useBuiltinTransports>
      </rtps>
    </participant>
    <data_writer profile_name="driver_writer" is_default_profile="true">
      <times>
        <heartbeatPeriod><sec>0</sec><nanosec>100000000</nanosec></heartbeatPeriod>
      </times>
    </data_writer>
  </profiles>
</dds>
EOF

# Without this, the kernel caps the buffers at ~208 KB (lost on reboot)
sudo sysctl -w net.core.wmem_max=8388608 net.core.rmem_max=8388608

``shell

```shell
docker run -it --name=g1_low_level_driver --rm --network=host --ipc=host \
    --cap-add=SYS_NICE --ulimit rtprio=99 \
    --env=ROS_DOMAIN_ID=77 \
    -v /tmp/fastdds_driver.xml:/root/fastdds_driver.xml:ro \
    --env=FASTRTPS_DEFAULT_PROFILES_FILE=/root/fastdds_driver.xml \
    sas_unitree_g1_jazzy_dev:latest \
    /bin/bash -ic "source /opt/ros/jazzy/setup.bash && ros2 launch sas_robot_driver_unitree_g1 start_low_level_driver.py domain_id:=0 network_interface:=eth0 low_level_thread_priority:=realtime; exec bash"
```



```shell
echo -e "net.core.wmem_max=8388608\nnet.core.rmem_max=8388608" | sudo tee /etc/sysctl.d/60-dds-buffers.conf
sudo sysctl --system
```