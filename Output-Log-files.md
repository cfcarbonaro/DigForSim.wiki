## Output Log-files
### A priori facts
The first output files are going to be produced already before the simulation starts. In fact, it's more a question of how to look on it, because the only difference to a configuration file would be the syntax used. But here I assume, that the output file will be something that _clingo_ understands. 
For example, while setting up the scene we can write all facts that are a priori known to a file like `initial_facts.lp`.

|A priori facts for clingo |
|------|
```
radioCell( "Radio Cell.002", loc(-612,-447), radius(1400) ).
radioCell( "Radio Cell.001", loc(395,-267), radius(300) ).
radioCell( "Radio Cell", loc(-219,244), radius(200) ).
```

In this case we receive the facts about three radio cells, including their name (as a string), location (in meters) and their sending radius. We can extend this knowledge base with persons and their possessions etc.

\subsection{Runtime facts}
Those are the facts that will be produced during the simulatio is running.
Maybe also here one could consider to use XML format as intermediate step for future projects. For now, I'm writing the information from the settings and the simulation directly to textfiles in \textit{clingo} syntax. 
\begin{lstlisting}[language = Python, breaklines=true, caption={Log-file thief}]
own = cont.owner
t = str(intTime)
x = str(m.floor(own.worldPosition.x))
y = str(m.floor(own.worldPosition.y))

with open(str(own.name)+"_log.lp", "a") as f:
    f.write( 'at( "'+str(own)+'", loc('+x+','+y+'), '+t+' )'+"\n" )  
    f.write( 'stole( ' + 'mphone( mobile_phone_2 '+')'+', '+'loc('+x+','+y+')'+', '+ t +')'+'.' +"\n" ) 
    
if diff != 0:
    with open(str(own.name)+"_log.lp", "a") as f:
        f.write( 'at( "'+str(own)+'", loc('+x+','+y+'), '+t+' ).'+"\n" )    
\end{lstlisting}
In line 10 we use again the `diff' property to print only one line per agent and time step. 

(By the way, here is a problem that is yet to be solved: in line 6 the script outputs the moment of the theft as the usual \texttt{at(P,L,T)} predicate/atom. Since the time is cut down to the integer value there can be two different values for the location at the same integer time point. I could ignore one of it - but maybe its useful to track the float time and receive a higher time resolution for later use\dots)

Another example: again facts regarding radio cells being created.
\begin{lstlisting}[language = Python, breaklines=true, caption={Log-file radio cell}]
for mph in own['mobilePhones']:
    if (own.worldPosition - mph.worldPosition).length < own['radius'] and not own in mph["radioCells"]:
        mph["radioCells"].append(own)
        with open("radioCells_log.lp", "a") as f:
            f.write( 'available( "'+own.name+'", "'+mph.name+'", '+str(intTime)+' ).')
        
    if (own.worldPosition - mph.worldPosition).length >= own['radius'] and own in mph["radioCells"]:
        mph["radioCells"].remove(own)
        with open("radioCells_log.lp", "a") as f:
            f.write( 'unavailable( "'+own.name+'", "'+mph.name+'", '+str(intTime)+' ).')
\end{lstlisting}
That script yields facts like
\begin{lstlisting}
available( "Radio Cell.002", "MobilePhone 31", 0 ).
available( "Radio Cell.001", "MobilePhone 78", 0 ).
available( "Radio Cell", "MobilePhone 31", 0 ).
available( "Radio Cell", "MobilePhone 78", 0 ).
unavailable( "Radio Cell", "MobilePhone 78", 18 ).
\end{lstlisting}
depending on how the \textit{mobile phones} are moving through the scene.\footnote{I emphasized mobile phone to make clear that this does not automatically mean that also the owner is moving. Also, it should be the SIM card, not the mobile phone, being precise.} 
Let's track a simple moving person, Lucas Guterres.

\begin{lstlisting}
at( "Lucas Guterres", loc(-98,154), 1 ).
at( "Lucas Guterres", loc(-98,154), 2 ).
at( "Lucas Guterres", loc(-98,154), 3 ).
at( "Lucas Guterres", loc(-98,154), 4 ).
at( "Lucas Guterres", loc(-98,154), 5 ).
at( "Lucas Guterres", loc(-82,140), 6 ).
at( "Lucas Guterres", loc(-66,126), 7 ).
at( "Lucas Guterres", loc(-50,112), 8 ).
at( "Lucas Guterres", loc(-34,98), 9 ).
at( "Lucas Guterres", loc(-18,84), 10 ).
\end{lstlisting}