* How fast other cars are moving apart from localizing itself in map
* The technique is called tracking
* Monte carlo localization..discontinuous state..multi modal distribution
* Kalman filter..continuous state..Uni modal distribution
* particle filter..continuous and multi modal
* Estimate future location..based on control inputs..??
* Histogram representation in class 1
* Kalman filter uses gaussian distribution
* Mean and variance as parameters
* estimate mean and variance gives distribution
* multiplication of two normal distributions and there formula..is it multiplication
* less variance distribution has more effect..obvious
* Since the Gaussian have the same width which means same certainity than their product will be a Gaussian with mean that is right in the middle..adding gaussian distributions of same variance...
* Variances decrease by half in the above case
* Multiple measurments always gives us more certain and therefore taller and narrower belief
* What is uni modal distributions?>??
* Gaussian distribution centered around mean
* measurment and motion updates..basic principle applies
* Performing a measurement meat updating our belief by a multiplicative factor and while moving involved performing a convolution
* BAYES RULE AND TOTAL PROBABILITY
* Measurement meany updating our belief and renormalizing our distribution. Motion meant keeping track of where all of our probability "went" when we moved..which meant using the law of total probability.
* motion update is called prediction update in kalman filter
* The new belief being somewhere between apriori probability and new measurement
* The new belief will be more certain than either the previous belief ot the measurement..the takeway..more measurements means greater certainity
* We gain information using two gaussian together
* when variance of independent distributions is same, after producting..the new mean is between the previous two means and the new variance is LESS than the either of the previous variances and it is exactly half..remember it is applicable only on Gaussian distributions
* progrmming measurement update and motion prediction
* Kalman filter code as recursive code
* [mu,sig] = update(mu,sig,measurement(i),measure_sig)
* [mu,sig] = predict(mu,sig,motion[i],motion_sig)
* what if we are very certain about initial position and less uncertain about initial position
* False belief in initial state..what happens..how it affects final result
* Two dimensions and kalmna filter in it
* kalman filter able to predict velocity by observing position..why this insight is very important..?
* High Dimensional Gaussian -- Multivariate Gaussians
* mean vector along each dimension and covariance matrix of DXD..forget the formula
* Contour lines of multivariate gaussian
* large uncertainity in one dimension and small in other dimension example..
* correlation between position and velocity in kalman
* Understand countour lines and corelation depiction
* highly uncertain velocity and given initial position..
* two narrow countour curves and depecting the correlation
* position is observable..but velocity can be depicted and infer
* x new = x old + Velocity..propagate constraints..
* KALMAN FILTER..sTATES..ARE SEPERATED into observable and hidden
* observable and hidden interact..subsequent observations should give information about hidden variables
* x new = [1 1;1 0][X;V]..F matrix
* Z = [1 0][X;V]..H matrix
* Kalman filters used for tracking other vehicles
* how hidden variables are calculated..that is very important...?
* correspondence problem - in velocity estimation multiple cars..should know which one each car is
* Estimating the velocity..tremendous feat..check on it
* Final state estimation algorithm -> Particle filers
* why we are multiplying and what we are multiplying in kalman filters measurement update..Because it is baye's rule? p(x/z) = p(z/x) multiplied by priori probability p(x)
* in the limit gaussian goes to zero
* Heavy tail Gaussian..not possible with 2 parameters and area diverges with infinity as limits
* Intutively why it is called as prediction step...because we are predicting next step with predicted hidden state parameter velocity
* velocity is assumed constant..what is impact of it???
* projection 4 dimension to 2 dimesnion...as velocity is not measured
* final co variance matrix is not determined by measurements....whyyyyyyyyyyyyyy?
* next state function, measurement function as projection function, measurement uncertainity function,initial uncertainity function
* linear combination and matricess..they keep coming back..
* the goal of the H matrix to get the measurment state variables from all the state variables
* U matrix apart from Velocity factor...U can give you choice such as acceleration
* off -diagonal elements are about corelation
* conditional independence...??noise measurement metrix
* LIDAR AND RADAR why??sensor fusion
* stanley and juno comparisions
* steering came long way..with control techniques..PID in google automic cars
* 