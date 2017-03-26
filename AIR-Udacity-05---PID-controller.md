* A star continuous computation in static world
* A start cannot deal with prediction outcomes, for the sake of information gathering it wont perform any actions
* Dynamic programming state space is large
* Google maps pre caching sub plans..principal sub plans
* Plan only in the range of visible range of vehicle..not complete point from A to B
* Global picture and local picture panning cost functions
* Multi Goal planning in A star
* A start heuristic function..2D level heuristic..Orientation remove as constraint assume robot can move in any direction..Planning in 2d takes no time..second calculation method for heuristic without obstacles from A to B
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
<br/><br/>
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++


* snoothing algorithm
* (X i - Y i ) square minimum + (Y i - Y i+1) square minimum
* If you minimize only first one you will get original path and if you minimize only second one you will get no path
* Two criteria are in conflict with each other
* Introduce a weight factor between two terms and play between degree of smoothness required and the amount of original path to be retained
* Path smoothing assignment

* why it is straight line..if initial and end points may not be altered and data_weight parameter is set to zer
* 