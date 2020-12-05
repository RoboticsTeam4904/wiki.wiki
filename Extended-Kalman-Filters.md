* **Time Required:** 15-30 minutes.

* **Prerequisites**  
	* [Kalman Filters](https://github.com/RoboticsTeam4904/wiki/wiki/Kalman-Filters)
    	* Understanding of all prerequisites
	* Multivariable Calculus
    	* Jacobian Matrices

### Why Use the filter?
Before understanding how the Extended Kalman Filter works, it's important to understand the need. When we made the normal Kalman Filter, we made an important assumption, that our state was linear. We did this in two, independent places:

1. In  the control update and the state update, we used the matrices _A_ and _B_ to transform our input data: however, the fact that we use these matrices assumes linearity—we can only manipulate the state vector and control input linearly...

## Extended Kalman Filter


1. For the sensor data, we assume we can linearly transform the state vector to sensor data. However, this could easily be untrue—it is an oversimplification which has to happen for basic Kalman filters.

The reason why you can't do anything non-linear with the naive Kalman Filter is that Gaussian distributions can only be maintained step-by-step if we **linearly** transform our state and covariance.  

To learn more, visit the wiki article on [Gaussian distributions](https://github.com/RoboticsTeam4904/wiki/wiki/Gaussian-Distributions).

 - [Extended Kalman Filter](#extended-kalman-filter)
   - [Setting up the Equations](#setting-up-the-equations)
   - [The Prediction Update Step](#the-prediction-update-step)
     - [Linear Approximation](#linear-approximation)
   - [Measurement Update Step](#measurement-update-step)
   - [Implementation Notes](#implementation-notes)
     - [_f_ and _h_](#f-and-h)
     - [When to use the EKF](#when-to-use-the-ekf)

### Setting up the Equations
In order to understand how to solve-this limiting problem, we can make new equations. We remember that the two main equations that we assumed were linear were used to calculate the state vector and predicted sensor measurements. We used to have this assumption:  

<img  src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20A%5Chat%7Bx%7D_k%20&plus;%20Bu_k  height=22>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmu_%5Ctext%7Bsensor%7D%3D%20H%5Chat%7Bx%7D_%7Bk&plus;1%7D  height=20>

Where <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmu_%5Ctext%7Bsensor%7D height=15> is the predicted sensor measurement. Now, because we can't assume linearity anymore, we have to rewrite these, removing _A_, _B_, and _H_. We do so by simply describing these equations with arbitrary functions, instead of matrices:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_%7Bk&plus;1%7D%20%3D%20f%28%5Chat%7Bx%7D_k%2C%20u_k%29 height=21>

<br/>

<img src =https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmu_%5Ctext%7Bsensor%7D%3D%20h%28%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%29 height=24>

These functions would have to be obtained mathematically, just like the matrices were. Now, the challenge is integrating these functions with the rest of the Kalman Filter—specifically, how can we use these functions to update our Gaussian blobs from state to state?

### The Prediction Update Step
In the prediction update, we have two main equations, like before. In these equations, we solve for the updated state vector and the updated covariance matrix. The equation for the updated state vector is obvious, since we provided it above:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_%7Bk&plus;1%7D%20%3D%20f%28%5Chat%7Bx%7D_k%2C%20u_k%29 height=21>

Getting the equation for the covariance update is more confusing. Previously, we used the nifty fact that you can easily update the covariance matrix if you mapped your state vector linearly. Now, however, **we didn't** map our state vector linearly, putting us in a very sticky situation. 

#### Linear Approximation
We can solve this problem, however, using a linear approximation of our function _f_. In other words, we find a matrix by which will linearly map our distribution. This will create a distribution which is close to being correct—a pretty accurate approximation. 

Here's is an example to facilitate conceptual understanding. Imagine that you need to find a linear function which maps a more complex function around a certain point. We can do this by using a tangent line, which becomes a **linear approximation** for the function around this mean <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmu height=13>:

<img src=https://tutorial.math.lamar.edu/Classes/CalcI/LinearApproximations_Files/image001.png height=200>

Extending our example, we can imagine a linear approximation of a vector function, which can give us a linear map which we feed into our covariance update. So, we imagine that we have magically obtained a matrix _F<sub>k</sub>_ which is the linear approximation of _f_. Then, our covariance update equation would be:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P%27_%7Bk&plus;1%7D%20%3D%20F_kP_kF_k%5ET height=23	>

Notice that _F<sub>k</sub>_ is time-step dependent. This is because for every single linear approximation, we have a different mean we are approximating off of. 

Finally, now, we can figure out what our _F<sub>k</sub>_ is. We can differentiate our function _f_ to get the Jacobian matrix, which is our linear map. Our matrix _F<sub>k</sub>_ is defined as:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20F_k%20%3D%20%5Cbegin%7Bpmatrix%7D%20%5Cfrac%7B%5Cpartial%20f_1%7D%7B%5Cpartial%20x_1%7D%20%26%20...%20%26%20%5Cfrac%7B%5Cpartial%20f_1%7D%7B%5Cpartial%20x_n%7D%20%5C%5C%20...%20%26%20...%20%26%20...%20%5C%5C%20%5Cfrac%7B%5Cpartial%20f_n%7D%7B%5Cpartial%20x_1%7D%20%26%20...%20%26%20%5Cfrac%7B%5Cpartial%20f_n%7D%7B%5Cpartial%20x_n%7D%20%5Cend%7Bpmatrix%7D height=85>

In this definition, the _f<sub>i</sub>_ term is the function that calculates the ith element of the updated state vector from the previous state vector. <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20f_i%28%5Chat%7Bx%7D_k%29 height=20> calculates the ith element of <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D height=20>. Every _x<sub>i</sub>_ is the ith element of the input state vector.

_F<sub>k</sub>_ remains constant in terms of _x<sub>i</sub>_, but in every time step the actual values of each element have to be plugged in, given <img  src="https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_k"  width="17"/>. To learn more, go to [Jacobian Matrices](https://github.com/RoboticsTeam4904/wiki/wiki/Jacobian-Matrices).

So, our prediction update step equations:

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_%7Bk&plus;1%7D%20%3D%20f%28%5Chat%7Bx%7D_k%2C%20u_k%29 height=23>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P%27_%7Bk&plus;1%7D%20%3D%20F_kP_kF_k%5ET height=23>

### Measurement Update Step

We can change this step very similarly to how we changed the last step. We rename _H_ to be _H<sub>k+1</sub>_, and it now represents the Jacobian matrix for the function _h_. We can simply use our original Kalman Filter equations, but whenever we have a <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20H%5Chat%7Bx%7D%27_%7Bk&plus;1%7D height=21>, which is supposed to represent <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cmu_%5Ctext%7Bsensor%7D height=14>, we can replace it with <img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20h%28%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%29 height=20>. In every other case, however, we can simply rename the symbol to _H<sub>k+1</sub>_. Similarly to the prediction update step, we add the _k+1_ subscript to _H_ because the matrix now changes based on the state vector prediction. So, we easily have our measurement update equations, finished.

We have finished describing the Extended Kalman Filter. Below, we display the **final EKF equations**. Have fun with them!

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%20%3D%20f%28%5Chat%7Bx%7D_k%2C%20u_k%29 height=23>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P%27_%7Bk&plus;1%7D%20%3D%20F_kP_kF_k%5ET height=23>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20K%27_%7Bk&plus;1%7D%20%3D%20P%27_%7Bk&plus;1%7DH_%7Bk&plus;1%7D%5ET%28H_%7Bk&plus;1%7DP%27_%7Bk&plus;1%7DH_%7Bk&plus;1%7D%5ET&plus;R%29%5E%7B-1%7D height=22>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Chat%7Bx%7D_%7Bk&plus;1%7D%20%3D%20%5Chat%7Bx%7D%27_%7Bk&plus;1%7D&plus;K%27_%7Bk&plus;1%7D%28%5Cvec%7Bz%7D_%7Bk&plus;1%7D-h%28%5Chat%7Bx%7D%27_%7Bk&plus;1%7D%29%29 height=23>

<br/>

<img src=https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20P_%7Bk&plus;1%7D%20%3D%20%28I-K%27_%7Bk&plus;1%7DH_%7Bk&plus;1%7D%29P%27_%7Bk&plus;1%7D height=22>


### Implementation Notes
Here are some implementation notes specific to the Extended Kalman Filter.

#### _f_ and _h_
These two functions can include any constants as well as the state vector elements—if necessary, you can even pass the time step into the functions. This won't change the equations at all, except for adding one more input to the functions.

Additionally, it's important that these functions are differentiable—because we are taking the derivative. They do not, however, have to be invertible functions. Most of the time, multiple states can produce the same sensor data.

#### When to use the EKF
Although this might seem like a great filter, it's also important to remember that it isn't an instant solution to the problem of non-linear functions—there are other options, such as the [Unscented Kalman Filter](https://github.com/RoboticsTeam4904/wiki/wiki/Unscented-Kalman-Filters), which may be better. The EKF doesn't fix everything, but rather improves the Kalman Filter so that it can work with more complex systems.


Sources:
*  [How Extended Kalman Filters Work](https://towardsdatascience.com/extended-kalman-filter-43e52b16757d)

*  [SLAM Course - 04](https://www.youtube.com/watch?v=DE6Jn2cB4J4)


*  [Extended Kalman Filter Lecture Notes](https://www.cs.cmu.edu/~motionplanning/papers/sbp_papers/kalman/ekf_lecture_notes.pdf)


*  [PDF Explanation of Kalman Filters](https://ags.cs.uni-kl.de/fileadmin/inf_ags/opt-ss12/lec10_opt.pdf)


*  [EKF Tutorial](https://www.cse.sc.edu/~terejanu/files/tutorialEKF.pdf)


*  [Extended Kalman Filters](https://www.goddardconsulting.ca/extended-kalman-filter.html)

* [Lecture on Kalman Filters](https://nptel.ac.in/courses/101108057/downloads/Lecture-30.pdf)

* [Linear Approximation Image](http://tutorial.math.lamar.edu/Classes/CalcI/LinearApproximations_Files/image001.png)

  
  

Tools:

*  [Latex to Images](https://www.codecogs.com/latex/eqneditor.php)