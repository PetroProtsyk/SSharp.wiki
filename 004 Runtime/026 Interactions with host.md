# Interactions with native code #

## Working with .NET Interfaces ##

.NET platform allows multiple inheritance of interfaces. This may lead to ambiguities on resoling instance methods. Consider following example:

    public interface IA
    {
      void Draw();
    }

    public interface IB
    {
      void Draw();
    }

    public class AB : IA, IB
    {
      #region IA Members

      public void Draw()
      {
        Console.WriteLine("A");
      }

      #endregion

      #region IB Members

      void IB.Draw()
      {
        Console.WriteLine("B");
      }

      #endregion
    }

There is this notion of explicit interface implementation, so that in C#:

    IB b = new AB();
    b.Draw();

will print "B", and:

    IA b = new AB();
    b.Draw();

will print "A".

For dynamic language such as Script.NET there is no difference between IB and IA, because it reflects over object which has a type of AB. In this case it seems impossible to call IB.Draw() implementation.

There is this **ExplicitInterface** class which should be used to invoke explicitly implemented interfaces. Consider following code (C#):

      RuntimeHost.Initialize();

      Script.RunCode(@"ab = new AB();
                       ib = new ExplicitInterface(ab, IB);
                       ib.Draw();
                       ab.Draw();");
Will print "B" "A".

## Out and Ref function arguments ##

S# supports .NET ref and out function parameters:

    var result;
    if (Int32.TryParse("123",out result))
    {
       Console.WriteLine(result);
    }