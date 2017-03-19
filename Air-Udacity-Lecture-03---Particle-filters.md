* Particle filters Easiest to program and most flexible one
* Histogram filters Discrete space and Kalman filters continuous space
* Histogram filters being multimodal and Kalman filter being unimodal(Single Gaussian)
* Exponential - Histogram how quadratic in kalman filters being need only covariance matrix and mean vector..for high dimensions kalman filter is efficient one..is it from computation wise or memory wise??
* kalman filters are exact only for linear systems..so there are approximate for correct posterior distribution
* state space is continuous, multimodal distributions , efficiency wise????, aposterior is approximate one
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