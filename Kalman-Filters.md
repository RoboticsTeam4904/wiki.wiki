*  **Time Required:** 30-45 minutes.

  

*  **Prerequisites**

	* Understanding of [linear maps](https://github.com/RoboticsTeam4904/wiki/wiki/Linear-Maps).

	* Understanding of [covariance matrices](https://github.com/RoboticsTeam4904/wiki/wiki/Covariance-Matrices).

	* Understanding of [Gaussian distributions](https://github.com/RoboticsTeam4904/wiki/wiki/Gaussian-Distributions).

	* Familiarity with a [state space](https://github.com/RoboticsTeam4904/wiki/wiki/State-Spaces).

  
  

### Why Use Kalman Filters?

A Kalman filter is a tool which allows a program to integrate sensor data, odometry, the robot's previous state, and uncertainty into a cohesive prediction of the current state.

  

### Types of Kalman Filters

There are many different types of Kalman Filters, mainly because the most basic version has significant limitations, the most important being that it assumes a linear system. There are other articles in the wiki that will explore three additional types of Kalman Filters, which serve to expand the capabilities of the algorithm:

  

1.  [Extended Kalman Filter](https://github.com/RoboticsTeam4904/wiki/wiki/Extended-Kalman-Filters)

2.  [Unscented Kalman Filter](https://github.com/RoboticsTeam4904/wiki/wiki/Unscented-Kalman-Filters)

3.  [Multi Modal Kalman Filter](https://github.com/RoboticsTeam4904/wiki/wiki/Multi-Modal-Kalman-Filters)

  

Before reading the articles above, you should probably read this one first. The other articles will assume you understand how the naive filter works, and this articles provides implementation notes that apply to them as well.



## Kalman Filters

In order to understand Kalman Filters, we'll start with the simplest version of the concept, and expand it to the fully fledged Kalman Filter.

- [Kalman Filters](#Kalman-Filters)
  - [Our State Space](#Our-State-Space)
  - [The Covariance Matrix](#The-Covariance-Matrix)
  - [The Prediction Update Step](#The-Prediction-Update-Step)
    - [Updating our System](#Updating-our-System)
    - [Factoring in Control Data](#Factoring-in-Control-Data)
  - [Measurement Update Step](#Measurement-Update-Step)
    - [State Space to Sensor Measurements](#State-Space-to-Sensor-Measurements)
    - [Combining Real and Theoretical Sensor Measurements](#Combining-Real-and-Theoretical-Sensor-Measurements)
  - [Implementation Notes](#Implementation-Notes)
    - [Choosing Control and Covariance Matrices](#Choosing-Control-and-Covariance-Matrices)
      - [P<sub>0</sub> and <img src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmathbf%7B%5Chat%7Bx%7D_0%7D" width="20"/>:](#Psub0sub-and-img-src%22httpslatexcodecogscomgiflatex5Cdpi7B3007D205Cmathbf7B5Chat7Bx7D07D%22-width%2220%22)
      - [A, B, and H](#A-B-and-H)
      - [R and Q](#R-and-Q)
      - [<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmathbf%7B%5CDelta%20t%7D height=12>](#img-srchttpslatexcodecogscomgiflatex5Cdpi7B3007D205Cmathbf7B5CDelta20t7D-height12)

  

### Our State Space

To actually create a Kalman Filter, you first need a convenient way of describing the current estimated state. We do this using an estimate **state vector**  <img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_k"  width="17"/>, for our robot. For our example of Kalman Filters, let's imagine a state vector <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_k%20%3D%20%5Cbegin%7Bpmatrix%7D%20p_k%20%5C%5C%20v_k%20%5Cend%7Bpmatrix%7D  width="80"/>, where <img  src = "https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20p_k"  width=17> is the position of the robot and <img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20v_k"  width=17> is the velocity of the robot. However, this state vector by itself is not sufficient—we need to incorporate the uncertainty of this estimate into our calculations.

  
  

### The Covariance Matrix

To express our uncertainty, we use Gaussian distributions—they end up being an convenient choice, mathematically. One obvious option would be to set up a normal distribution for every dimension of the state space, each with its own mean (the predicted value of the state) and its own variance (how spread out the distribution of that state is).

  

However, this would ignore an important factor—two dimensions of the state space could be related, and therefore the individual variances should be combined. So, in order to describe the "shape" of the Gaussian "blob", we use something called the **covariance matrix**. Our covariance matrix, <img  src = "https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_k"  width = 17> represents the degree of correlation between different states, specifically for our distribution. In other words, <img  src = "https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_k"  width = 17> describes how an uncertainty in position would affect velocity, and vice versa. The matrix is square and symmetric, so there is a duplicate of most values. Here is the definiition of the matrix:

  

<img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_k%20%3D%20%5Cbegin%7Bpmatrix%7D%20%5CSigma_%5Ctext%7Bpp%7D%20%26%20%5CSigma_%5Ctext%7Bpv%7D%20%5C%5C%20%5CSigma_%5Ctext%7Bvp%7D%20%26%20%5CSigma_%5Ctext%7Bvv%7D%20%5Cend%7Bpmatrix%7D"  width=150>

The covariance matrix generalizes the idea of "variance" to multiple dimensions, allowing for a Gaussian blob that looks more like this:

<img  src="https://www.bzarg.com/wp-content/uploads/2015/08/gauss_2.png"  width=300>

  

It is important to remember that the mean &mu; of the Gaussian "blob" will be the state vector <img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_k"  width="17"/>. To convert &mu; and the covariance matrix to a Gaussian blob, you can use a **Probability Distribution Function**. To learn more, go [here](https://github.com/TeamRobotics4904/wiki/wiki/Gaussian-Distributions).

  

### The Prediction Update Step

  

#### Updating our System

After we've created this system of representing our prediction, we need to update at each time step. At this point in the process, we assume that there are **no** external influences, and simply update <img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_k"  width="17"/> after a change in time <img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CDelta%20t"  width=17> between time step _k_ and _k+1_. We can do this with simple kinematic equations, by exploring our velocity's effect on the entire system. It is important to remember that after updating our time step, we want to arrive at another Gaussian blob. This means we need to update both our covariance matrix and our state vector. We can do so by describing this update step through a linear map, a matrix that can transform our current blob into a new one. In order to do this, let's first focus on a linear map we can multiply by our state vector to obtain our new vector. We can do so with equations with elements in our state vector.

  

<img  src="https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B300%7D%20p_%7Bk%26plus%3B1%7D%20%3D%20p_k%20%26plus%3B%20%5CDelta%20t%20%5Ccdot%20v_k"  width=175>

<br/>

<img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20v_%7Bk&plus;1%7D%20%3D%20v_k"  width=96>

  

Now that we know how to update each element of our state vector, we can write these equations in matrix form:

  

<img  src = "https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20%5Cbegin%7Bpmatrix%7D%201%20%26%20%5CDelta%20t%5C%5C%200%20%26%201%20%5Cend%7Bpmatrix%7D%5Chat%7Bx%7D_k"  width=160>

<br/>

<img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20A%5Chat%7Bx%7D_k"  width=100>

  

We call this matrix, which updates the time step, _A_.

Now that we can calculate the updated state vector, we need to update the covariance matrix accordingly. Given the Cov(x), there is a formula for Cov(Ax), where _A_ is a linear map. So, we can actually update the covariance matrix very easily using this formula:

  

<img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20Cov%28Ax%29%20%3D%20ACov%28x%29A%5ET"  height=21>

<br/>
<img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_%7Bk&plus;1%7D%3D%20AP_kA%5ET"  height=21>

  

We can already see the advantages of using covariance matrices and Gaussian distributions, as they're facilitating our calculations.

  

Notice that we have to update our covariance after each time step. Consider why: if the position is initialized at 0 and the velocity at 1, the two states will be unrelated. However, as time goes by, the position will increase due to the velocity. Now, the two quantities are related. This demonstrates why the covariance matrix must be consistently changed.

  

#### Factoring in Control Data

So far, we've only been taking into account the elements of our state vector. We have not, however, incorporated the outside effects on our state vector: we call this control data. The vector of our control data is <img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cvec%7Bu%7D_k"  width=17>, and it is called the **control vector**. For our example, we'll give just one element as our control data: the acceleration of the robot. We need a **control matrix**, _B_, which will interpret our control data. To do this, we set up equations with position and velocity to determine what _B_ should actually be:

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B300%7D%20p_%7Bk%26plus%3B1%7D%20%3D%20p_k%20%26plus%3B%20%5CDelta%20t%20%5Ccdot%20v_k%20%26plus%3B%20%5Cfrac%7B1%7D%7B2%7Da_k%5CDelta%20t%5E2  height=25>

<br/>

<img  src = https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20v_%7Bk&plus;1%7D%20%3D%20v_k%20&plus;%20%5CDelta%20t*a_k  height = 20>

  

Now, we can assemble these equations into matrix form.

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20A%5Chat%7Bx%7D_k%20&plus;%20%5Cbegin%7Bpmatrix%7D%20%5Cfrac%7B%5CDelta%20t%5E2%7D%7B2%7D%5C%5C%20%5CDelta%20t%20%5Cend%7Bpmatrix%7Du_k  width=190>

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cbegin%7Bpmatrix%7D%20%5Cfrac%7B%5CDelta%20t%5E2%7D%7B2%7D%5C%5C%20%5CDelta%20t%20%5Cend%7Bpmatrix%7D  width=40> is *B*, so we can rewrite the equation:

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20A%5Chat%7Bx%7D_k%20&plus;%20Bu_k  width=145>

  

However, we now have to think about how we should update our covariance matrix accordingly. Because our new matrix _Bu<sub>k</sub>_ just adds new constants to each element of our state vector, it shifts them in the state space. It does not, however, actually change how correlated the two variables are—it just moves them. However, we still need to change our covariance matrix, because when we incorporate our control data, there is uncertainty in the measurements as well. So, we simply add a new noise term to our covariance, _Q_. As the programmer, you have to decide what this noise term should be, based on how much noise your control data has. Now that we have updated this term as well, we have created the two final equations in the prediction update step:

  
  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20A%5Chat%7Bx%7D_k%20&plus;%20Bu_k  width=145>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B300%7D%20P_%7Bk%26plus%3B1%7D%3D%20AP_kA%5ET%26plus%3BQ  height=20>

  

### Measurement Update Step

We currently have a strong algorithm for updating our prediction—so why can't we stop here? You might realize that in fact, all we are doing right now is moving around our hypothesis. Additionally, we only increase the noise, but never decrease it.

  

So, we now need to incorporate sensor measurements, so that we can actually get a more accurate estimate of our location. These sensors could be anything: distance from a wall, elevation, etc.

  

#### State Space to Sensor Measurements

However, before we can use our sensor measurements, we first need to relate them to our state space—and we can do this with a linear map! However, this implies that the relationship between the sensor measurements and state space has to be linear, which is a key limitation of the naive Kalman Filter.

  

Our linear map, _H_ will convert a state space to sensor measurements—by doing this, we can simulate what sensor measurements would be produced by our theoretical estimate. Additionally, we'll be able to use our equation relating Cov(x) and Cov(Ax) to find the covariance for the sensor data!

  

Although it might seem better to convert the sensor data into state space data instead, this in fact does not work—multiple state space estimations could produce the same sensor data, so this linear map isn't necessarily invertible. This means that in the future, after we've combined our theoretical sensor data and real sensor measurements, we'll need to find a way to get back to a state space estimation...

  

So, we can now write some equations:

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cvec%7B%5Cmu%7D_%5Ctext%7Bsensor%7D%20%3D%20H%5Chat%7Bx%7D%27_%7Bk&plus;1%7D  height=25>

<br/>

<img  src = https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CSigma_%5Ctext%7Bsensor%7D%20%3D%20H%5Chat%7BP%7D%27_%7Bk&plus;1%7DH%5ET  height=25>

  

#### Combining Real and Theoretical Sensor Measurements

  

Now, we have to actually get the sensor measurements that we record. The mean of the Gaussian blob will be obvious, denoted <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cvec%7Bz%7D_%7Bk&plus;1%7D  height=17>, but we have to make an additional covariance matrix, relating the uncertainty of our sensor data together. We call this matrix _R_. Now, we have two different Gaussian blobs for our sensor data—we need to somehow combine them to make a more precise estimation:

  

<img  src=https://www.bzarg.com/wp-content/uploads/2015/08/gauss_4.jpg  height=300>

  

So, we can try and somehow get the intersection of the two graphs: in other words, we want to figure out the probability that both are true.

  

<img  src = https://www.bzarg.com/wp-content/uploads/2015/08/gauss_6a.png  height = 300>

  

It turns out that when you combine these two probabilites, by multiplying the Gaussian blobs, you obtain a new Gaussian blob. We provide the final equations below, but [click here](https://github.com/RoboticsTeam4904/wiki) for a comprehensive derivation (as well as more information on normal distributions).

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20K%20%3D%20%5CSigma_0%28%5CSigma_0&plus;%5CSigma_1%29%5E%7B-1%7D  height=23>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cvec%7B%5Cmu%7D_%5Ctext%7Bnew%7D%20%3D%20%5Cvec%7B%5Cmu%7D_0%20&plus;%20K%28%5Cvec%7B%5Cmu%7D_1-%5Cvec%7B%5Cmu%7D_0%29  height=20>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CSigma_%5Ctext%7Bnew%7D%20%3D%20%5CSigma_0%20-%20K%5CSigma_0  height=18>

  

This is the matricized implementation of combining two Gaussian blobs, denoted with 0 and 1, using their means and covariances.

  

Now, we can use these equations to figure out the intersections of the two sensor measurements, to find what the real sensor measurement will be. We'll denote the final answer for the sensor measurement <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20H%5Chat%7Bx%7D_%7Bk&plus;1%7D  width=50>, because we know that we need a state vector which would have mapped to _H_, and that will be our final state vector. We will also denote the new covariance as <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20HP_%7Bk&plus;1%7DH%5ET  height=20>. Our **measurement noise** is _R_. Now, we can actually write our equations, just substituting the variables above for ours:

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B300%7D%20K_%7Bk%26plus%3B1%7D%20%3D%20HP%27_%7Bk%26plus%3B1%7DH%5ET%28HP%27_%7Bk%26plus%3B1%7DH%5ET%26plus%3BR%29%5E%7B-1%7D  height=22>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20H%5Chat%7Bx%7D_%7Bk&plus;1%7D%20%3D%20H%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20&plus;%20K_%7Bk&plus;1%7D%28%5Chat%7Bz%7D_%7Bk&plus;1%7D-H%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%29  height=22>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20HP_%7Bk&plus;1%7DH%5ET%20%3D%20HP_%7Bk&plus;1%7D%20H%5ET-%20K_%7Bk&plus;1%7DHP%27_%7Bk&plus;1%7DH%5ET  height=22>

  

_K_ is called the Kalman Gain.

  

Now that we have these equations, we need to actually figure out how to get <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_%7Bk&plus;1%7D  height=18> and <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_%7Bk&plus;1%7D  height=17>. We can do so using the fact that matrices have the distributive property—so, Ax+Bx = (A+B)x. Moreover, if Ax+Bx = Cx, then A+B = C. Using this principle, we can take away the _H_ prefix from all terms in both equations, and take the _H<sup>T</sup>_ term away from the suffixes of all the terms in the covariance equation (including our _K_). By doing this, we effectively get the new Gaussian blob in the state space, even though we multiplied Gaussian blobs in the sensor space.

  

We've finished all of our equations!

  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20A%5Chat%7Bx%7D_k&plus;Bu_k  height=22>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P%27_%7Bk&plus;1%7D%20%3D%20AP_kA%5ET%20&plus;%20Q height=22 >

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20K%27_%7Bk&plus;1%7D%20%3D%20P%27_%7Bk&plus;1%7DH%5ET%28HP%27_%7Bk&plus;1%7DH%5ET&plus;R%29%5E%7B-1%7D  height=22>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_%7Bk%26plus%3B1%7D%20%3D%20%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%26plus%3BK%27_%7Bk%26plus%3B1%7D%28%5Cvec%7Bz%7D_%7Bk%26plus%3B1%7D-H%5Chat%7Bx%7D%27_%7Bk%26plus%3B1%7D%29  height=22>

<br/>

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_%7Bk&plus;1%7D%20%3D%20%28I-K%27H%29P%27_%7Bk&plus;1%7D  height=22>

<br/>


  
  
  

### Implementation Notes

Here are some important implementation notes for the naive Kalman Filter—look at these if you are trying to implement one. An important note: if you have something like position in your state vector, and it is multi-dimensional, simply put those multiple dimensions as their own independent elements.

#### Choosing Control and Covariance Matrices

##### P<sub>0</sub> and <img src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmathbf%7B%5Chat%7Bx%7D_0%7D" width="20"/>:

These values depend on what you know about your initial state. There are two options:

  

1. In this situation, there is a precise starting location. If so, you can initialize your <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_0  height=18> to be the starting pose, and initialize your P<sub>0</sub> to be a matrix with the variances of the starting location. If the state vector was position and velocity, an example matrix would be

<img  src=https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B300%7D%20%5Cbegin%7Bpmatrix%7D%20%5Csigma_p%5E2%20%26%200%20%5C%5C%200%20%26%20%5Csigma_v%5E2%20%5Cend%7Bpmatrix%7D  height=45>

 

You could find these values simply from the uncertainty of your starting state.

1. In this situation, the starting location is unknown. Set the state vector to be a zero vector, and set the covariance to have very large values. This would also be a diagonal matrix:

<img  src=https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cdpi%7B300%7D%20%5Cbegin%7Bpmatrix%7D%20%5Csigma_p%5E2%20%26%200%20%5C%5C%200%20%26%20%5Csigma_v%5E2%20%5Cend%7Bpmatrix%7D   height=45>, but the <img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Csigma  height=10>s would be large, arbitrary values. The reason why we want these big values is because when we combine the Gaussian blobs, we need an overlap: this overlap won't happen unless our covariance is big enough.

  

##### A, B, and H

A and B are simpler matrices, as you simply need to figure out how the state will change after one time step due. These should be calculated mathematically...

  

H is more complicated, because converting data from state space to sensor space isn't a trivial thing. If the number of sensors is M and the number of sensors is N, the matrix H has the dimensions MxN. Figuring out the actual values, though, requires specific math that you have to do case by case. It is very possible that you can't find an H which is an accurate transformation, in which case you need to use an [Extended Kalman Filter](https://www.github.com/RoboticsTeam4904/wiki/wiki/Extended-Kalman-Filters) or an [Unscented Kalman Filter](https://www.github.com/RoboticsTeam4904/wiki/wiki/Unscented-Kalman-Filters).

  

##### R and Q

These two values must be obtained with trial and error: usually however, you can just experiment with constants that you add to the covariance matrix element-wise...

  

##### <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmathbf%7B%5CDelta%20t%7D height=12>

To obtain this change in time, which is the difference between time steps _k_ and _k+1_, simply choose the smallest possible number that can still function efficiently enough for your program.


  

**Have fun with your Kalman Filters!** If you need to improve on the naive filter, go to one of the wiki articles that explains an improved algorithm (near the beginning of the page).

_Important Note_: The type of Kalman Filter which is introduced in this article and the next ones is a discrete Kalman Filter—the equations are different from continuous Kalman Filters, so if you wish to learn more about them, **do not** use this resource.

Sources:

  

*  [How a Kalman Filter Works, in Pictures](https://www.bzarg.com/p/how-a-kalman-filter-works-in-pictures/)

*  [Choosing Initial Covariance](https://www.researchgate.net/post/Kalman_filter_how_do_I_choose_initial_P_0)

  
  

Tools:

  

*  [Latex to Images](https://www.codecogs.com/latex/eqneditor.php)