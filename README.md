# Derivative_function
**Problem Statement**

We are given a 1-D polynomial function (for example): 
       
        𝑓(𝑥)=x^4−3𝑥^3+2

The objective is to find the value of 
𝑥, where the function attains its minimum value.

**Constraints:**
-The solution must be iterative
-Has no prior symbolic knowledge 

**The idea:**

-Start from an initial guess 

-Iteratively move in the opposite direction of the slope
 Continue until convergence

-This ensures we move toward the minimum

**Mathematical Foundation**

The function 𝑓(𝑥) can be visualized as a curve: (maxima & minima)

**Gradient Descent Rule**


      𝑥(𝑘+1) = 𝑥(𝑘) - 𝜂𝑓′ (𝑥𝑘) ,

Where:

  𝜂 → learning rate (step size)

  𝑓′(𝑥) → slope at point 


**Numerical Derivative**

Since we avoid hardcoding:

      𝑓′(𝑥) ≈𝑓(𝑥+ℎ)−𝑓(𝑥−ℎ)/2h
	​


This is called the central difference method.

**Why this Approach?**

  -This approach works without any need for explicit derivative
  -It is scalable and could work for multi polynomial functions like 2D and 3D with only little chan
