# 1. manual method  

# 2. calculated attribute  

# 3. lifecycle based workflow 
Add the following wtproprties:  
impact.release.states = comma separated list of release states ie. RELEASED,OBSOLETE  
impact.server = web address of the backend server ie. http://192.168.1.14:8000  
from a windchill shell, run the following commands:  
```
xconfmanager -s impact.release.states=RELEASED,OBSOLETE -t codebase/wt.properties -p
xconfmanager -s impact.server=http://192.168.1.14:8000 -t codebase/wt.properties -p
```

Import the following workflow  

Update the lifecycle template to use the new workflow whenever the state changes   

# 4. promotion based workflow  

# 5. Change Noticed based workflow  

# 6. listener