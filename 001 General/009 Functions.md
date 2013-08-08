# Functions #

Functions in Script.NET are first-class values. Function can be created at run-time and added into execution scope by compiling a string containing its definition.

Among that, there are few other possibilities to introduce functions to script. Function could be native - compiled from source, or external - is .NET object implementing `IInvokable` interface.

Simple Definition:

    function NAME (id1, id2, ... , idn)
    { 
      Statement 
    }

With references to global variables:

    function NAME (id1, id2, ... , idn) global(id1,...,idk)
    { 
      Statement 
    }

Consider following example:

    y = 100;

    function f() global(y)
    { 
      y = y - 1;
    }
    f();
 
After executing this script variable y will have its value 99.
With contracts:

    function (id1, id2, ... , idn)
    [
     pre(boolExpr);
     post(boolExpr);
     invariant(boolExpr);
    ]
    { 
      Statement 
    }

By function expression (this is usually called anonimous function):

    NAME = function (id1, id2, ... , idn) { Statement };

Example:

    helloFunction = function (name) {
        return string.Format("Hello {0}!", name);
    };
    helloFunction('John');

All examples of syntactic function definitions are equal to the function expression. In fact when function `a() {...}` is written it actually executes as `a = function () {};`. By default after compilation all function expressions will be executed, so corresponding variables will appear in script scope. This is done by `FunctionDeclarationVisitor` postprocessing available with library.

Note: Function expression:

    function (params) { body };
 
evaluates to `IInvokable` object.

During execution function creates local scope (Contract Scope) and all variables created within this scope will be removed at function return;

Example showing various ways of invoking function:

    function fac(n){
      if (n==1) return 1;
      else return n*fac(n-1);
    }
    rez = fac(5);

    //pointer to a function
    Func_pointer = fac; 
    Func_pointer(4); //Call function using pointer

    //Anonimous function
    aFunction = function(n){
      if (n==1) return 1;
      else return n*aFunction(n-1);
    };
    aFunction(5);

**See also**

* Global and local variables