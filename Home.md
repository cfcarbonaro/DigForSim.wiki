Welcome to the DigForSim wiki!

# Requirements
There are some requirements. 
## UPBGE 
You need UPBGE, which is fork of Blender that still contains the game engine.

## BlenderGIS
You can find [BlenderGIS](https://github.com/domlysz/BlenderGIS) on Github.

# Scales

# Modules
## Calculate velocities 
Starting from statements made by persons it might be useful to translate these utterances to actions inside the simulation. Starting with a simple file containing facts like
```
go("tom", foot, "station", "house", 4, 11). 
stay("tom", "house", 11, 20).
go("tom", bike, "house", "house_friend", 20, 30). 
stay("tom", "house_friend", 30, 50).
go("tom", bike, "house_friend", "house", 50, 60).
took("tom", "some thing", 45).
go("tom", bike, "house", "station", 60, 70).
```
we use the game engine to reconstruct the possible movements ( using the navigation mesh ).
| Reverse speed - Video |
|------------|
| [![IMAGE ALT TEXT](http://img.youtube.com/vi/iO-bw8Lyhlo/0.jpg)](http://www.youtube.com/watch?v=iO-bw8Lyhlo "Different velocities calculated according to configuration file.") | 

The translation employs the script [readFacts.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Blender/Scripts/readFacts.py)


