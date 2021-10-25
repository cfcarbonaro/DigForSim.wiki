Welcome to the DigForSim wiki!

# Requirements
There are some requirements. 
## UPBGE 
You need UPBGE, which is fork of Blender that still contains the game engine.

## BlenderGIS
You can find [BlenderGIS](https://github.com/domlysz/BlenderGIS) on Github.

# Domains
## Domestic
Put pic here.

# Modules
Here I give a collection of some modules that can be used in different scenarios of the DigForSim framework.
## Setup of scenes
There are many ways to set up a scene. One easy way is to read a configuration file that is already given as Python dictionary. ( This makes sense as long we use Blender / UPBGE as game engine. If we want to use e.g. Unity3d we would have to use another data structure. ) 
An example for a Python dictionary is:
```
{ 'surname':'Thomas', 'name':'Meyer', 'age':28, 'mobilePhone':78, 'bankcard':'300112' }
{ 'surname':'Anna', 'name':'Xing', 'age':42, 'mobilePhone':2 }
{ 'surname':'Lucas', 'name':'Guterres', 'age':56, 'mobilePhone':31 }
```
Reading these dictionaries with the script [readDicts.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Blender/Scripts/readDicts.py) yields a scene like:

[[ https://github.com/cfcarbonaro/DigForSim/blob/main/Ressources/Pictures/create_agents.png \| width=500px ]]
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

## Intersections
In particular for radio cells, there is sometimes the possibility to track a mobile phone's location more precisely by calculating the intersection of two (or more) radio cells detecting the phone at the same time. The next picture shows in different shades of green the sending areas of radio cells and their overlap. 

[[ https://github.com/cfcarbonaro/DigForSim/blob/main/Ressources/Pictures/intersects.png \| width=500px ]]

The points in an intersection can be calculated with the script [pointsInCircle.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Blender/Scripts/pointsInCircle.py). When returning a set of points that are inside the intersection, they can be used as possible locations for an agent. This can also be useful for reverse simulation.



