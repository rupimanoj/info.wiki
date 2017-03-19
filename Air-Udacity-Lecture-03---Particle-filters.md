* Particle filters Easiest to program and most flexible one
* Histogram filters Discrete space and Kalman filters continuous space
* Histogram filters being multimodal and Kalman filter being unimodal(Single Gaussian)
* Exponential - Histogram how quadratic in kalman filters being need only covariance matrix and mean vector..for high dimensions kalman filter is efficient one..is it from computation wise or memory wise??
* kalman filters are exact only for linear systems..so there are approximate for correct posterior distribution
* state space is continuous, multimodal distributions , efficiency wise..read online once about it????, aposterior is approximate one just like two other earlier methods
* key advantage has been they are easy to implement
* check intutitve understanding of particle filter
* [link] (https://www.youtube.com/watch?v=aUkBa1zMKv4)
* particle filter explaination..
* particle filter can be used in below scenario
> * There is something we want to know
> * We can measure something, related to what we want to know
> * we know something about the relationship between the measurement and what we want to know
> * The particle filter is a technique to systematically handle such situations.
* Flight example where we know the height from the ground and the map is there which can give relationship between height and distance.
* when height is constant over sea how particles getting diverged.
* Steps involved in brief way
> * Update the particle weights based on the measurements
> * Re sample with respect to the weights
> * Propagate the particles in time using a model
* Check Fredrik Gustafsson ..Particle Filter Theory and Practice with Positioning Applications
* It is about survival of particles..survival of fittest..particles move along with vehicle
* random.uniform() vs random.random()
* mismatch of actual measurement and predicted measurement from particle filter.....think..WEIGHT parameter can be derieved
* Resampling..setting importance weights and picking with that probabilities 
* Why re-sampling step in particle filter..?
* Re-check re-sampling wheel..
* https://github.com/mjl/particle_filter_demo ..check this link
* with increase in steps orientation standard deviation of particle filter also decreases
* 
> def eval(r, p):
>     sum = 0.0;
>     for i in range(len(p)): # calculate mean error
>         dx = (p[i].x - r.x + (world_size/2.0)) % world_size - (world_size/2.0)
>         dy = (p[i].y - r.y + (world_size/2.0)) % world_size - (world_size/2.0)
>         err = sqrt(dx * dx + dy * dy)
>         sum += err
>     return sum / float(len(p))
* sometime with iteration particle filter evaluation function may diverge
* In particle filters analogy to measuremenmt update where Bayes rule is applied and motion update where total probability is applied.
* Robot vehicle model, sensors relating it to map available,additional sensors such as GPS
* Planning A* Search algorithm..How to navigate
* Do a simulation based on no of particels..Vary particles form 1 to n..What are your insights?
* Will no of particles matter..if yes what is the safe limit
* What is the computational impact from no of particles
* Bicycle model..steering angle alpha..body length L..d distance travelled
* beta = (d/L)tan(alpha)
* radius of curvature R= d/beta
* CX = X - sin(theta).R ..theta vehicle orientation
* CY = Y + cos(theta).R
* Xnew = CX + sin(theta + Beta).R
* Ynew = CY - cos(theta + Beta).R
* theta-New = (theta+beta) mod 2*pi
* for small beta < 0.001 we can approximate to following
* Xnew = X + d.cos(theta)
*Ynew = Y + d.sin(theta)
* ThetaNew = (theta + Beta) mod 2*pi
* atan2(Deltay,deltax)
* Sense noise where bearing noise need to be optional parameter..why forward path and computing probability distributions of particle..
* switching filters.....
* Rao black wellised filter
* 