*  **Time Required:** 30-60 minutes.

  

*  **Prerequisites**

	* Understanding of [Gaussian distributions](https://github.com/RoboticsTeam4904/wiki/wiki/Gaussian-Distributions).

	* Understanding of [covariance matrices](https://github.com/RoboticsTeam4904/wiki/wiki/Covariance-Matrices).

	* Understanding of [linear maps](https://github.com/RoboticsTeam4904/wiki/wiki/Linear-Maps).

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

- [Kalman Filters](#kalman-filters)
  - [Our State Space](#our-state-space)
  - [The Covariance Matrix](#the-covariance-matrix)
  - [The Prediction Update Step](#the-prediction-update-step)
    - [Updating our System](#updating-our-system)
    - [Factoring in Control Data](#factoring-in-control-data)
  - [Measurement Update Step](#measurement-update-step)
    - [State Space to Sensor Measurements](#state-space-to-sensor-measurements)
    - [Combining Real and Theoretical Sensor Measurements](#combining-real-and-theoretical-sensor-measurements)
  - [Implementation Notes](#implementation-notes)
    - [Choosing Control and Covariance Matrices](#choosing-control-and-covariance-matrices)
      - [P<sub>0</sub> and <img src="http://latex2png.com/output//latex_8e3793bb46754f601be5628ae2fc9dda.png" width="20"/>:](#psub0sub-and-img-src%22httplatex2pngcomoutputlatex8e3793bb46754f601be5628ae2fc9ddapng%22-width%2220%22)
      - [A, B, and H](#a-b-and-h)
      - [R and Q](#r-and-q)
      - [<img src=http://latex2png.com/output//latex_9a7bc849bbdf27b302dc04910765e1ef.png height=12>](#img-srchttplatex2pngcomoutputlatex9a7bc849bbdf27b302dc04910765e1efpng-height12)

  

### Our State Space

To actually create a Kalman Filter, you first need a convenient way of describing the current estimated state. We do this using an estimate **state vector**  <img  src="http://latex2png.com/output//latex_4f9b07f9f69b08bf3b28bf0545c9249d.png"  width="17"/>, for our robot. For our example of Kalman Filters, let's imagine a state vector <img  src=http://latex2png.com/output//latex_ea0b460e1c63ffbc8fd0a86a2f3446c6.png  width="80"/>, where <img  src = "http://latex2png.com/output//latex_cc08e647ee6cb8eedb3ad38cc2aefd00.png"  width=17> is the position of the robot and <img  src="http://latex2png.com/output//latex_f9f32aeca1b186f8b9a28fb6d5f1094b.png"  width=17> is the velocity of the robot. However, this state vector by itself is not sufficient—we need to incorporate the uncertainty of this estimate into our calculations.

  
  

### The Covariance Matrix

To express our uncertainty, we use Gaussian distributions—they end up being an convenient choice, mathematically. One obvious option would be to set up a normal distribution for every dimension of the state space, each with its own mean (the predicted value of the state) and its own variance (how spread out the distribution of that state is).

  

However, this would ignore an important factor—two dimensions of the state space could be related, and therefore the individual variances should be combined. So, in order to describe the "shape" of the Gaussian "blob", we use something called the **covariance matrix**. Our covariance matrix, <img  src="http://latex2png.com/output//latex_d41271bc9f0919cf0db5f2e7ad2f7d41.png"  width=12> represents the degree of correlation between different states, specifically for our distribution. In other words, <img  src="http://latex2png.com/output//latex_d41271bc9f0919cf0db5f2e7ad2f7d41.png"  width=12> describes how an uncertainty in position would affect velocity, and vice versa. The matrix is square and symmetric, so there is a duplicate of most values. We'll call our specific covariance matrix <img  src = "http://latex2png.com/output//latex_4a7b0bb994d6e317cf32423c3fe61bd9.png"  width = 17>:

  

<img  src="http://latex2png.com/output//latex_7417b4050b5e916185ae87a51eca3cd4.png"  width=150>

The covariance matrix generalizes the idea of "variance" to multiple dimensions, allowing for a Gaussian blob that looks more like this:

<img  src="https://www.bzarg.com/wp-content/uploads/2015/08/gauss_2.png"  width=300>

  

It is important to remember that the mean <img  src="http://latex2png.com/output//latex_246adeb2d18fa79d8c0172817a7ebc90.png"  width=10> of the Gaussian "blob" will be the state vector <img  src="http://latex2png.com/output//latex_4f9b07f9f69b08bf3b28bf0545c9249d.png"  width="17"/>.

  

### The Prediction Update Step

  

#### Updating our System

After we've created this system of representing our prediction, we need to update at each time step. At this point in the process, we assume that there are **no** external influences, and simply update <img  src="http://latex2png.com/output//latex_4f9b07f9f69b08bf3b28bf0545c9249d.png"  width="17"/> after a change in time <img  src="http://latex2png.com/output//latex_c02886be523f3beae1f8fc31ce2ca52a.png"  width=17> between time step _k_ and _k+1_. We can do this with simple kinematic equations, by exploring our velocity's effect on the entire system. It is important to remember that after updating our time step, we want to arrive at another Gaussian blob. This means we need to update both our covariance matrix and our state vector. We can do so by describing this update step through a linear map, a matrix that can transform our current blob into a new one. In order to do this, let's first focus on a linear map we can multiply by our state vector to obtain our new vector. We can do so with equations with elements in our state vector.

  

<img  src="http://latex2png.com/output//latex_9169bae12d4d5912cfbd20b0fda44c24.png"  width=175>

<br/>

<img  src="http://latex2png.com/output//latex_5fa5bc72203f1310b07ddd88bb8c02cd.png"  width=96>

  

Now that we know how to update each element of our state vector, we can write these equations in matrix form:

  

<img  src = "http://latex2png.com/output//latex_9d5bd7fa46228e45f54fd1848996af70.png"  width=160>

<br/>

<img  src="http://latex2png.com/output//latex_3ba763b7a72f81504611b03dca4c0df2.png"  width=100>

  

We call this matrix, which updates the time step, _A_.

Now that we can calculate the updated state vector, we need to update the covariance matrix accordingly. Given the Cov(x), there is a formula for Cov(Ax), where A is a linear map. So, we can actually update the covariance matrix very easily using this formula:

  

<img  src="http://latex2png.com/output//latex_19f61f29f320c500498f14b6ed9b83a0.png"  width=170>

<br/>
<img  src="http://latex2png.com/output//latex_7cdcf1a43653a33be15e6bbb9e0c2cd3.png"  width=100>

  

We can already see the advantages of using covariance matrices and Gaussian distributions, as they're facilitating our calculations.

  

Notice that we have to update our covariance after each time step. Consider why: if the position is initialized at 0 and the velocity at 1, the two states will be unrelated. However, as time goes by, the position will increase due to the velocity. Now, the two quantities are related. This demonstrates why the covariance matrix must be consistently changed.

  

#### Factoring in Control Data

So far, we've only been taking into account the elements of our state vector. We have not, however, incorporated the outside effects on our state vector: we call this control data. The vector of our control data is <img  src="http://latex2png.com/output//latex_676886e54de4f8cff47e0911fec9bedb.png"  width=17>, and it is called the **control vector**. For our example, we'll give just one element as our control data: the acceleration of the robot. We need a **control matrix**, _B_, which will interpret our control data. To do this, we set up equations with position and velocity to determine what _B_ should actually be:

  

<img  src=http://latex2png.com/output//latex_e676a06b6613d67ddbcb2d24b5ba42c0.png  width=190>

<br/>

<img  src = http://latex2png.com/output//latex_1fd8017de8a169e4c34483fb8e4a5d97.png  width = 144>

  

Now, we can assemble these equations into matrix form.

  

<img  src=http://latex2png.com/output//latex_7d062b15845977fd9658dfe8d08b43cd.png  width=190>

  

<img  src=http://latex2png.com/output//latex_7a3e058b3dc904ee3dd4867f134f08d1.png  width=40> is *B*, so we can rewrite the equation:

  

<img  src=http://latex2png.com/output//latex_cfd376c3d65bc82bccce955445e2aec4.png  width=145>

  

However, we now have to think about how we should update our covariance matrix accordingly. Because our new matrix _Bu<sub>k</sub>_ just adds new constants to each element of our state vector, it shifts them in the state space. It does not, however, actually change how correlated the two variables are—it just moves them. However, we still need to change our covariance matrix, because when we incorporate our control data, there is uncertainty in the measurements as well. So, we simply add a new noise term to our covariance, _Q_. As the programmer, you have to decide what this noise term should be, based on how much noise your control data has. Now that we have updated this term as well, we have created the two final equations in the prediction update step:

  
  

<img  src=http://latex2png.com/output//latex_cfd376c3d65bc82bccce955445e2aec4.png  width=145>

<br/>

<img  src=http://latex2png.com/output//latex_96ac5abda1641b6a0719dd90461bce71.png  width=140>

  

### Measurement Update Step

We currently have a strong algorithm for updating our prediction—so why can't we stop here? You might realize that in fact, all we are doing right now is moving around our hypothesis. Additionally, we only increase the noise, but never decrease it.

  

So, we now need to incorporate sensor measurements, so that we can actually get a more accurate estimate of our location. These sensors could be anything: distance from a wall, elevation, etc.

  

#### State Space to Sensor Measurements

However, before we can use our sensor measurements, we first need to relate them to our state space—and we can do this with a linear map! However, this implies that the relationship between the sensor measurements and state space has to be linear, which is a key limitation of the naive Kalman Filter.

  

Our linear map, _H_ will convert a state space to sensor measurements—by doing this, we can simulate what sensor measurements would be produced by our theoretical estimate. Additionally, we'll be able to use our equation relating Cov(x) and Cov(Ax) to find the covariance for the sensor data!

  

Although it might seem better to convert the sensor data into state space data instead, this in fact does not work—multiple state space estimations could produce the same sensor data, so this linear map isn't necessarily invertible. This means that in the future, after we've combined our theoretical sensor data and real sensor measurements, we'll need to find a way to get back to a state space estimation...

  

So, we can now write some equations:

  

<img  src=http://latex2png.com/output//latex_c1b20caa28be17f5a79ae915446755d3.png  height=22>

<br/>

<img  src = http://latex2png.com/output//latex_7237f8dd3d365226022022fa63c3e362.png  height=22>

  

#### Combining Real and Theoretical Sensor Measurements

  

Now, we have to actually get the sensor measurements that we record. The mean of the Gaussian blob will be obvious, denoted <img  src=http://latex2png.com/output//latex_8300184bff465853331fc424644af3eb.png  height=17>, but we have to make an additional covariance matrix, relating the uncertainty of our sensor data together. We call this matrix _R_. Now, we have two different Gaussian blobs for our sensor data—we need to somehow combine them to make a more precise estimation:

  

<img  src=https://www.bzarg.com/wp-content/uploads/2015/08/gauss_4.jpg  height=300>

  

So, we can try and somehow get the intersection of the two graphs: in other words, we want to figure out the probability that both are true.

  

<img  src = https://www.bzarg.com/wp-content/uploads/2015/08/gauss_6a.png  height = 300>

  

It turns out that when you combine these two probabilites, by multiplying the Gaussian blobs, you obtain a new Gaussian blob. We provide the final equations below, but [click here](https://github.com/RoboticsTeam4904/wiki) for a comprehensive derivation (as well as more information on normal distributions).

  

<img  src=http://latex2png.com/output//latex_ed3a22ce38c234e972081d72b18adf8d.png  height=21>

<br/>

<img  src=http://latex2png.com/output//latex_e9818bc3e5e6782131fca6156de4d945.png  height=18>

<br/>

<img  src=http://latex2png.com/output//latex_58c042f0839d4773de7f77ce92a53162.png  height=15>

  

This is the matricized implementation of combining two Gaussian blobs, denoted with 0 and 1, using their means and covariances.

  

Now, we can use these equations to figure out the intersections of the two sensor measurements, to find what the real sensor measurement will be. We'll denote the final answer for the sensor measurement <img  src=http://latex2png.com/output//latex_9ccb49949393fe74227e5e41023db28f.png  width=50>, because we know that we need a state vector which would have mapped to _H_, and that will be our final state vector. We will also denote the new covariance as <img  src=http://latex2png.com/output//latex_29e581b32b947bd7bed9894b84db532a.png  width=67>. Now, we can actually write our equations, just substituting the variables above for ours:

  

<img  src=http://latex2png.com/output//latex_1142a20956ea32fc3bd138a439883587.png  height=22>

<br/>

<img  src=http://latex2png.com/output//latex_4a3e3931a647af89b17ad1aededbd8ba.png  height=22>

<br/>

<img  src=http://latex2png.com/output//latex_74f42d2ddd1ff5912eb71876ced0983e.png  height=22>

  

_K_ is called the Kalman Gain.

  

Now that we have these equations, we need to actually figure out how to get <img  src=http://latex2png.com/output//latex_1eb0e4079238e93c65bf0f69d64819dc.png  height=17> and <img  src=http://latex2png.com/output//latex_8323810c2ad85e79b15d1c7a9296b05c.png  height=16>. We can do so using the fact that matrices have the distributive property—so, Ax+Bx = (A+B)x. Moreover, if Ax+Bx = Cx, then A+B = C. Using this principle, we can take away the _H_ prefix from all terms in both equations, and take the <img  src=http://latex2png.com/output//latex_7d7f80d184c07cbeea1203eb1f9ad42f.png	  width=20> term away from the suffixes of all the terms in the covariance equation (including our _K_). By doing this, we effectively get the new Gaussian blob in the state space, even though we multiplied Gaussian blobs in the sensor space.

  

We've finished all of our equations!

  

<img  src=http://latex2png.com/output//latex_0a1fe442d78a27d710f8444f3e673363.png  height=22>

<br/>

<img  src=http://latex2png.com/output//latex_3077d1964b37989a3e5675a695035821.png height=22 >

<br/>

<img  src=http://latex2png.com/output//latex_51df25a78dc31084b16c85e214164a6a.png  height=22>

<br/>

<img  src=http://latex2png.com/output//latex_8cfcadafb954fe00ffb5d422ecc56a21.png  height=22>

<br/>


  
  
  

### Implementation Notes

Here are some important implementation notes for the naive Kalman Filter—look at these if you are trying to implement one. An important note: if you have something like position in your state vector, and it is multi-dimensional, simply put those multiple dimensions as their own independent elements.

#### Choosing Control and Covariance Matrices

##### P<sub>0</sub> and <img src="http://latex2png.com/output//latex_8e3793bb46754f601be5628ae2fc9dda.png" width="20"/>:

These values depend on what you know about your initial state. There are two options:

  

1. In this situation, there is a precise starting location. If so, you can initialize your <img  src=http://latex2png.com/output//latex_04a3ecbd56fbe72a25008ddb0c9b7f03.png  height=15> to be the starting location, and initialize your P<sub>0</sub> to be a matrix with the variances of the starting location. If the state vector was position and velocity, an example matrix would be

<img  src=http://latex2png.com/output//latex_62a9f3ee795a9f45ff92e6406838942b.png  height=40>. You could find these values simply from the uncertainty of your starting state.

2. In this situation, the starting location is unknown. Set the state vector <img  src=http://latex2png.com/output//latex_04a3ecbd56fbe72a25008ddb0c9b7f03.png  height=15> to be a zero vector, and set the covariance to have very large values. This would also be a diagonal matrix:

<img  src=http://latex2png.com/output//latex_62a9f3ee795a9f45ff92e6406838942b.png  height=40>, but the <img  src=http://latex2png.com/output//latex_e6b7d39e45e65866f8d8feca39becfaa.png  height=10>s would be large, arbitrary values. The reason why we want these big values is because when we combine the Gaussian blobs, we need an overlap: this overlap won't happen unless our covariance is big enough.

  

##### A, B, and H

A and B are simpler matrices, as you simply need to figure out how the state will change after one time step due. These should be calculated mathematically...

  

H is more complicated, because converting data from state space to sensor space isn't a trivial thing. If the number of sensors is M and the number of sensors is N, the matrix H has the dimensions MxN. Figuring out the actual values, though, requires specific math that you have to do case by case.

  

##### R and Q

These two values must be obtained with trial and error: usually however, you can just experiment with constants that you add to the covariance matrix element-wise...

  

##### <img src=http://latex2png.com/output//latex_9a7bc849bbdf27b302dc04910765e1ef.png height=12>

To obtain <img  src=http://latex2png.com/output//latex_c02886be523f3beae1f8fc31ce2ca52a.png  height=12>, which is the difference in time between time steps _k_ and _k+1_, simply choose the smallest possible number that can still function efficiently enough for your program.


  

**Have fun with your Kalman Filters!** If you need to improve on the naive filter, go to one of the wiki articles that explains an improved algorithm (near the beginning of the page).

_Important Note_: The type of Kalman Filter which is introduced in this article and the next ones is a discrete Kalman Filter—the equations are different from continuous Kalman Filters, so if you wish to learn more about them, **do not** use this resource.

Sources:

  

*  [How a Kalman Filter Works, in Pictures](https://www.bzarg.com/p/how-a-kalman-filter-works-in-pictures/)

*  [Choosing Initial Covariance](https://www.researchgate.net/post/Kalman_filter_how_do_I_choose_initial_P_0)

  
  

Tools:

  

*  [Latex to Images](http://latex2png.com/)