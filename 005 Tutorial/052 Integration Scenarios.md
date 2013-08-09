#Integration Scenarios#

This article describes best-practices of integrating Script.NET with a custom .NET applications. Each integration scenario will contain: description, estimate in terms of difficulty, flexibility and support cost, example application.

There following definitions will be considered:

- **Native code** - is a code of original application without any specific change;
- **Object model** - is a part of original application specifically developed to expose API to script;
- **Script** - is Script.NET code executed in the specific context (set of types, objects, etc).

## Simple Integration ##

- **Difficulty:** Easy to implement
- **Flexibility:** Low
- **Support:** Medium

**Description**

This is the most simple way of integrating script to .NET application. It is possible to make external native .NET object visible for the script by associating names with these objects.
In this case the script will be able to call public methods and get/set properties of external objects.

**Example:**

1) The first step is to initialize RuntimeHost. In most cases entry point is a good place to do this:

    static void Main()
    {
      RuntimeHost.Initialize();
      . . .
    }
  
2) After this it is possible to start creating script objects:

    Script script = Script.Compile(@"form.BackColor = Color.Green;");
 
3) The script in the above example referred to this form identifier. Before executing the code, it should be associated with an instance of an object. This is the purpose of the Global Scope created together with script object after compilation. It may be achieved in the following way:

    script.Context.SetItem("form", this);
 
4) Now, the script might be executed by the simple call:

    script.Execute();
 
## Object Model Integration ##

- **Difficulty:** Medium
- **Flexibility:** High
- **Support:** Medium
- 
**Description:**

This integration scenario is almost the same as previous, except script now will work with object model instead of native objects. This will give higher level of isolation, security, simpler support and extensibility of host application.

Object Model should expose only certain part of the host application to script run-time. In terms of Patterns Object Model might be either Façade, Proxy, Decorator or Adapter.

## Bussiness Language Integration ##

- **Difficulty:** High
- **Flexibility:** High
- **Support:** Medium

**Description:**

This is the most powerful way of extending language features. It allows deep integration with Native code of .net application, customization of run-time behavior of script execution engine, including:

- Operator handling;
- Scriptable objects;
- Custom Type/Method filtering;
- Overriding scope structure.
