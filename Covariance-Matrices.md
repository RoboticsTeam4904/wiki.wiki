* **Time Required:** 10-15 minutes.

* **Prerequisites**  
	* Basic Statistics
    	* Standard deviation, variance, and random variables
  	* Matrices
    	* Multiplication
    	* Transpose
  	* [Linear Maps](https://github.com/RoboticsTeam4904/wiki/wiki/Linear-Maps)

## Covariance Matrices
_Covariance matrices, also called normal distributions, are an integral component of the Kalman Filter algorithm. Currently, this article was written primarily for the purpose of preparing readers for different types of these filters._

- [Covariance Matrices](#Covariance-Matrices)
	- [Covariances](#Covariances)
		- [Variances](#Variances)
		- [Covariance Formula](#Covariance-Formula)
	- [Building the Matrix](#Building-the-Matrix)
	- [Purpose](#Purpose)
	- [Properties](#Properties)
		- [Linear Maps](#Linear-Maps)
		- [Estimation](#Estimation)

### Covariances

#### Variances
For a random variable, the variance is a tool to figure out how spread out its distribution is. The variance is defined as:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Csigma^2%20%3D%20E%5B%28X-E%5BX%5D%29%5E2%5D%3DE%5BX%5E2%5D-E%5BX%5D%5E2 height=20>

In this equation, E[] means the expected value. It was simplified from the fact that E[X+Y] = E[X] + E[Y] and X*E[X] = E[X]<sup>2</sup>. Because the difference between a value and the expected value is squared, greater differences create a greater variance. The variance has to be nonnegative.

#### Covariance Formula
The covariance is a way to figure out the relationship between two different random variables. The equation to calculate it is very similar to that of a variance:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CSigma%20%3D%20E%5B%28X-E%5BX%5D%29%28Y-E%28Y%29%29%5D%20%3D%20E%5BXY%5D-E%5BX%5DE%5BY%5D height=19>

If the two variables are independent, then E[XY]=E[X]E[Y], so the covariance of two independent variables is zero. On the other hand, we can see that the covariance of a variable with itself is the variance of that variable. The covariance does not need to nonnegative like the variance.

### Building the Matrix
If we have a vector of _n_ random variables, we need a structure to capture the relationships between them. We can do this using a **covariance matrix**, which is simply a matrix of all the covariances between the random variables:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CSigma%20%3D%20%5Cbegin%7Bpmatrix%7D%20%5CSigma_%7B%5Ctext%7BAA%7D%7D%20%26%20...%20%26%20%5CSigma_%7B%5Ctext%7BAZ%7D%7D%5C%5C%20...%20%26%20...%20%26%20...%20%5C%5C%20%5CSigma_%7B%5Ctext%7BZA%7D%7D%20%26%20...%20%26%20%5CSigma_%7B%5Ctext%7BZZ%7D%7D%20%5Cend%7Bpmatrix%7D height=70>

In this matrix, notice that &Sigma;<sub>AZ</sub> = &Sigma;<sub>ZA</sub>, because covariance is commutative. The matrix can also be defined from a column vector X which is a vector of the random variables: in this case, it would be (A, ..., Z)<sup>T</sup>:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CSigma%20%3D%20E%5B%28X-E%5BX%5D%29%28X-E%5BX%5D%29%5ET%5D height=21>

This is an extremely similar definition to the variance of a random variable. 

### Purpose

For Kalman filters, covariance matrices are useful because they can be used to produce a Gaussian "blob." While a standard variance can produce a normal distribution, including the relationship between random variables in a covariance matrix can produce a multidimensional normal distribution which takes into account the connection between variables. To learn about how this happens, read [this](https://github.com/RoboticsTeam4904/wiki/wiki/Gaussian-Distributions) article.


### Properties

#### Linear Maps
The relationship between linear maps and covariance matrices makes the matrices particularly useful for Kalman Filters. There is an equation for the new covariance matrix of a random variable vector, based on the original covariance matrix, when it is multiplied by a linear map. This equation is derived below:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cbegin%7Balign*%7D%20%5Ctext%7Bcov%7D%28Ax%29%20%26%3D%20E%5B%28Ax-E%5BAx%5D%29%28Ax-E%5BAx%5D%29%5ET%5D%5C%5C%20%26%3DE%5B%28Ax-AE%5Bx%5D%29%28Ax-AE%5Bx%5D%29%5ET%5D%20%5C%5C%20%26%3DE%5BA%28x-E%5Bx%5D%29%28x-E%5Bx%5D%29%5ETA%5ET%5D%20%5C%5C%20%26%3DAE%5Bx-E%5Bx%5D%29%28x-E%5Bx%5D%29%5ET%5DA%5ET%5C%5C%20%26%3DA%5Ctext%7Bcov%7D%28x%29A%5ET%20%5Cend%7Balign*%7D height=140>

#### Estimation

Given many "points," which are vectors of random variables, it is possible to estimate a covariance matrix—this is similar to using a dataset to estimate a variance. The equation for doing so is shown below:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CSigma%20%3D%20%5Cfrac%7B1%7D%7Bn-1%7D%5Csum_%7Bi%3D0%7D%5E%7Bn%7D%28x_i-E%5Bx%5D%29%28x_i-E%5Bx%5D%29%5ET height=50>

In this equation, x represents a sample of "points."

If you read this article as a prerequisite to understanding Kalman Filters, you should now go to [this article](https://github.com/RoboticsTeam4904/wiki/wiki/Gaussian-Distributions).


Sources:

*  [Wolfram Alpha](http://mathworld.wolfram.com/Covariance.html)


Tools:

*  [Latex to Images](https://www.codecogs.com/latex/eqneditor.php)