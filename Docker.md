


```shell
docker buildx build --platform linux/arm64 \
  -t sas_robot_driver_unitree_g1:latest \
  -f docker/sas_robot_driver_unitree_g1/Dockerfile \
  --load .
```


```shell
docker buildx build --platform linux/arm64 -t sas_robot_driver_unitree_g1:latest -f docker/sas_robot_driver_unitree_g1/Dockerfile --build-arg BRANCH=base_height --load .
```

```shell
docker save -o  sas_robot_driver_unitree_g1.tar.gz sas_robot_driver_unitree_g1:latest
```

```shell
scp -r sas_robot_driver_unitree_g1.tar.gz unitree@192.168.8.245:/home/unitree/
```