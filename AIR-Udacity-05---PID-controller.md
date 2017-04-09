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
* What if smooth curve propels you to hit obstacle..you can use dynamic programming where stochastics are involved and helps you to stay away from obstacle
* PID control---> 
* putting steering wheel in reference to cross track error..P controller Proportional controller..why it overshoots? and called marginally stable
* Implement a P controller...
* Implement a PD controller..not just parallel to cross track error but also rate of change of cross track error...
* PD..proportional to param 1 and differential proportional to param 2
* Systematic bias..:::::  Understand it and its effect on P controller and PD controller..because initial wheel direction matters compared to steering angle
* There comes PID....PID..proportional Integral differential..how to decide the weight of parameters..with integrator there is chance to overshoot and with differentiatot there is no chance to overroot is that right..justify?
* How can we find good control gains??? TWIDDLE algorithm..Coordinate Ascent
* Implement a twiddle that minimizes corss track error
* Twiddle algorithm
* why not remember direction of change also in twiddle algorithm...?
* Twiddle algorithm can be used for any parameter optimization..given you were able to figure out average error function...?
* Integrator controller is required only when there is constant systembias..It is not required if there is no constant bias.....?
* Smoothing and controller algorithms
* Smoothing..discrete path to smooth path
* Controller..how to steer this smooth path
* You have a robot and map..Apply a planner,smoother and controller in step wise manner
* what happens if each of parameters are zero in PID controller...
* Size of oscillation keep on oncreasing when Differentiator parameter term is zero
* If proportional parameter is zero why it goes away from target initially...?
* smoothing stochastic in combination..when obstacles come into picture..
* Constrained smoothing..what if I fix non corner points for smoothness
* a_c - 2b won't fix this issue...?in constrained points
* cyclic path smoothing..last point connects to first point smoothly
* In Assignment why cyclic path smoothing is always moving inwards if corner points are not fixed?
* Understand or review the math behind smooth circular policy with corners constrained.. 2 *(i+1 and i-1) - (i+2 and i-2) - i

* In gradient descent while forming error function should it be xi - yi square or yi - xi square.as we are differentiating with yi the sign matters? Or is it that irrespective of sign in long term error converges to minimum function..?

* What is the twiddle method?
* Parameter search and parameter optimization....?
* Local minima and twiddle are related..Ridges/grid search/particle filters and randomized search
* What if new path runs into obstacles in smoothing techniques..actual smoothing techniques are advanced..
* What happens if error is equalto y is equal to 2 in someway in between
* Lateral acceleration during curvature depending on the speed..How to put limit on lateral acceleration
* Selection of speed..we talked only about steering control mechanisms..In general every car in front of you put limit son speed..all these constrains were not considered
* co related parameters..dynamically
* MANY WAYS TO IMPROVE OVER TWIDDLE.....how to handle time lag management..predictive controller
* the better your model the more accurate your control
* Body configuration based on how much weight you are lifting
* 