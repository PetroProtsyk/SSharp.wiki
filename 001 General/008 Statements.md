# Statements #

A program in Script .NET is a sequence of statements. There are three usual statements: sequencing (;), loop, and branching.

**If ... Then ... Else ...**

    if (Expression) statement else Statement 

Example:

    if (x>0) y = y + 1 ; else y = y – 1; 
    if (x>0) message = 'X is positive'; 

**For ...**

    for (Expression1;Expression2;Expression3) Statement 

Example:

    sum=0; 
    for(i=0; i<10; i++) sum = sum + a[i];

**Foreach ... in ...**

    foreach (Identifier in Expression) Statement

The result of Expression calculation must implement `IEnumerable`. Expression evaluates only once, before loop starts.

Example:

    arr=[1,2,3,4,5]; sum = 0;
    foreach(i in arr ) sum = sum + i;

**While ...**

    while (Expression) Statement

Example:

    while (i>0) i = i-1;

**Switch**

    switch (expr){
       case expr1: statement
       ... 
       default: statement 
    } 

Example:

    switch (i){
       case 1: MessageBox.Show('Hello!');
       case 2: MessageBox.Show('?');
       default: MessageBox.Show('No way');
    } 

**Using**

    using ( object or type ){ 
       . . .
    }
Example 1.

    using (Math) {
      return Pow(2,10);
    }

Example 2.

    a = new List<|int|>();
    using(a){
        Add(10);
    }
    return a[0];

**Break, Continue**

Has usual meaning, may be used only inside the loop

**Return**

Can be used inside function call to return a value