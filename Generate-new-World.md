# from existing files 
Create folder named after the world and copy all the provided files into that folder.

The folder should have following structure
```
worlds
|_ <world_name>
    |_ Heightmap.csv (Heightmap in matrix notation)
    |_ Landmarks.csv
    |_ Waypoints.csv
    |_ start.yaml (the spawning position of the rover [start_x, start_y, start_z])
```
call script `rosrun rover_sim build_world.py /path/to/world`


# random
TODO
