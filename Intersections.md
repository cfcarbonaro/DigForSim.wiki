## Intersections
In particular for radio cells, there is sometimes the possibility to track a mobile phone's location more precisely by calculating the intersection of two (or more) radio cells detecting the phone at the same time. The next picture shows in different shades of green the sending areas of radio cells and their overlap. 

[[ https://github.com/cfcarbonaro/DigForSim/blob/main/Ressources/Pictures/intersects.png \| width=500px ]]

The points in an intersection can be calculated with the script [pointsInCircle.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Blender/Scripts/pointsInCircle.py). When returning a set of points that are inside the intersection, they can be used as possible locations for an agent. This can also be useful for reverse simulation.

4.3.2022 Now we're using the library `Shapely` for the spatial geometry parts.
```
from shapely import geometry as g

radioCell_1 = g.Point(pos_1).buffer(radius_1)
radioCell_2 = g.Point(pos_2).buffer(radius_2)
        
overlap_bool = radioCell_1.intersects(radioCell_2)

overlap_geom = radioCell_1.intersection(radioCell_2)
```
It can be found on line 309 in the file [Operators.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Addon/Operators.py). (Part of the Addon).
