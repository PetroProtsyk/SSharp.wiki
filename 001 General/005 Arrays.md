# Arrays #

Build-in arrays has a .NET type of `object[]`. The elements of array may be accessed in a usual way: `Array[index]`.

Example:

    a = [1,2,3,4];
    b = a[1];

This is equivalent of the following code in C#:

    object[] a = new object[] {1,2,3,4};
    object b = a[1];

There is also a custom function array which creates a typed array. There are two cases for usage array function:

Explicit type definition:

     a = array(string, 'alex', 'peter');

Implicit type inference:

    a = array('alex', 'peter'); // a is of type string[]
    b = array('alex', 1, 2); // b is of type object[]