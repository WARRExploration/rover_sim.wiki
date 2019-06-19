**To get more information about one of the scripts call it with the `--help` flag.**

# from existing files 
Create folder named after the world and copy all the provided files into that folder.

The folder should have following structure
```
worlds
|_ <world_name>
    |_ Heightmap.csv (Heightmap in matrix notation [DTM_v2])
    |_ Landmarks.csv
    |_ Waypoints.csv
    |_ start.yaml (the spawning position of the rover [start_x, start_y, start_z])
```
call script `rosrun rover_sim build_world.py /path/to/world`

# rebuild world
recall script `rosrun rover_sim build_world.py /path/to/world`

changes you made in `world.world` will not be overwritten (like adding additional models, turning of shadows)

# random
create the above folder-structure and files with the help of `rosrun rover_sim generate_random_heightmap.py` and manually creating the Landmarks and Waypoints or using one of the templates.
