## External calculation with Python
For reconstructing the velocity of a person it would be handy to have the euclidian distance. Therefore, I use an external Python function which returns the distance to an atom _dist\_eukl()_

```
#script (python)

import clingo
import math

N = clingo.Number
def dist(x, y):
    xn = x.number
    yn = y.number
    d = math.sqrt(xn**2 + yn**2)
    d_int = math.floor(d)
    return N(d_int)

#end.

%% Manhattan distance
dist_manh( |X-X'|, |Y-Y'|, loc(X,Y), loc(X',Y') )   
	:- moved( P, loc(X,Y), loc(X',Y'), _, _ ).
%% Euclidian distance	      
dist_eukl( @dist(Xm,Ym), loc(X,Y), loc(X',Y') )    
	:- dist_manh( Xm,Ym, loc(X,Y), loc(X',Y')).    
```

For calculating the velocity I used again a Python function ( probably works also directly in clingo ), by deviding the euclidian distance by the time interval.
```
speed( P, T, T'-T, D, @div(D,T'-T) ) 
	:-  moved( P, loc(X,Y), loc(X',Y'), T, T'-T ),
	 dist_eukl( D, loc(X,Y), loc(X',Y') ), time(T), time(T').
``` 
Comparing the results with the actual velocity inside the simulation shows high accordance.


