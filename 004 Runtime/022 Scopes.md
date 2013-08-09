# Scopes #

The purpose of Script Scope is to resolve names:

* Names of variables: associate value with name, return value by given name;
* *Obsolete*: Resolve types by given name; (In current version it is a responsibility of AssemblyManager)
* Associate name with IInvokable object.

Script scopes forms tree hierarchy:

![](004 Runtime/scopes.gif)

There are different types of scopes: local, function scope, using statement scope, and events scope. All of them are used to resolve names: either variable's,type's,function's name or method's and properties' names in of certain object in case of using statement. It is possible to inherit and implement a Scope class to introduce custom behavior of name resolution.

Before script execution the user can add objects,types and functions into Script's scope, so they will be available for script.

Example:

    List<int> vals = new List<int>();
    vals.AddRange(new int[] { 1, 2, 3, 4 });

    Script script = Script.Compile(@"
            rez = 0;
            foreach (number in numbers)
            rez += number;"
           ); 

    //Adding variable to script's scope
    script.Context.SetItem("numbers", vals); 

    object rez = script.Execute();
    Console.WriteLine(rez); 

During execution scope instances are created by `ScopeFactory` from `RuntimeHost` class. It is possible to replace default scopes in xml config or completely replace default `ScopeFactory` by setting a property of `RuntimeHost` before calling Initialize method.