* **Time Required:** 15-30 minutes.

* **Prerequisites**  
	* [Extended Kalman Filter](https://github.com/RoboticsTeam4904/wiki/wiki/Extended-Kalman-Filters)
    	* Understanding of all prerequisites

### Why use the Filter?

After reading the Extended Kalman Filter explanation, you might think, why is this necessary? We already have a great way to use a Kalman Filter with non-linear functions. However, although Extended Kalman Fiters can linearly approximate our functions, they do not do it perfectly—there is certainly room for improvement, because it **does not** produce the optimal approximation for the current state. The Unscented Kalman Filter offers a more precise approximation, which builds and improves on the Extended Kalman Filter.

## Unscented Kalman Filter

The main idea of this filter is that instead of solely using the mean, like the Extended Kalman Filter, it takes an assortment of points from the original distribution, and uses all of them to predict the next distribution. You need to find the perfect number of points however, such that your approximation will be the most accurate _and_ the most efficient.

- [Unscented Kalman Filter](#unscented-kalman-filter)
	- [Sigma Points](#sigma-points)
		- [Our Variables](#our-variables)
		- [Choosing our Sigma Points](#choosing-our-sigma-points)
		- [Choosing Weights for our Sigma Points](#choosing-weights-for-our-sigma-points)
	- [Unscented Transform (Prediction Update Step)](#unscented-transform-prediction-update-step)
	- [Measurement Update Step](#measurement-update-step)
	- [Implementation Notes](#implementation-notes)
		- [Choosing <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cboldsymbol%7B%5Calpha%7D height=9>, <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cboldsymbol%7B%5Ckappa%7D height=11>, and <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cboldsymbol%7B%5Cbeta%7D height=16>](#choosing-img-srchttpslatexcodecogscomsvglatex5cdpi7b3007d205cboldsymbol7b5calpha7d-height9-img-srchttpslatexcodecogscomsvglatex5cdpi7b3007d205cboldsymbol7b5ckappa7d-height11-and-img-srchttpslatexcodecogscomsvglatex5cdpi7b3007d205cboldsymbol7b5cbeta7d-height16)

### Sigma Points
Sigma points are the points we use to build your future Gaussian distribution and state vector. While in an Extended Kalman Filter, you simply use the mean to predict the new distribution, in this case you use multiple points. Additionally, because we use more than one point, we no longer have to use a Jacobian Matrix (or derivatives). This means that our function that converts state vectors to sensor measurements **does not** need to be differentiable—it could even be a piecewise function!

#### Our Variables

In order to choose sigma points, there are a few variables that we need. Firstly, there is the mean of our current Gaussian, <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_k height=17>.  <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20P_k height=15> is another important variable, which is of course our covariance matrix. _n_ is the number of dimensions in our system, which is relevant to the number and location of our sigma points. 

There are 3 other important variables: <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Calpha height=9>, <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cbeta height=17>, and <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Ckappa height=10>. These variables are called the **scaling parameters**, and to find more information on how to choose them, go to [Implementation Notes](#implementation-notes). These variable, among other things, calculate the scaling factor, <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Clambda height=14>. <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Clambda height=14> is described by the equation:

<img src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Clambda%20%3D%20%5Calpha%5E2%28n%26plus%3B%5Ckappa%29-n" height=22>

#### Choosing our Sigma Points

In the Unscented Kalman filter, we choose _2n+1_ sigma points. We will hold the information for these sigma points in a matrix <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20X height=12> called the sigma points matrix. This matrix's dimensions are <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%282n&plus;1%29%5Ctext%7B%20x%20%7D%20n height=19>, so each sigma point is stored as a row vector. The sigma point matrix is calculated as:

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20X_k%5E%5Ctext%7B%5B0%5D%7D%20%3D%20%5Chat%7Bx%7D_k height=25>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20X%5E%5Ctext%7B%5Bi%5D%7D_k%20%3D%20%5Chat%7Bx%7D_k%20&plus;%20%5Cleft%28%5Csqrt%7B%28n&plus;%5Clambda%29P_k%7D%5Cright%29%5E%5Ctext%7B%5Bi%5D%7D%20i%3D1%2C%20...%2C%20n height=42>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20X%5E%5Ctext%7B%5Bi%5D%7D_k%20%3D%20%5Chat%7Bx%7D_k%20-%20%5Cleft%28%5Csqrt%7B%28n&plus;%5Clambda%29P_k%7D%5Cright%29%5E%5Ctext%7B%5Bi-n%5D%7D%20i%3Dn&plus;1%2C%20...%2C%202n height=42>

These equations define all _2n +1_ rows of the sigma points matrix. Notice that the first sigma point is simply the mean. From these equations, the most important element is the square root—notice that we simply multiply our covariance matrix by a constant, and then find a matrix _A_ such that _AA_ is <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%28n&plus;%5Clambda%29P_k height=19>. By putting the [i] and [i-n], we index into that row vector.

#### Choosing Weights for our Sigma Points
Now, we have to give each of our sigma points weights, which will later be very important for the update of our covariance and state vector. There are two weights for each sigma point, which are used to update the state vector and covariance matrix—they are stored in two vectors. These weights are denoted, respectively, <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20W_i%5E%5Ctext%7B%28m%29%7D height=22> and <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20W_i%5E%5Ctext%7B%28c%29%7D height=22>. The formulas for the weights are:

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20W_0%5E%5Ctext%7B%28m%29%7D%20%3D%20%5Cfrac%7B%5Clambda%7D%7Bn&plus;%5Clambda%7D height=39>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20W_0%5E%5Ctext%7B%28c%29%7D%20%3D%20%5Cfrac%7B%5Clambda%7D%7Bn&plus;%5Clambda%7D%20&plus;%20%281-%5Calpha%5E2&plus;%5Cbeta%29 height=39>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20W_i%5E%5Ctext%7B%28m%29%7D%20%3D%20%5Cfrac%7B1%7D%7B2%28n&plus;%5Clambda%29%7D%20%5Ctext%7B%20%7D%20i%3D1%2C...%2C2n height=41>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20W_i%5E%5Ctext%7B%28c%29%7D%20%3D%20%5Cfrac%7B1%7D%7B2%28n&plus;%5Clambda%29%7D%20%5Ctext%7B%20%7D%20i%3D1%2C...%2C2n height=42>

### Unscented Transform (Prediction Update Step)
Now, with our sigma points and weights for our current step, we can do our unscented transform, calculating the next state vector and covariance matrix. First, however, we need to take every sigma point in our sigma point matrix, and feed it into our non-linear function _f_:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%7BX%27_%7Bk%26plus%3B1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D%20%3D%20f%28X_k%5E%5Ctext%7B%5Bi%5D%7D%2C%20u_k%29 height=26>

This new matrix is only used to get to the next time step covariance and state vector. After the transition has finished, we'll recalculate the real _X<sub>k+1</sub>_ from the equations above. Here are our two equations for our update, using _X'<sub>k+1</sub>_:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%20%3D%20%5Csum_%7Bi%3D0%7D%5E%7B2n%7D%20W%5E%5Ctext%7B%28m%29%7D_i%7BX%27_%7Bk%26plus%3B1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D height=55>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P%27_%7Bk%26plus%3B1%7D%20%3D%20%5Csum_%7Bi%3D0%7D%5E%7B2n%7D%20W%5E%5Ctext%7B%28c%29%7D_i%28%7BX%27_%7Bk%26plus%3B1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D-%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%29%28%7BX%27_%7Bk%26plus%3B1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D-%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%29%5ET%26plus%3BQ height=55>


Q, here, is the process noise—similar to both the EKF and the naive Kalman Filter. The covariance equation works because, as you may notice, the matrix definition is the same as a normal definition of a covariance matrix, except we have weight coefficients instead of dividing by (n-1). If you don't remember this definition of covariance matrices, go [here](https://github.com/RoboticsTeam4904/wiki/wiki/Covariance-Matrices).

<!-- The derivation of these equations is quite complicated. TODO: Find a good link for this stuff.-->

### Measurement Update Step
The first thing we have to do in this step is convert our state vector into a sensor measurement, as always. However,this time we are converting all of our sigma points into sensor measurement points—we will denote this matrix as _Z_, and is described with this equation:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20Z_%7Bk&plus;1%7D%5E%5Ctext%7B%5Bi%5D%7D%20%3D%20h%28%7BX%27_%7Bk&plus;1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D%29 height=27>

<br/>

<img src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P%27_%7Bk%26plus%3B1%7D%20%3D%20%5Csum_%7Bi%3D0%7D%5E%7B2n%7D%20W%5E%5Ctext%7B%28c%29%7D_i%28%7BX%27_%7Bk%26plus%3B1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D-%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%29%28%7BX%27_%7Bk%26plus%3B1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D-%7B%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%29%7D%5ET%26plus%3BQ" height=57>

Now that we have our measurement sigma points matrix. Below are the equations we use to merge our projected and real measurements. Remember that <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cvec%7Bz%7D_%7Bk&plus;1%7D height=19> represents the sensor measurements recorded.

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20P_%7B%5Ctilde%7Bz%7D_%7Bk&plus;1%7D%5Ctilde%7Bz%7D_%7Bk&plus;1%7D%7D%20%3D%20%5Csum_%7Bi%3D0%7D%5E%7B2n%7D%20W_i%5E%5Ctext%7B%28c%29%7D%28Z_%7Bk&plus;1%7D%5E%5Ctext%7B%5Bi%5D%7D-%5Chat%7Bz%7D_%7Bk&plus;1%7D%29%28Z_%7Bk&plus;1%7D%5E%5Ctext%7B%5Bi%5D%7D-%5Chat%7Bz%7D_%7Bk&plus;1%7D%29%5ET&plus;R height=56>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_%7Bx_%7Bk%26plus%3B1%7Dz_%7Bk%26plus%3B1%7D%7D%20%3D%20%5Csum_%7Bi%3D0%7D%5E%7B2n%7D%20W_i%5E%5Ctext%7B%28c%29%7D%28%7BX%27_%7Bk%26plus%3B1%7D%7D%5E%5Ctext%7B%5Bi%5D%7D-%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%29%28Z_%7Bk%26plus%3B1%7D%5E%5Ctext%7B%5Bi%5D%7D-%5Chat%7Bz%7D_%7Bk%26plus%3B1%7D%29%5ET height=57>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20K_%7Bk&plus;1%7D%20%3D%20P_%7Bx_%7Bk&plus;1%7Dz_%7Bk&plus;1%7D%7DP_%7Bz_%7Bk&plus;1%7Dz_%7Bk&plus;1%7D%7D%5E%7B-1%7D height=25>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_%7Bk&plus;1%7D%20%3D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D&plus;K_%7Bk+1%7D%28%5Cvec%7Bz%7D_%7Bk&plus;1%7D-%5Chat%7Bz%7D_%7Bk&plus;1%7D%29 height=23>

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20P_%7Bk&plus;1%7D%20%3D%20P%27_%7Bk&plus;1%7D-K_%7Bk&plus;1%7DP_%7B%5Ctilde%7Bz%7D_%7Bk&plus;1%7D%5Ctilde%7Bz%7D_%7Bk&plus;1%7D%7DK_%7Bk&plus;1%7D%5ET height=25>

These are the final equations for the Unscented Kalman Filter! The covariances are estimated similarly as above, but the calculation for the Kalman gain is more complicated...

<!-- TODO: Add explanations or derivations for these equations (can't find them anywhere) -->


### Implementation Notes
These implementation notes provide explanations for variables in the algorithm.

#### Choosing <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cboldsymbol%7B%5Calpha%7D height=9>, <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cboldsymbol%7B%5Ckappa%7D height=11>,  and <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%5Cboldsymbol%7B%5Cbeta%7D height=16>

These are the three variables which we use for determining lambda, and our sigma points in general. However, we didn't discuss how to choose these variables.

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%7B%5Calpha%7D height=9>: this variable determines the spread of the sigma points around the mean, and should be a small positive value, according to [this link](https://www.pdx.edu/biomedical-signal-processing-lab/sites/www.pdx.edu.biomedical-signal-processing-lab/files/ukf.wan_.chapt7_.pdf). <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%7B%5Calpha%7D height=9> should be set between 0 and <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%2010%5E%7B-3%7D height=16>.

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%7B%5Ckappa%7D height=11>: This is a scaling parameter which is usually set to zero.

<br/>

<img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%7B%5Cbeta%7D height=16>: this variable is always set to either 2 or 0, where 2 means that you are assuming a Gaussian distribution. Since this is commonly done, <img src=https://latex.codecogs.com/svg.latex?%5Cdpi%7B300%7D%20%7B%5Cbeta%7D height=16> should normally be two.

Sources:
*  [How Unscented Kalman Filters Work](https://towardsdatascience.com/the-unscented-kalman-filter-anything-ekf-can-do-i-can-do-it-better-ce7c773cf88d)


*  [Unscented Kalman Filters](https://www.seas.harvard.edu/courses/cs281/papers/unscented.pdf)


* [Scaling Parameter Selection](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8407057)


* [The Unscented Kalman Filter Tutorial](https://www.cse.sc.edu/~terejanu/files/tutorialUKF.pdf)


* [The Unscented Kalman Filter](https://www.pdx.edu/biomedical-signal-processing-lab/sites/www.pdx.edu.biomedical-signal-processing-lab/files/ukf.wan_.chapt7_.pdf)

Tools:
*  [Latex to Images](https://www.codecogs.com/latex/eqneditor.php)