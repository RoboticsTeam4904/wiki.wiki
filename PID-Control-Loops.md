This page has information on proportional-integral-derivative (PID) control loops.

# What is PID?

PID is a type of control loop, which is a calibration algorithm to help a system reach a set point. It uses a function that takes in past differences from the set point to change, for example, the  voltage of a motor. There are three constants in this function to be tuned.

[trigger warning: math]

**P** is the proportional constant, which is a multiplier or weight for the distance from the set point
**I** is the integral constant, the weight for the sum of past error values
**D** is the derivative constant, the weight for the change in error

This makes the final equation:
F(error, errorSum, deltaError) = P\*error + I\*errorSum + d\*deltaError

There is also sometimes a feed forward, or constant term usually called F. This can be used to push a motor to output a high enough force to move if it does not begin moving immediately (although the F term is never really needed, it can be helpful and make a loop run better). With F, the equation looks like:

F(error, errorSum, deltaError) = P\*error + I\*errorSum + d\*deltaError + F

![](https://www.controleng.com/wp-content/uploads/sites/2/2014/08/CTL1408_WEB_F1_PID-Valin_Fig1_PID-control_loopslider.jpg)

## Visualization of the effects of PID constants
![](https://upload.wikimedia.org/wikipedia/commons/3/33/PID_Compensation_Animated.gif)

# When is it used?

PID is a commonly used control loop that can be used in many different situations, but it works best with relationships that change slowly or non-linear. A few examples include titrations, adjusting water flow by turning the faucet, or correlating motor voltage with velocity.

# How to tune PID

When tuning PID, you are adjusting the constants of the function to minimize the time it takes to reach and stabilize at the set point. Often times, there is a trade off between quickly reaching the set point but overshooting and oscillating and slowly approaching the set point. When the system reaches the set point in the fastest possible time without overshooting, it is critically damped. If it overshoots and oscillates, it is underdamped, and if it slowly approaches the set point it is overdamped. The tuning process is mostly trial and error :/. That being said, it is generally easier to first tune any feed forward constants (F) and the P term, then move on to the D term if the desired performance is not achieved. Finally, if the desired performance is still not achieved, an I term can be introduced, but make sure to start with a VERY small one. While tuning each of these parameters, first start with order of magnitude adjustments to find something close to the desired result and then start getting in to the weeds. After tuning a P loop as well as it will get, you may have to readjust the P term after adding more terms, for example.

## PID Autotuning
The team has worked on developing a program to automatically tune PID constants. It is currently untested and in-progress but we think it's going somewhere.
Repository: https://github.com/RoboticsTeam4904/ControlLoops

Research and notes on automatic PID tuning: https://docs.google.com/document/d/11MpN59oI3u6a_XNqGBEJ8kKd2HwTCIlV/edit

# Practice problems
If you want to try implementing PID in different scenarios, this is a good place to start:
https://janismac.github.io/ControlChallenges/