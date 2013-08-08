# Variables #

All variables in Script .NET are global and non-typed. They are stored in the Script Context. Script Context is a special structure which is used by Script Engine to store run-time information and interact with .NET.

However, function body creates local Contexts and store declared variables there. Functions has access to global variables via global keyword:

    a = 2;
    function func() global(a){
      a = a + 1;
    }
Examples of variables:

    X, x1, name_of_var.
 
Variables may be used in expressions, statements. The type information is computed in run-time.
It is possible to declare variable using *var* keyword.