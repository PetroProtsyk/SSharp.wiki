# Property bags #

Like some other scripting languages, S# does not support object-oriented paradigm. The language does not contain its own notion of class declaration, inheritance, encapsulation etc. There is only this notion of "object" as the programmable unit which contains properties and methods. Method itself is an invokable property. Whereas property may be understood as a part of object accessed through property access operator - ".". For example:

     object.property

If property satisfy requirements discussed in later sections it may be considered as method, i.e. invokable part of object. Invocation operator has usual syntax:

    object.method( args )

Let's describe difference between Methods and Properties of an object. This is not technical discussion rather high level thoughts about those two notions. (Note that this is not about .NET Methods/Properties. Described notion of Property is .NET's analogue of the Field):

* Method could change the internal state of either object called this method or other objects, while Property change only atomic part of object's state;
* Property should always return the same value (unless it was changed), while Method could return different values from call to call (even provided with the same arguments);

There are two types of objects in S#: Native and Scriptable.

## Native objects ##

Native objects are basically .NET objects. S# could access properties, fields, methods, events from native objects using reflection.

For introspecting objects S# has an infrastructure and notion of *Binding*. Binder is a run-time object which may be customized to access private members of the object or filter object's members to hide them from script.

It is possible to create an instance of .NET object from the script via "new" operator. It has following forms:

    new TypeName ( args )
    new TypeAlias ( args )
    new Namespace.TypeName ( args )

.NET fields/properties/events are treated as Properties in S#. However .NET property may be accessed as method by adding "get\_" or "set\_" prefix to the property name.

.NET methods - are Methods in S#, but it may be evaluated to invokable object:

    a = new object();
    b = a.ToString; // Evaluating ToString method as property
    b();

## Scriptable objects (Expandable) ##

Scriptable objects are objects implementing IScriptable interface. This interface has a following signature:

    public interface IScriptable
    {
      [Bindable(false)]
      object Instance { get; }
 
      [Bindable(false)]
      IMemberBind GetMember(string name, params object[] arguments);
 
      [Bindable(false)]
      IObjectBind GetMethod(string name, params object[] arguments);
    }

If object implements IScriptable, default Binder will use its methods to resolve object's members and methods instead of using reflection. Thus it is possible to create objects exposing "virtual" members and methods or rename some methods of original object.

S# has special syntax constructs for creating scriptable objects:

    objectName = [ name1 -> expr1, name2 -> expr2, ... ]
 
This is equal to the following script:

    objectName = new ScriptableObjectType();
    objectName.name1 = expr1;
    objectName.name2 = expr2;

Where expr(i) is any valid expression. Including function expression which is evaluated to IInvokable object.

ScriptableObjectType is a type specified in XML configuration:

    <Settings>
       <Item id="ScriptableObjectType" value="ScriptNET.Runtime.Expando" />
    </Settings>

Example of scriptable object:

    counter = [ count -> 1,
                inc -> function () { me.count++;},
                dec -> function () { me.count--;} ];

    counter.inc();
    var count = counter.count;

## Invokable Properties - Methods ##

Property may be invoked in one of the following cases:
If it is basically .NET method, like object.ToString();
If it is invokable object, i.e. object implementing IInvokable interface;