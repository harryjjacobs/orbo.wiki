Clone the repository using `git clone https://github.com/harryjjacobs/orbo.git`

The following is the order in which the code in the workspaces should be built using `catkin_make`: 
* `drivers_ws`
* `orbo_ws`
* `orbo_simulation_ws`
* `vrep_ros_interface_ws`

Then use `source source_all.bash` in order to source all of the workspaces.

After building the packages in the `vrep_ros_interface_ws` workspace copy `vrep_ros_interface_ws/devel/lib/libv_repExtRos.so` to the directory containing V-REP.