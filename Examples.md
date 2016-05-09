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

Just like in any Spark program, the first step is to initialize your Spark Context.
```scala
val conf = new SparkConf().setAppName("").setMaster("local[*]")
val sc = new SparkContext(conf)
```

Describe your problem thanks to the _LinearOptimizationProblem_ class.
```scala
val matA = Matrices.dense(2, 3, Array[Double](1.0, 2.0, 3.0, 4.0, 5.0, 6.0))
val b = Vectors.dense(Array[Double](1, 2))
val c = Vectors.dense(Array[Double](1, 2, 3))
var problem = new LinearOptimizationProblem(matA, b, c, ConstraintType.GreaterThan)
```

In the previous snippet, we have:
In the following snippet,
```
A = |1 3 5|, b = |1| and c = |1|
    |4 5 6|      |2|         |2|
                             |3|
```