# Some more prerequisites

After installing UPBGE-3.0 we will have to get some more Python packages that are not shipped with Blender by default.
```
cd /path/to/upbge-3.xxx/3.0/python/bin
./python3.9 -m ensure pip

./python3.9 -m pip install shapely
./python3.9 -m pip install OSMPythonTools
./python3.9 -m pip install pyproj

```
* Link https://wiki.openstreetmap.org/wiki/OSMPythonTools