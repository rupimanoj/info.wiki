* Left cost being dynamic when vehicle is present on left side lane..example of big truck
* why truck blocks..space might be insufficient
* Robot motion planning..given map of the world, startin glocation and goal location and given a cost function..goal is to find the minimum cost path
* FedEx and UPS try to avoid left turns..They prefer right turns
* Path planning problem as search problem
* A star algorithm....
* Heuristic cost..heuristic function
* IF ALL ZEROS IT IS ALL SEARCH PROBLEM
* In a world without obstaclesss. can be heuristic function..in reality it is underestimate..it does not have to be accurate
* h(x,y) <= distance to goal from (x,y)
* Heuristics based on pre notion of the map and caching the result
* A start in DRAPA challenge and parking slot...path planning
* Dynamic programming:
* Dynamic programming for best path from everywhere
* People behind you honk horns..reality is stochastic...world is stochastic..stupid truck did not let you in
* Dynamic programming gives you plan for every position
* Each grid has label called policy..policy tells you what action to take
* Value function for each grid
* take optimal neighbour + cost
* min(x,y) among neighbours + 1
* is flood fill algorithm is same as dynamic programming
* what is different from dynamic programming to normal stack based programming..In dynamic programming method we are looping a lot is that required??
* check if there is any need to update already updated value in flood fill algorithm than you will understand the problem better
* three dimensional programming for motion planning
* Check research papers on motion planning