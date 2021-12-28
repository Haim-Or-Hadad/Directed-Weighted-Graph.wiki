## Performance on large graphs:
   Graph        | load_from_json | save | s-Path |TSP | center
-----------------|-----------|------------------------|---------------|--------------------|--------------
1000Nodes        | 0.0263 sec      |0.123 sec  | (55,721)   0.00999 sec|list=(7,27,734,888,576) 4.2500 sec | 8.908 sec 
10000Nodes       | 0.282 sec |1.4037 sec |        (55,5000) 0.135 sec | list=(7,1000,3301,7555,9999) 57.95708 sec | 1347.7275 sec
100000Nodes       | 5.829 sec |26.626 sec|      (55,5000) 5.5979 sec | list=(76,1060,33601,75565,99998) 379.0762 sec | timeout<br/>

## Java python performance comparison
comparison of load,save and shortest path between java and python on 1000 Nodes: <br/>
<img src="https://user-images.githubusercontent.com/93033782/147558606-55559f97-0857-44c3-9a35-347567500b0d.png" width="500"> <br/>
 comparison of TSP and center between java and python on 1000Nodes:   <br/>
<img src="https://user-images.githubusercontent.com/93033782/147559106-66ea5549-b57a-466d-95c6-571c87a08374.png" width="500"> <br/>
comparison of load,save and shortest path between java and python on 10000 Nodes: <br/>
<img src="https://user-images.githubusercontent.com/93033782/147559569-92ad8fc7-5aa5-41ec-b5e4-1f784d3ead65.png" width="500"> <br/>
 comparison of TSP and center between java and python on 10000 Nodes:   <br/>
<img src="https://user-images.githubusercontent.com/93033782/147559811-7eff10b4-a4a3-418d-b2ad-d3ca08d457bc.png" width="500"> <br/>