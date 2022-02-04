The main planning code can be found in the [`python`](https://github.com/UBCSailbot/local-pathfinding/tree/master/python) directory.

## ROS Topics

![UBC Sailbot Local Pathfinding Diagram July 10 2021 png](https://user-images.githubusercontent.com/26510814/125177488-feb8db80-e190-11eb-8d72-b7960b9380c3.png)

### Inputs

- `/sensors` - Sensors message containing GPS, wind sensor, accelerometer data, and more. 
- `/AIS` - AISMsg message containing latlon, heading, and speed information about other ships
- `/globalPath` - path message containing a list of latlon waypoints

### Outputs

- `/desired_heading_degrees` - heading message containing the desired heading the autonomous boat should follow (for downstream controller)