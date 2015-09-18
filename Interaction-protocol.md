###
__Data structure__  
In each group: artists, locations, organizations, etc. nodes have three forms:  

1. __Form 1:__ A node: e.g. individual artist. `Abbas Kiarostami`
2. __Form 2:__ Subset of nodes: e.g. a selection: locations connected to Abbas Kiarostami. `Berlin, Tehran, New York`
3. __Form 3:__ All nodes: e.g. all artists. 


__Rules: __between two groups: e.g. artists - locations:  

- __one node to one node:__ e.g. `Abbas Koarostami` - `Tehran`   
- __one node to a subset of nodes:__ e.g. `Abbas Koarostami` - `Berlin, Tehran, New York`   

<br>
__Transition protocol__    

![alt text](img1.png "transition_protocol")
<br>   
translates to:      
```   
Form 1 –> Form 2 -> Form 3     
Form 3 -> Form 3 -> Form   
```

