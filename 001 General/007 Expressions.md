# Expressions #

There is a usual syntax for writing expressions:

    X = (y+4)*2;
    Y = a[5] + 8;
    Z = Math.Sqrt(256);
    P = new System.Drawing.Point(3,4);
    'this is string' is string

Expression operators:

    +, -, *, / ,%, ! , | , & , != , > , < , is

Code expression `<! program code !>` compiles a given code as S# function:

    a = <!
          c++; 
          b+=3; 

          //Code expression has read access to 
          //global variables (the same as function) 
          Test.AreEqual(3, c);
          Test.AreEqual(8, b);
          
          //in order to modify global variables it should
          //use global: keyword

          global:c+=10;

          return 2;!>;

    c=2;
    b=5;
    f = a();

    Test.AreEqual(2, f);
    Test.AreEqual(12, c);
    Test.AreEqual(5, b);

    a = <! return a+b; !>;
    Test.AreEqual(19, a([a->9, b->10]));

>**Note** Behavior of Code expression is a subject to change, watch following issue for updates: [Code Expression](https://github.com/PetroProtsyk/SSharp/issues/9)

There is also special operator `new` for creating instances of imported types:

    b = new TypeName(list_of_constructor_arguments);

See also:

* Functions in S#
* IInvokable interface
* Global and local variables