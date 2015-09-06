# Recommended workflow

The basic recommended process to write a Numerical Cookbook component is this \:

1. Find a code snippet from Numerical Recipes that you want to integrate
2. Create a development branch with a descriptive name
3. Make room for the component you're creating in the package hierarchy
4. Define its interface and contract (preconditions, postconditions, exceptions raised...) and write the corresponding Ada specification
5. Write a trivial Ada translation of the original algorithm
6. Improve it until you are satisfied
7. Add unit tests for your feature until full code coverage is achieved
8. Submit your development branch for inclusion in the master branch

# Implementation best practices

* Remember that in Ada, the type system is your friend. Do not hesitate to declare new types and subtypes, even locally inside of a function, if it can allow Ada to detect code mistakes from you and our users.
* Please keep the scope of variables down, make them constant if you can, and use enumerations and named numbers when that is what you need.
* Be mindful that Ada allows for arbitrary array indexing. Make sure that your functions cope well with unusual array indexing practices, and that your unit tests check for it. See existing packages for reference on this.
* Try, if you can, to write unit tests that cope well with unusual library formal parameters, such as a lower-precision floating-point type or an index type of small capacity (say, -128 .. 127).
* When writing tests, prefer comparing function results to an aggregate over testing individual components whenever reasonably feasible. This way, the compiler will warn us if we later add a feature to your component that requires extra testing.
* Please respect the namespace and readers of your code by avoiding use clauses if you can, except for use type clauses. Prefer renamings or subtype declarations, and whenever you really need a use clause, make it as local as you can in your package.
* Ensure that your code compiles with no warning. You are allowed to suppress compiler warnings if you can prove that they are, indeed, false alarms.
* Overall, try to take inspiration from the code that is already there, so that the library keeps a consistent feeling for users.
* Consider making highly general library components generic and providing a default implementation for the common case, if this can be done at a reasonable development cost.

# Implementation anti-patterns

* Remember that implementation practices which solely improve your code performance and scalability at the expense of its readability and testability, such as manually parallelized code or gratuitous heap allocation, are likely to be rejected as they fall outside of the scope of this project.
* Thick layers of abstraction, such as encapsulated types, are generally not appropriate in a numerical library of pedagogical intent, and thus also likely to be rejected. An exception will be made if it can be shown that exposing the implementation would confuse users or put the project in serious trouble in the long run (see, for example, the [LU_Decomposition type](../blob/master/cookbook-linear_equations-lu_decomp.ads))