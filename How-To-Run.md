Run the installation instructions [here](https://github.com/UBCSailbot/local-pathfinding/wiki/How-To-Install) before running.

## Running Local Pathfinding Main Loop + Mock Inputs + Visualizer 

The easiest way to run the local pathfinding system with ROS is to use multiple terminals. For each terminal, you will need to run `source ~/catkin_ws/devel/setup.bash` before running other commands (you can put this in your `~/.bashrc` file as well to do this automatically). To run the full pathfinding simulation, you can run: `roslaunch local_pathfinding all.launch"`. This runs:

* __The local pathfinding system__, which includes the main_loop, ros_interface, and global_wind nodes. This systems listens to input ROS topics, decides if it needs to recalculate a new local path, and then publishes a desired heading to be used by the downstream controller.

* __The local path visualizer__, which uses `matplotlib` to visualize the boat's position and heading, the local path, the other boats, and the wind speed and direction.

* __The mock inputs__, which are a placeholder for the real inputs.

![UBC Sailbot Local Pathfinding All Launch Aug 11 2021](https://user-images.githubusercontent.com/26510814/129068295-df42f08d-37a3-4b7c-9e50-b219e24ed2b6.png)

### Visualizing the simulation

The pathfinding tries to avoid large turns, avoid sailing upwind or downwind, and minimize the path length. It prefers straight line paths if possible, but when the wind does not permit, it will generate paths with tacking maneuvers. The cost function to create these tacking paths was developed from a sailboat reactive planning paper, which can be found [here](https://github.com/UBCSailbot/local-pathfinding/blob/master/docs/Tacking_Paper.pdf).

The local path visualizer creates a visualization of the system, which is shown below. The red triangle is the autonomous sailboat, the star is the next global waypoint, the light red circle/wedges are other boats, the dark blue circle/wedges are the projected positions of other boats, and the top left arrow shows the direction of the wind. Note that the local path avoid sailing upwind by sailing at a 45 degree angle with respect to the wind and that the local path only avoids the projected positions of other boats, which incentivizes it to sail behind other boats.

![Figure_1-1](https://user-images.githubusercontent.com/26510814/125178013-89033e80-e195-11eb-95f3-0143269f00fa.png)

You can also open OpenCPN to visualize the path finding progression over the entire map.

![opencpn_visualizer](https://user-images.githubusercontent.com/26510814/125177064-cb288200-e18d-11eb-8ffd-29df13ef60e3.png)

#### How to setup OpenCPN

<details><summary>Click me to expand</b></summary>
<p>

> These instructions assume that you've already got local_pathfinding set up withing the `src` directory of a catkin workspace. Also, the `catkin_make` and `source` commands have been omitted.

1. **Install OpenCPN**
    ```bash
    $ sudo apt install software-properties-common
    $ sudo add-apt-repository ppa:opencpn/opencpn
    $ sudo apt update
    $ sudo apt install opencpn
    ```

2. **Configure OpenCPN to listen to UDP port `localhost:65500`**

    Press the Options button

    ![DeepinSkjermbilde_velg-område_20200125191044](https://user-images.githubusercontent.com/1413378/73130065-721f5b00-3fa6-11ea-9b8f-b517839fd508.png)

    Under connections, add a new UDP connection at `0.0.0.0:65500`. Make sure to check _Receive Input on this Port_.

    ![DeepinSkjermbilde_Navigator_20200125185322](https://user-images.githubusercontent.com/1413378/73130059-4c925180-3fa6-11ea-8641-68c91c29135c.png)

    Click _OK_ and close the _Options_ window. You can (but shouldn't have to) confirm that OpenCPN is listening by using `netstat` from the `net-tools` package:
    ```bash
    $ sudo netstat -lp | grep opencpn
    udp        0      0 0.0.0.0:65500           0.0.0.0:*                           14613/opencpn      
    ```

3. **Run the mock ROS nodes**: Run the following commands in (preferably in separate terminals, or use `screen` or `tmux`)

    ```bash
    roscore
    rosrun local_pathfinding MOCK_AIS.py
    rosrun local_pathfinding MOCK_controller_and_boat.py
    rosrun local_pathfinding MOCK_UDP_bridge.py
    ```

4. **Launch OpenCPN**: The boats should now be visible in the OpenCPN map. The yellow arrows are AIS units.

    ![DeepinSkjermbilde_Navigator_20200126225929](https://user-images.githubusercontent.com/1413378/73155457-973bc880-408f-11ea-8228-d449d85b00dd.png)

5. **BONUS: Configure OpenCPN to show wind direction and speed**: Open the _Options_ window again, open the _Plugins_ tab. Enable the _Dashboard_ plugin, and hit _Preferences_.

    ![DeepinSkjermbilde_urxvt_20200126213457](https://user-images.githubusercontent.com/1413378/73152252-0d3a3280-4084-11ea-961e-2a810e224d14.png)

    Enable _Show this dashboard_, and add the _True Wind Angle and Speed_ instrument. Remove the others. Hit _OK_, and finally hit _OK_ again to close the _Options_ window.
    ![DeepinSkjermbilde_urxvt_20200126213601](https://user-images.githubusercontent.com/1413378/73152281-25aa4d00-4084-11ea-8f63-709ff6dd278d.png)

</p>
</details>

### Arguments for all.launch

All of the arguments for `all.launch` are optional. Below is a non-exhaustive list of the arguments:

* `speedup` - Float value that changes the speed at which the simulation is run. Default: `1.0`

* `global_wind_direction_degrees` - Float value that sets the global wind direction.

* `global_wind_speed_kmph` - Float value that sets the global wind speed.

* `obstacle_type` - String value that changes the obstacle representation of AIS ships. Accepted types are: `"ellipse"`, `"wedge"`,`"circles"`, `"hybrid_circle"`, and `"hybrid_ellipse"`. Default: `"hybrid_circle"`

* `screenshot` - Bool value that sets if screenshots should be taken each time `createPath` is run. Default: `false`.

* `plot_pathfinding_problem` - Bool value that sets if a plot of the pathfinding problem should shown each time `createPath` is run. Default: `false`.

* `random_seed` - Int value that we set the random seed to. Default: `""`, which results in the random seed being set by time.

* `wandb` - Bool value that sets if data should be logged to [wandb](https://wandb.ai/ubcsailbot) for analysis. Need to login with UBC Sailbot credentials to log. Default: `false`.

* `land_mass_file` - String value that is the path (relative to this repo's root directory) to a CSV land mass file. Default `""`, no land mass.
    * Creating land mass files: https://github.com/UBCSailbot/local-pathfinding/pull/240#issuecomment-934127381
    * Example: `land_mass_file:="land_masses/land_mass_2.csv"`

### Run a specific saved pathfinding scenario

<details><summary>Click me to expand</b></summary>
<p>

ais\_file - sets AIS boat positions, speeds, and directions

gps\_file - sets sailbot's initial position latlon

goal\_file - sets the goal latlon (note: this is the final goal, not necessarily the first waypoint of the global path if it is sufficiently far away from the sailbot start

wind\_file - sets the initial wind speed and direction

**How to run an integration test:**

* Source the workspace
* Navigate to a json test directory eg: `cd json/obstacles-currently-btwn-moving-away_goal-south_wind-east`
* Run pathfinding with the json files in this directory: `roslaunch local_pathfinding all.launch ais_file:=$(pwd)/myAIS.json gps_file:=$(pwd)/myGPS.json goal_file:=$(pwd)/myGoal.json wind_file:=$(pwd)/myWind.json`

Each test directory name describes the obstacles, goal, and wind setup for each test.

**How to create your own files:**

You can create your own unit test files by copying the json files here, or by starting a simulation and then running (in another terminal) `rosrun local_pathfinding json_dumper.py`, which will save the current AIS and GPS conditions into files in your current directory.

</p>
</details>

### Interacting with the simulator

During a simulation, you can run:

* `rostopic pub /requestLocalPathUpdate` then press TAB repeatedly to get a default messsage. Then send it to request a local path change, which will only actually change if the new path is lower cost than the current one.

* `rostopic pub /forceLocalPathUpdate` then press TAB repeatedly to get a default messsage. Then send it to force a local path change, which will change the path, regardless if the new path is lower cost than the current one or not.

* `rostopic pub /changeGPS` then press TAB repeatedly to get a default message. Edit the message to get sailbot position and speed that you want. This will change the sailbot position.

* `rosparam set /global_wind_direction_degrees 70` to update the global wind direction.

* `rosparam set /global_wind_speed_kmph 5` to update the global wind speed.

* `rosparam set /plot_pathfinding_problem true` to start plotting the pathfinding problem at each call to `createPath`. Can change `true` to `false` to turn it off.

* `rosparam set /screenshot true` to start screenshotting at each call to `createPath`. Can change `true` to `false` to turn it off.

* `rosparam set /obstacle_type <selected_obstacle_type>` (replace <selected_obstacle_type> with the one you want) to change the obstacle representation type. Accepted values are described in the arguments section above.

#### Add or remove AIS boats

<details><summary>Click me to expand</b></summary>
<p>

Ensure all nodes are launched. Use `roslaunch local_pathfinding all.launch`

**Add Boats**

Type `rostopic pub /new_boats ...` and press Tab twice to generate a message template and fill in the parameters for the ship you would like to add.

**Delete Boats**

Type `rostopic pub /delete_boats` and press Tab twice. Fill in the ID of the boats you want to remove.

**Add boats using other methods**

Type `rostopic pub /boat_on_path ...` and press Tab twice.

specify the addType as one of the following options:

1. `addType = latlon` will just publish a boat with the specified parameters in addBoat.ship

2. `addType = nextWaypoint` will publish a boat at the next localWaypoint with the specified ID, heading, and speed in addBoat.ship (lat lon params are ignored)

3. `addType = onBoat` will publish a boat at the current location of the Sailbot with the specified ID, heading, and speed in addBoat.ship (lat lon params are ignored)

4. `addType = index` will publish a boat at localPath[addBoat.waypointIndex] with the specified ID, heading, and speed in addBoat.ship (lat lon params are ignored)

</p>
</details>

### Seeing more information about a simulation

You can run `rostopic echo /` then press TAB repeatedly to see the available topics for listening. One of the most useful is `rostopic echo /localPathCostBreakdown` to see how the local path cost is being calculated.
