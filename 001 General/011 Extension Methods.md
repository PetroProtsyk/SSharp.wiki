# Extension methods, LINQ, Parallel Extensions #

S# has support of extension methods. However there are some limitations present at the moment.

Let's start with a simple example of extension method usage:

    list = [1,2,3,4,5,6]
    list.OfType<|int|>().Sum<|int|>();

This example shows usage of LINQ methods to evaluate sum of numbers in a given array.

Those methods are mainly generic methods and all generic parameters should be specified explicitly. This is because S# does not support type inference.

Often such methods might accept lambda functions in form of `Action<>` or `Func<>`. This is possible in S# as well:

    list = [1,2,3,4,5,6]
    list.OfType<|int|>().Sum<|int|>(function(x) { return x*x; });

Even more, Parallel extensions might be used:

    l.AsParallel<|int|>().Sum<|int|>();

> **Note** S# has limited support for concurrency, so different issues might occur during execution.