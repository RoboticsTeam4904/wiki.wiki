* **Time Required:** 30-45 minutes.

* **Prerequisites**  
  * Basic Statistics
    * Functions
      * Multivariate functions
      * Continuity
* [Covariance Matrices](https://github.com/RoboticsTeam4904/manifesto/wiki/Covariance-Matrices)
    * And all prerequisites
    * Only for article section two

## Gaussian Distrbutions
_Gaussian distributions, also called normal distributions, are an integral component of the Kalman Filter algorithm. Currently, this article was written primarily for the purpose of preparing readers for different types of these filters._

Gaussian distributions are a special kind of probability distribution. Given a certain input vector, the gaussian probability distribution function (Gaussian PDF) returns the probability of that vector being produced from a vector of random variables. This is not technically true: because there are infinite possible values that a vector of random variables can produce, the distribution is normalized such that the probability totals to one—it is a relative probability of a value.

### Part 1: 1D Gaussian Distributions

These distributions are the ones that you have probably heard about, or seen graphs of. They can be displayed easily on a Cartesian graph:

<img src=https://ds055uzetaobb.cloudfront.net/brioche/uploads/enBFdM8LyU-basic-normal-distribution.png height=200>

This univariate function has a scalar input, which is then mapped to a probability. 

#### Properties of the Function
In defining a specific normal distribution, there are two crucial variables, &mu; and &sigma;<sup>2</sup>. These variables define important characteristics of a random variable necessary to output a probability. &mu; is just the **mean** or expected value of the distribution. This is not the average output, but rather the average input produced if an input was sampled with the probabilities from the distribution. In a normal distribution function this is the input for which the probability is maximized (the peak), because the distribution is symmetrical about &mu;. &sigma;<sup>2</sup> represents the **variance**, where &sigma; is the standard deviation. The variance describes how spread out the normal distribution is. It is defined as:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Csigma^2%20%3D%20E%5B%28X-E%5BX%5D%29%5E2%5D%3DE%5BX%5E2%5D-E%5BX%5D%5E2 height=20>,

where X is the distribution and E[] is the expected value (or mean) of the distribution of a random variable.

 The function definition, given &sigma; and &mu;, is as follows:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20f%28x%29%20%3D%20%5Cfrac%7B1%7D%7B%5Csigma%5Csqrt%7B2%5Cpi%7D%7De%5E%7B%5Cfrac%7B-%28x-%5Cmu%29%5E2%7D%7B2%5Csigma%5E2%7D%7D height=40>

If you calculate the mean and variance of the distribution created, they are identical to those inputted—i.e., insofar as the mean and the variance, the normal distribution is correctly mapping the random variable. 

#### Why Use It For Kalman Filters?  
Although this function seems pretty cool, an immediate question is why you would use it for Kalman Filters. The answer is that normal distributions are an excellent way of modeling noise, or potential error. With the mean as the correct estimate, and the variance saying how noisy the estimate is, a normal distribution function gives us much more information than simply a bare estimate. However, a problem remains. Currently, the distribution can only measure the uncertainty of one variable—we however, have many variables, whether it be in our state (angle, x coordinate, y coordinate) or sensor measurements. We need to find a way of modeling the distribution of a vector of  variables, rather than just one.

### Part 2: Multivariate Gaussian Distributions
Whereas before, we had a two scalars &mu; and &sigma;<sup>2</sup>, now that we have a multivariate PDF, these two parameters have to change as well. Firstly, &mu;, being the expected input vector, has the same magnitude as the input to the function. This magnitude is denoted _n_. The variance 
&sigma;<sup>2</sup> is now converted into &Sigma;, which is a covariance matrix (they are described in [this article](https://www.github.com/RoboticsTeam4904/manifesto/wiki/Covariance-Matrices)). With these two variables, we can now obtain a function which represents a multidimensional state estimate:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20f%28X%29%20%3D%20%5Cfrac%7B1%7D%7B%282%5Cpi%29%5E%5Cfrac%7Bn%7D%7B2%7D%7C%5CSigma%7C%5E%5Cfrac%7B1%7D%7B2%7D%7De%5E%7B-%5Cfrac%7B1%7D%7B2%7D%28x-%5Cmu%29%5ET%5CSigma%5E%7B-1%7D%28x-%5Cmu%29%7D height=45>

where |&Sigma;| is the determinant of the matrix, and &Sigma;<sup>-1</sup> is its inverse.

To find out the probability of a certain vector in this estimate, you can simply call this function on that vector.

In Kalman Filters, we can use simply our two parameter variables to represent our function, and abstract the rest away. When we update our estimate, we simply have to update the two variables accordingly. To learn more about how this is done, and how a Kalman Filter actually works, read [this article](https://www.github.com/RoboticsTeam4904/manifesto/wiki/Kalman-Filters).