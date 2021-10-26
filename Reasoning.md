## Simple Ideas
### Movement of Guterres
If we continue with the exemplary tracked [facts of Lucas Guterres](https://github.com/cfcarbonaro/DigForSim/blob/main/Examples/Output/Lucas_Guterres.lp) we can build a first theory. E.g. in the first time steps there's always the same location - for the moment one time step means one second. At least when regarding this time resolution we can deduce that Lucas isn't moving.
Not moving might be called _staying_.
```
{ staying( T, T'-T, loc(X,Y), P ) ; unknown_path( T, T'-T, P) } = 1 
	:- at( P, loc(X,Y), T ), at( P, loc(X,Y), T'), T<T' .
```
The alternative in the choice rule is _unknown\_path_. The idea is, that if a time interval is greater without knowledge of the agent's or artifact's location, we have to deal with the possibility that the agent was not staying but moved away and returned to the starting point.
Two different answer sets will be computed. 
If we assume that the agent did not stay, we can assume movement.
```
moved( P, loc(X,Y), loc(X',Y'), T, T'-T ) 
	:- at( P, loc(X',Y'), T' ), at( P, loc(X,Y), T), T'>T, loc(X',Y')!=loc(X,Y), not staying( T, _, _, P).
```