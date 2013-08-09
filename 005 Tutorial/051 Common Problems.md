# Common problems #

## How to share variables between scripts ##

**Scenario**

There is a single variable. The value of this variable should be shared among different scripts. Scripts should be able to modify and read the value of the variable.

*Solution 1 - Using global context*



> In the latest version using global context object is not possible

Script object has Context property. Multiple scripts may use single Context instance. But only one script at a time may be bound to the single Context instance. By default if Script.Compile method used to create Script object it will have new instance of Context object. However it is possible to set a different value of Context property of Script.

In particular, contexts are used to manage Scopes and scopes are used to manage variables. So, if a single context is used with different Script objects all of them will share same variables.

Here is a piece of C# code which shows the idea:

    RuntimeHost.Initialize();

    ScriptContext global = new ScriptContext();
    global.SetItem("X", 1);

    Script s1 = Script.Compile("X=X+1;");
    Script s2 = Script.Compile("X=X*2;");

    s1.Context = global;
    s1.Execute();

    s2.Context = global;
    // Now, s2 is the owner of global context
    // s1 does not have any context, so it can't be executed
    // without new context
    s2.Execute();

    object result = global.GetItem("X", true); // result == 4

*Limitations*

Please note this this approach is not thread safe. It should not be applied if you are planning to run scripts simultaneously

*Solution 2 - Injecting scope*

This should be a preferred solution, but requires a little more codding. The idea is to introduce a static InjectionScope which will intercept calls to GetVariable/SetVariable and include custom logic there:

    public class InjectionScope : ScriptScope
    {
      public static int X = 1;

      public InjectionScope(IScriptScope parent)
        : base(parent)
      {
      }

      public override object GetItem(string id, bool throwException)
      {
        if (id == "X") return X;
        return base.GetItem(id, throwException);
      }

      public override void SetItem(string id, object value)
      {
        if (id == "X") X = (int)value;
        else base.SetItem(id, value);
      }
    }

    //Used to create instances of the Scope objects
    public class InjectionActivator : IScopeActivator
    {
      public IScriptScope Create(IScriptScope parent, params object[] args)
      {
        return new InjectionScope(parent);
      }
    }

Then injection scope should be registered in Scope Factory:

    RuntimeHost.Initialize();
    RuntimeHost.ScopeFactory.RegisterType(ScopeTypes.Default, new InjectionActivator());

    Script s1 = Script.Compile("X=X+1;");
    Script s2 = Script.Compile("X=X*2;");

    s1.Execute();
    s2.Execute();

    //Should be 4
    object result = InjectionScope.X;

## Event subscriptions does not work after script execution ##

>THIS BEHAVIOR HAS BEEN CHANGED. NOW EVENTS WILL BE UNSUBSCRIBED AT SCRIPT DISPOSAL
DOCUMENTATION TO BE UPDATED

Event subscriptions inside scripts are not safe, so by default after script execution EventBroker clears all subscriptions. If you need to use event handlers created in script you should disable automatic event subscription either in xml config file (UnsubscribeAllEvents option - true by default) or explicitly in the code, like in the following example (Win32 version only):

    //Disable automatic event clearing
    RuntimeHost.SetSettingItem("UnsubscribeAllEvents", false);
    
    form = new Form();
    form.Width = 200;
    form.Height = 200;
    
    //Button Event
    function button_event(o, e)
    {
      MessageBox.Show('Hi there!');
    }
    
    //Timer Event
    function time_now(o,e)
    {
     o.Tag.Text = DateTime.Now.ToString();
    }
    
    Timer1 = new System.Windows.Forms.Timer();
    Timer1.Interval = 200;
    Timer1.Tick+= time_now;
    Timer1.Tag = form;
    
    //Create Button
    b = new Button();
    b.Width = 100; b.Height = 30;
    b.Top = 15; b.Left = 15;
    b.Text = 'Hello';
    b.Click += button_event;
    
    //Add controls to the Form
    form.Controls.Add(b);
    form.Show();
    
    Timer1.Enabled = true;

## Is it possible to filter assemblies and types available for scripts? ##

Yes, it is possible. Implement custom assembly manager.