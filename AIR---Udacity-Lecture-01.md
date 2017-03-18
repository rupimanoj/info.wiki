* Toy example of updating the belief networks whenever an observation is made
* The ability to localize on its own
* When it sees second door something magic happens..It is similar to state diagram
* using hit, 1-hit with binary flag instead of if conditions ..How computational wise it is different and which of it is better.
* The absolute key function of localization..Measurement update and I found something..then update probability distribution accordingly..
* Converting prior to probability distribution
* Next handling the sequence of observations..multiple measurements over series of time
* Robot motion how can we update the posterior probability..moving the probability of distribution to right in perfect motion case
* p[-U:] + p[: -U]
* (-7 % 5)??
* p[(i-U)%len(p)]..right shift
* Inaccurate robot motion:::0.1 0.8 0.1..robot not very accurate to destination
* U=2..p(Xi plus 2/Xi) = 0.8 p(Xi plus 1/Xi) = 0.1, p(Xi minus 1 / Xi) = 0.1
* Notice that motion has added some uncertainty to the robot's position. How shall we fix this problem??
* And till now have we considered noise in sensor measurement..?..Yes we did other wise pHit PMiss might have been 0 and 1..Take time to think over this..?
* 0 0.5 0 0.5 0=> resulting in 0.4 0.05 0.05 0.4 0.1
* You can't get any more uncertain than the uniform distribution
* overshoot motion undershoot motion and exact motion
* convolution case in above scenario
* Theorem of total probability and convolution
* > def move(p, U):
>     q = []
>     for i in range(len(p)):
>          ##A sense of convolution can be found in code
>         exactFactor     =       p[(i -U) % len(p)] * pExact 
>         underShootFactor =      p[(i + 1 - U) % len(p)] * pUndershoot 
>         overShootFactor =       p [(i - 1 - U) % len(p)] * pOvershoot
>         q.append(exactFactor + underShootFactor + overShootFactor)
>     return q
* Limit distribution in uncertain motion...As the robot continues to get more and more uncertain about where it is , eventually it will reach the state of maximal uncertainity: The uniform distribution..Thats why oddometry data alone is not enough
* Every time we move we loose information with motion uncertainity
* limit p(x3) p(x2)  p(x4)  of p(x4) in limit condition..rewrite and check it
* For measurment sensors remove I should know the world..very important point to understand
* in case study for 1000 motions itself uniform distribution occured..0.1 0.8 0.1
* What about sense and move..till now we made sense and move as independent operations
* Sense and move cycle.........
* move looses information..sense gains information
* Measure of information..Entropy..measure of information distribution has
* we are loosing and gaining information movement and sensing respectively
* Where chicken and egg problem coming here..is it really coming..think a bit about these..understand pHit and PmISS carefully
* [senseAndMove.py](https://github.com/rupimanoj/info/blob/master/senseAndMove.py)
* Localizing the Google's self driving car--Core of it
* Belief function..each cell is probability
* Sense = product followed by normalization
* Motion as convolution operation..Belief Sense Motion
* Baye's rule and measurments
* X =grid cell Z = Measurment
* P(Xi/Z) = p(Z/xi)p(Xi)/p(Z)..first one is measurement probability..denominatior is normalization function
* Co relate above equations each component
* Cancer example Bayes rule
* Total probability -- In motion example..with time as parameter t and t-1 on paper ..sum with prior probabilities and given overshoot and undershoot conditions
* p(a) = sum of p(a/b)p(b)..how it is called as convolution
* fair and load coin example and problem statement
* Observation jump to bayes rule
* normalized and non normalized probability component in baye's rule
* Localization, Markov localization, probability, Bayes rule and total probability
* All above combined how can be turned into filters
* Probabilistic methods as filters...
* Histogram filters..Exponential dependency on memory..think about it
* p(y/x)p(y/notx) are same will p(y) depends on other variable p(z)????
* roll,pitch and yaw??
* In sense step we are normalizing but in move update step we are not normalizing..why??
* Monte Carlo robotic localization..Histogram filter
* localization assumes map is already available
* how to handle the snow case??
* Understand and jump into research community
* Localization on hand held phone
* 
