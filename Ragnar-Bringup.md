# To bring up Ragnar
1. make sure that Ragnar is correctly connected [[Robot-connection]]

## for simulation
```
roslaunch ragnar_support simulate.launch
```

## for real robot
1. launch the Ragnar bring up
  ```
  roslaunch ragnar_support bringup.launch [robot_ip:=xxx.xxx.xxx.xxx] [state_port:=xxxx]
  ```
2. enable the encoders, by navigating your web-browser to Ragnar's IP and clicking on the home button once
 * check that encoders have been enabled by checking the position entry of the **/joint_states** topic, if the output is not zeros, then the encoders are active. 

 `rostopic echo /joint_states`
 * **Note:** it is recommended to click on the home button a second time to move the robot to the home position.
 * **Note:** in the near future encoder activation will be bundled with the robot's bringup.


