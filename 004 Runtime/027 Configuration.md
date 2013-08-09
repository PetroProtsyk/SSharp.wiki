# Configuration #

## Type name Resolving ##

Xml script configuration contains lots of references to native .NET types. Their names should follow AssemblyQualifiedTypeName rules and will be resolved by Type.GetType method.
Please also note that this method will cause loading of assemblies to the memory.

## Sections ##

Xml configuration should include following sections:

    <?xml version="1.0" encoding="UTF-8"?>
    <Configuration>
      <References>
      <Types>
      <Scopes>
      <Operators>
      <Settings>
      <Initialization>
    </Configuration>

## References Section ##

This section should contains a list of assemblies which will be loaded and scanned for types by RuntimeHost during initialization.

    <Configuration>
     <References>
      <Assembly sn="true" name="System.Data"/>
      <Assembly sn="true" name="System.Core"/>
     </References>
    ...

Each assembly element should include a name of the assembly. It might also include sn (strong name) attribute. By default sn has false value.

If sn = false then assembly manager uses Assembly.LoadFrom method otherwise Assembly.Load.

In .NET version of S# assembly manager also scans all assemblies which are currently loaded to application domain. In CF and Silverlight versions of S# assembly manager scans only assemblies from References section. If the same behavior is needed for .NET version the default assembly manager might be override as following (C# code):

    RuntimeHost.AssemblyManager = new BaseAssemblyManager();
    RuntimeHost.Initialize();

## Types Section ##

This section contains declarative specification of type aliases:

    <Configuration>
     ...
     <Types>
      <Type name="System.String" alias="string"/>
      <Type name="System.Int32" alias="int"/>
      <Type name="System.Byte" alias="byte"/>
      <Type name="System.Int64" alias="long"/>
      <Type name="System.Char" alias="Char"/>
      <Type name="System.Boolean" alias="bool"/>
      <Type name="System.Boolean" alias="boolean"/>
      <Type name="System.Double" alias="double"/>
      <Type name="System.Decimal" alias="decimal"/>
      <Type name="System.Single" alias="float"/>
      <Type name="System.Object" alias="object"/>
      <Type name="Scripting.SSharp.Runtime.RuntimeObject" alias="dynamic"/>
      <Type name="System.Collections.Generic.List`1[[System.Object]]" alias="Array"/>
      <Type name="Scripting.SSharp.Runtime.Promotion.Expando" alias="Expando"/>
      <Type name="Scripting.SSharp.Runtime.Promotion.ExpandoWrapper" alias="Wrapper"/>
     </Types>
    ...

The name of the type is a AssemblyQualifiedTypeName. Resolving assembly qualified type names also will automatically load corresponding assemblies to memory.