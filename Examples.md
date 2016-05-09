# General method

The general way to solve a optimization problem using SparkOR is quite simple. Here are the key steps:
* Define the parameters of your problem using one of the provided _*Problem_ classes (for instance, _LinearOptimizationProblem_).
* Create a new solver for your problem. If you do not not which solver is the most appropriate for your problem, you can use the _GenericSolver_ class. This solver will use the default solver for your problem type.
* _(Optional)_ Tune the parameters of your solver (see the [Solving a linear system](#solving-a-linear-system) section for more details).
* _(Optional)_ Set up your solving callbacks (see the [Solving a linear system](#solving-a-linear-system) section for more details).
* Call the _solve()_ method on your solver.
* Get the score of your solution by calling the _getScore()_ method on your solver.

# Solving a linear system

In this example, we will learn how to solve a linear optimization problem of the form _min(c'x)_ under the constraints _Ax = b and x > 0_

First, you have to create a new *LinearOptimizationProblem*
```scala
var problem = new LinearOptimizationProblem()
```