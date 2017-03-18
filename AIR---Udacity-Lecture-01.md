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
* 