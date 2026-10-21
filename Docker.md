


```shell
docker buildx build --platform linux/arm64 \
  -t sas_robot_driver_unitree_g1:latest \
  -f docker/sas_robot_driver_unitree_g1/Dockerfile \
  --load .
```


```shell
docker buildx build --platform linux/arm64 -t sas_robot_driver_unitree_g1:latest -f docker/sas_robot_driver_unitree_g1/Dockerfile --build-arg BRANCH=base_height --load .
```