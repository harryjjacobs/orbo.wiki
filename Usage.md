1. Run `roslaunch vrep_orbo_simulation vrep_orbo_rviz_launch.launch` in order to start RVIZ with the orbo model.  Make sure you have run `source source_all.bash` beforehand to "source" the appropriate `.sh` files.

2. Set the VREP_ROOT environment variable.

`VREP_ROOT` is used to determine the location of the V-REP `.sh` executable.
This can be set by running `export VREP_ROOT=path/to/vrep_directory`, for example: `export VREP_ROOT=~/V-REP_PRO_EDU_V3_6_2_Ubuntu16_04/`. Alternatively this command can be added to source_all.bash.

3. Run `roslaunch vrep_orbo_simulation vrep_orbo_engine_launch.launch` in order to launch V-REP with the orbo model scene. Don't forget to run `source source_all.bash` in the new shell.

Then run V-REP using `./vrep.sh` in the V-REP directory, and open the `orbo_empty_world.ttt` scene located in `/home/harryjjacobs/orbo_wss/orbo_simulation_ws/src/vrep_orbo_simulation/scene` (alternatively `./vrep.sh -q ~/path/to/orbo_empty_world.ttt`.

4. Start the simulation in V-REP to begin publishing the tf messages.