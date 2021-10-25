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