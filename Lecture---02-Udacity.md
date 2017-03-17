# 2A-L1 ..Images as functions

* Addition of two images..take care of saturate cast uint8..(a/2+b/2 vs (a+b)/2)

* half the intensity..clearly dark

* What happens if I multiply greater than 1 number

*  function result = function_name(args) defining function in matlab

* blending 2 images

* treat images as finctions

* Noise in Image => Salt and Pepper noise, impulse noise  , Guassian noise

* in difference how correct and tricky it is to do (a-b) + (b-a)

* randn([2 3]) and v * randn([]) + mean_required

* [n, x]hist(noise,[-3,-2,-1,0,1,2,3])

* plot([x;n])

* linspace(-3,3,100)

* rand,randn,randi

* hist in matlab returns count and corresponding center of bins...[n x] = hist(vector/matrix,linspace())

* min as black and max as white and 0 as grey

* SIGMA value controlling..spread vector ..salt and pepper

* imshow(im,[])

* imshow(im,[min max])

* normalize only to display it not to compute something on image

* the magnitude of noise compared to the range of the image

# L2 - Image filtering

* Filtering the noise

* Moving average..how it acts as filter

* Asumptions about moving average on picture and Noise...Real value of pixel is similar to values nearby..The noise added to each pixel is done independently where average may tend to zero...

* Weighted moving average works better..The more near by you are the more contribution you have

* odd sized set of weights for weighted moving average..odd and symmetric

* correlation filtering -- and equation

* cross- corelation..Non-uniform....Kernel matrix different from ML one

* What makes a good kernel?

* Guassian filter...4,2,1..circularly symmetric guassian function

* 1/(2*pi*sigma_square) E(-(X_square + Y_square)/(sigma_square))

* Is filter operation a by b same as b by a

* sigma in noise and sigma in filter as parameter.higher sigma in noise higher disturbance..higher sigma in filtereing more smoothing

# L3 - Linearity and Convolution

* Linear operator f(x+y) = f(x) + f(y) and f(aX) = a f(x)..a is constant

* Impulse function...small little signal whose are under it is 1...0 width and infinite height at limit

* Black box..if I put in impulse to black bos we get impulse response..

* If I know impulse response is known...any sequence of pulse is added as shifted and scaled impulses..add those responses

* flipping up and down and left and right with 2d image impulse function and any filter

* linearlly seperable filters??

* cross-corelation vs convolution

* G[i,j] = over u,v varies from -k to k sum H[u,v].F[i-u,i-v]..cross corelation i+u,i+v..Cross corelation vs convolution

* Cross corelation vs convolution only matters when we have assymetric filter

* properties of convolution...Shift Invariant

* Convolution linear operation and shift invariant..

* Commutative, Associative, Identity

* Differentiation derivative of (f conv g) = (derivative f) conv g..bcos derivative is linear operator?? it just involves subtraction and multiplication

* shift invariance..operator behaves everyware same way..up and down I have same pixels results hsould be same

* Computational complexity => N square W square..which is biggish..

* Linearly seperable kernel..comes down to 2W Nsquare

* Division is linear operator

* Perspective projection...there it is not a linear operator..??

* Boundary issues:full,inside,safe solving methods..

* Clip filter,wrap around,copy edge,reflect across edge 0,'circular','replicate','symetric' in matlab imfilter(image,filter,this_method)

* the reflection method avoids introducing possibly hard boundary??hard to see the edge..

* sharpening filter..2 times impulse minus uniformed guassian..why?..Accentuates differences with local average

* UnSharp Mask Story...

* Understranding negative filmss..

* gauissan circular filter works for guassian noise

* for non-gaussian salt and pepper noise..what do you use?...

* What is median filter?..why it si non linear filter?

* what is a linear filter and non linear filter?

* Median filter is edge preserving..

* imnoise,medfilt2,imnoise(img,'salt & pepper',0.02)

# L4 - Filters - representation as images

* Normalized Correlation -  Standard deviation to 1 for filter, also scale the image patch SD to 1
* 1D correlation => highest value when filter matches during correlation
* intuitive explanation => negative*negative, positive*positive always positive this makes it maximum
* imshowpair(1,2,'montage')
* normxcorr2()
* figure surf(c) shading flat
* normxcorr2(template, source)
* template matching is normalization correlation
* check ind2sub function in matlab
* find(c == M(:))
* Template matching not suitable for house detection,crack detection face detection
* Template matching can be meaningful if scale orientation and general appearance is right
* Non identical template matching..two different cars
* Template matching as filtering approach

# 2A-L5 Edge detection:Gradients

* Edges seem to be important..They convey lot of information
* Origin of edges: Suface normal discontinuty,depth discontinuty,illumination discontinuty,surface text illumination 
discontinuty..reflected color difference
* Steep changes somewhere in the image
* Neighbourhood size,how to detect change
* An edge is the place of rapid change on the image intensity function
* Apply appropirate filter..WHAT IS THAT FILTER?
* Differential operators, and threshold it
* Gradient function in multivariate class
* do f/do x,do f/do y ...
* The gradient points in the direction of most rapid increase in intensity..
* the gradient direction tan inverse y by x
* discrete gradients: Finite differences..digital computation
* dicrete gradients along X and Y -1 1 couln vector or row vector..there is no middle pixel
* -1/2 0 +1/2 where middle pixel is available
* Sobel operator: -1 0 1;-2 0 2;-1 0 1;;;;;along x 1 0 -1;2 0 -2;1 0 -1;along y..scale factor by 8..here y is going up
* original image-> gradient image-> thresholded gradient magnitude..
* Sobel,prewitt,Roberts fspecial('sobel')
* imfilter by default do correlation
* why assuming [1 0] makes better
* in the presence of noise it is difficult to find edge image
* How to handle noise..filter..smoothing kernel
* smooth then find edge
* derivative therom of convolution..apply derivative on blurred filter and convolve with f..derivative gives edge finding operation..as derivative of kernel can be very less computational
* what if we apply second derivative of Gaussian..if second order derivative is zero..

# L6 - Derivative in 2D

* derivative of 2D guassian and covolve it with image..to detect edges..Why it is encouraged to use it in this way.
* Apart from computational benefit from above one we also have smoothed derivative operator is computed once and you have it to use repeatedly.
* with small sigma we will get detailed edges..small sigma finer features will be detected
* smoothed derivative -> thresholding -> thinning ->Connecting unconnected parts...Edge extractor
* Canny Edge Operator
* Linking and thresholding -> Hysterisis
* High threshold to extract edges and low threshold to connect??
* Canny Edge Operator...
Step1 : Filter image with derivative of Gaussian
Step2 : Find magnitude and Orientation of Gradient
Step3 : Non-maximum Supression => Thin multi pixel wide ridges down to single pixel width..
Step4 : Linking and thresholding..Define two thresholds:low and high..Use the high threshold to start edge curves and the low threshold to continue them..???What do we mean by this..?