##How to create a NavMesh
Creating a working Navigation Mesh is hard work. You need experience, patience and luck.
Lets start:
###Import OSM-file to Blender
\begin{enumerate}
*  Open new scene. delete default cube (and default plane).
* Snap cursor to center.
* Import buildings from OSM-file. Without extrusion!\\ \vspace{0.05cm}\\
\includegraphics[width=6cm]{../Pictures/osm_import.png} \\ 
*  Sometimes buildings are extruded (despite the fact, that "extrusion by levels" is unchecked too). I deleted those buildings.
* Extrude now, from zero to five in z-direction (5m).
* _Edit-mode_. Select all. Mesh-> clean up-> remove doubles
* _Edit-mode_. Select all. Mesh-> clean up-> delete loose
* _Add Plane_, _scale_ it. 
* Grab (g) + z 0.5m negative direction (-0.5).
* Extrude upper surface to +0.1795 (or simply +0.2). (Slightly overlapping the :buildings objects.)
* (Maybe useful) Apply scale to plane! If not, vertices will have other measure than :building-vertices. 
* Select :buildings first and -> operators -> boolean -> Union with plane
* (optional) maybe also possible the other way around: first select plane, then buildings 
* Move rest to other layer...

###Clear Topology
Now the next part, which is very individual. 

* _Edit-mode_. Select all. Mesh-> clean up-> remove doubles (again)
* _Edit-mode_. Select all. Mesh-> clean up-> delete loose (again)
* Search for anomalities in topology of the new mesh. (e.g. I found single edges in some scenes.
Or here in `vicoli.osm` is left of the cursor a redundant edge:

\includegraphics[width=10cm]{../Pictures/edge_error.png} 

Therefore, check the whole surface of the new mesh. Delete the redundant edges.
* When sure, that everything is clean, select new mesh -> scene tab -> create Navmesh
* There are many parameters, don't know them well. -> _radius_ to 0.20 (makes agents go through narrow streets too). 
 
\includegraphics[width=10cm]{../Pictures/screenshot_navmesh.png} 

* Recalculate Indices (button on pyhsics tab)
 
\includegraphics[width=10cm]{../Pictures/screenshot_navmesh_2.png}

* The Navmesh should now look something like this (with edge-selection in Edit-mode):

\includegraphics[width=10cm]{../Pictures/screenshot_navmesh_3.png} 
