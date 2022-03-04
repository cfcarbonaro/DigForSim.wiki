### Dimensions
The BlenderGIS addon adjusts the Blender scene to the right dimensions. In the scene options I choose the metric system. Therefore, one _Blender units_ equals one meter and the geographic data are congruent with this unit system. 
Having this realistic makes it easier to use as velocity measure SI-units, i.e. m/s. (As long time scale of the simulation is set to 1. )

### Time
We want to represent time as integers, because _clingo_ needs to. Moreover, an integer representation is easier to read. There is one script I call [universalTime.py](https://github.com/cfcarbonaro/DigForSim/blob/main/Blender/Scripts/universalTime.py) that gets the game engine time and cuts it down using the `floor()` function of the `math` module. 
```
time_scale = 1 # x-fache Geschwindigkeit    
bge.logic.setTimeScale(time_scale)
t = bge.logic.getClockTime()

own["intTime_old"] = own["intTime"] 
own["intTime"] = m.floor(t)         
diff = own["intTime_old"] - own["intTime"] 
own['diff'] = diff
  
if diff != 0:
    print(own["intTime"] ) 
```
In line 11 the script prints the integer time to the console. I use the auxiliary property `diff' to make sure that the floored time value is only printed once instead of multiple times the same integer. That way the console prints every integer time step, which makes it convenient to monitor what's going on in the running simulation.


### Python Datetime
4.3.2022
Blender does not support arbitrary keys and elements in custom property dictionaries. Therefore, we need to convert datetime-objects (from Python datetime module) first to string type, then reconvert it, if necessary.
We choose the date-format as `%Y-%m-%d %H` so that also the string can be compared (and sorted) with the `<` operator.


```
import datetime
t = datetime.datetime(2022, 1, 4, 4, 10, 12)  # default format "%Y-%m-%d %H:%M:%S"
t_str = t.strftime("%Y-%d-%m %H:%M:%S")
t_new = datetime.datetime.strptime(t_str, "%Y-%d-%m %H:%M:%S")
```
For time intervals we suggest `datetime.timedelta`. 