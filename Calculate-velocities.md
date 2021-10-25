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

For this "translation" we first need the script [readFacts.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Blender/Scripts/readFacts.py) as startup script and then the script [getPath.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Blender/Scripts/getPath.py), which gets the single vertices of a path on the Navigation mesh and also calculates velocities necessary to go on these paths during fixed times.