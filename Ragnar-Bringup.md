# To bring up Ragnar
1. make sure that Ragnar is correctly connected [[Robot-connection]]

## for simulation
```
roslaunch ragnar_support simulate.launch
```

## for real robot
```
roslaunch ragnar_support bringup.launch [robot_ip:=xxx.xxx.xxx.xxx] [state_port:=xxxx]
```
